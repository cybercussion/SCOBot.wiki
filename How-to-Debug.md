# Not all platforms are created equal

I typically advocate using the Inspector/Firebug/Console to review trace messages. When debug isn't enabled, use my [SCOverseer](https://cybercussion.com/bookmarklets/SCORM) bookmarklet instead — it's coded to work with SCORM 1.2, 2004, and AICC, and built to work from the top down and the bottom up, since SCOs normally load in IFRAMEs, new windows, new tabs, or nested framesets. If you run into an issue with it, [make contact](https://cybercussion.com/scobot).

When using SCOBot with `debug: true` set on construction, you'll see trace messages in the console. Every log line is prefixed with a single shared `settings.prefix` value, which defaults to `'SCOBotBase'` — it is **not** automatically changed to `'SCOBot'` for the Content API layer's own messages, so a stock instance's logs read `SCOBotBase: ...` across the board, connector and Content API layer alike. If you want `SCOBot: ...` lines instead (the way the reference player does it), pass `prefix: 'SCOBot'` explicitly in your options — that relabels every line, not just some of them, since both layers read the same `settings.prefix`. See [[Utility-Methods]] for the full `debug`/`prefix` picture.

First run (`cmi.entry` is `ab-initio`, `cmi.mode` is `normal`) looks like this with the default prefix:

```
SCOBotBase: Initialize Called.
SCOBotBase: SCO is initialized.
SCOBotBase: SCO Loaded. Connected: true
SCOBotBase: Starting...
```

Returning to a SCO you previously `suspend()`'d (entry is `resume`, or blank) or one launched in `review` mode adds a resume step where SCOBot restores suspend data:

```
SCOBotBase: Initialize Called.
SCOBotBase: SCO is initialized.
SCOBotBase: SCO Loaded. Connected: true
SCOBotBase: Starting...
SCOBotBase: Resuming...
```

This lets you know SCOBot has started and whether it's treating this as a fresh attempt or a resume. If its the second, third or beyond time the student has come back to a SCO and you 'suspend' on exit, they will be in 'resume' entry when they return.

## Calling `debug()` yourself

`debug(msg, lvl)` isn't just an internal implementation detail — it's a public method on the instance, so your own code can write to the same trace stream SCOBot uses, gated by the same `settings.debug` switch:

```javascript
scobot.debug('Reached page 3 of the module', 3);
```

`lvl` picks the console method: `1` → `console.error`, `2` → `console.warn`, `3` → `console.info`, `4` (or anything else) → `console.log`. If `settings.debug` is `false`, the call is a silent no-op — yours and SCOBot's internal calls alike.

## Launch Data

Launch Data can come from the imsmanifest.xml, or from an edit made directly on the LMS platform if it supports that. It's a way to extend SCORM-centric behavior, and shouldn't be confused with Launch Parameters (query string values like `"grade=4&language=es&theme=dark"`) that tend to augment look and feel instead. Both can accomplish similar things; the distinction I use is Launch Params edit SCO behavior, Launch Data edits SCORM behavior. There are no hard rules beyond both needing query-string format. If you were expecting Launch Data and didn't get it, this is where you'd see it in the log.

## Mode
This matters a lot in SCORM 2004. 'browse' mode means the LMS may not retain or persist any data, and per spec isn't required to. 'review' mode represents what the student entered — shown to a teacher, or used to let the student review their answers. 'normal' mode is the default: the SCO tracks and communicates status and other metrics to the LMS Runtime API.

## Entry

When the student first enters the SCO, `cmi.entry` should be `'ab-initio'`. If you `'suspend'`, it should read `'resume'` when they return. Exit normally without suspending, and SCORM 2004 should reset back to `'ab-initio'` for the next try. Some LMSs track tries, some don't, and some limit retry attempts — either via imsmanifest.xml or through LMS administration.

# Exiting
SCOBot bakes in suspend, finish, and timeout — triggered uniquely based on the defaults.

```
SCOBotBase: Unloading/Exiting...
```

This is a sign the browser is exiting, or a popup window or tab is closing. In single-page apps, it may mean the IFRAME is unloading. What follows is SCOBot's spin-down process (verified against `exitSCO()`/`finish()`/`suspend()`/`timeout()`/`terminate()` in the 5.2.1 source):

1. log "Unloading/Exiting..." and fire the `unload` event
2. route by `exit_type` (`'finish'`, `'suspend'`, or `'timeout'` — an unrecognized or unset value defaults to `suspend`, the safe choice)
3. set `cmi.exit` accordingly (`'normal'` for finish, `'suspend'` for suspend, `'time-out'` for timeout), and for `finish` only, write the pending `adl.nav.request` first if `sequencing.nav.request` is configured (see [[Single-Pages-Managed-by-LMS-Navigation]])
4. update completion/success status and score (`finish` and `timeout` call this; `suspend` deliberately skips it so the attempt stays open to resume)
5. commit the student's data — sets `cmi.session_time`, then calls `LMSCommit`/`Commit`
6. call `LMSFinish`/`Terminate`, log "Terminated.", and fire the `terminated` event
7. the connection closes — `isConnectionActive()` now returns `false`

Anything that needs to happen has to occur before this gets called. Commit saves whatever has changed to the student attempt, and once Terminate finishes, that's **the end** of communication with the SCORM Runtime.

**If you're losing student data**, I look to these messages first as a sign something got interrupted. Partial traces in the console can mean the LMS isn't giving the content enough time to wrap up, or that it isn't making a synchronous call to the backend to store the student attempt, resulting in data loss.