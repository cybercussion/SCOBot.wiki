# Not all platforms are created equal

I typically advocate using the Inspector/FireBug/Console to review trace messages.
Sometimes you don't have debug enabled.  In those situations I recommend using my [SCOverseer](https://cybercussion.com/bookmarklets/SCORM) Bookmarklet.  This was coded to work with SCORM 1.2, 2004 and AICC.
I had to make it work from the top down, and the bottom up on a LMS Platform.  SCO's are normally loaded within IFRAMEs, new Windows, new Tabs or nested neck deep in (cough) frame sets.  So if you run into a issue using this bookmarklet [make contact](https://cybercussion.com/scobot).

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

Launch Data can come from the imsmanifest.xml or possibly a edit made on the LMS platform if they do that sort of thing.  Launch Data is commonly a way to extend the functionality of a SCORM centric options, and should not be confused with Launch Parameters (QueryString) values "grade=4&language=es&theme=dark" that might actually augment the look and feel.  They both can accomplish similar things, but I typically try to make the distinction that I edit the SCO behavior with Launch Params, and the SCORM behavior with Launch Data.  There are no rules though other than they must be in QueryString format.  If you were expecting some and you didn't get it, this is where you'd see it in the log.

## Mode
This is very important in SCORM 2004.  You'll want to know if your in 'browse' mode as the LMS may not retain or persist any data and per the specification they aren't required to. 'review' mode will represent what the student entered to a teacher, or allow the student to review how they answered questions.  Lastly, 'normal' mode which is the default behavior of a SCO that tracks and communicates status among other metrics to the LMS Runtime API.

## Entry

When the student first enters the SCO `cmi.entry` should be 'ab-initio'.  And if you 'suspend', when you return it should be 'resume'.  Now if you exit normally without suspending, SCORM 2004 should reset you back to 'ab-initio' as this will be another try.  A LMS may not track tries, and others may.  They can also limit your retry attempts either in the imsmanifest.xml or if its supported within the Administration of the LMS.

[TBD other areas]

# Exiting
SCOBot bakes in suspend, finish and timeout.  These would be triggered uniquely based on the defaults.

```
SCOBotBase: Unloading/Exiting...
```

This is a sign the browser is exiting.  Or a popupwindow or tab.  In single page apps, it may be a sign the IFRAME is unloading.  What will follow after, is SCOBot going thru its spin down process (verified against `exitSCO()`/`finish()`/`suspend()`/`timeout()`/`terminate()` in the 5.2.1 source):

1. log "Unloading/Exiting..." and fire the `unload` event
2. route by `exit_type` (`'finish'`, `'suspend'`, or `'timeout'` — an unrecognized or unset value defaults to `suspend`, the safe choice)
3. set `cmi.exit` accordingly (`'normal'` for finish, `'suspend'` for suspend, `'time-out'` for timeout), and for `finish` only, write the pending `adl.nav.request` first if `sequencing.nav.request` is configured (see [[Single-Pages-Managed-by-LMS-Navigation]])
4. update completion/success status and score (`finish` and `timeout` call this; `suspend` deliberately skips it so the attempt stays open to resume)
5. commit the student's data — sets `cmi.session_time`, then calls `LMSCommit`/`Commit`
6. call `LMSFinish`/`Terminate`, log "Terminated.", and fire the `terminated` event
7. the connection closes — `isConnectionActive()` now returns `false`

Any thing that has to get done, has to occur prior to this getting called.  Commit will save what ever has changed to the student attempt and once Terminate has finished that is **the end** of the communication with the SCORM Runtime.

**If you are losing student data** I commonly look to these messages as a sign something is getting interrupted.  If you only receive partial traces in the console, it could be a sign the LMS is not allowing the content enough time to wrap up its work.  It could also be a sign the LMS is not performing a 'synchronous' call to the backend server to store the student attempt resulting in data loss.