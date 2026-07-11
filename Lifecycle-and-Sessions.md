# Lifecycle & Sessions

## Why this page exists

The core reference ([[SCORM-SCOBot-Documentation]]) gives you the lifecycle table in one screenful. This page is the full call graph behind it: what `start()` actually gathers on connect, how `exitSCO()` decides which terminating call to run, and what each of `finish()`/`suspend()`/`timeout()` writes to `cmi.exit` before it disconnects. If you've ever wondered "why did my session write `suspend` when I called `exitSCO()`" or "why does resume detection sometimes fire even though the LMS says `entry` is empty," the answer is in `start()`, below.

Everything here is read straight from `src/core/SCOBot.js` and `src/connector/SCOBotBase.js` — no aspirational behavior.

---

## `initSCO()` — the one-call boot

```javascript
const connected = scobot.initSCO();   // 'true' | 'false'
```

`initSCO()` is `initialize()` + `start()` in a single call — it's what almost every SCO actually calls (either explicitly or via the constructor's auto-wiring, below):

1. Calls `initialize()`, which finds the LMS API and calls the real `LMSInitialize('')`/`Initialize('')`.
2. If that succeeds, calls `start()` (below) and fires the `load` event.
3. If it fails, fires `exception` with `{ error: msg }` and does **not** call `start()`.

```javascript
SCOBotUtil.addEvent(scobot, 'load', () => {
    // safe to render content — the CMI is initialized and start() has run
});
SCOBotUtil.addEvent(scobot, 'exception', (e) => {
    console.error('SCORM connection failed:', e.detail.error);
});
```

## What `start()` actually gathers

`start()` is idempotent per instance — it flips `isStarted = true` on first call and no-ops (returns `false`, logs a warning) on any subsequent call against the same instance. In order, it:

1. **Launch data.** Reads `cmi.launch_data` and parses it — query-string style by default (`launch_data_type: 'querystring'`), or `JSON.parse` if you set `launch_data_type: 'json'`. Lands in `settings.launch_data`.
2. **Mode and entry.** `settings.mode = getvalue('cmi.mode')`, `settings.entry = getvalue('cmi.entry')`.
3. **Resume / suspend-data restore.** Only runs if `mode === 'review'` **or** `entry === ''` **or** `entry === 'resume'`. When it does: reads `cmi.location` into `settings.location`, reads `cmi.suspend_data`, decodes it per your `compression`/`base64` settings, and `JSON.parse`s it into `settings.suspend_data`. If parsing succeeds it fires the `resume` event with `{ suspend_data }`. **If `entry` came back empty but the parse succeeded, `start()` locally sets `settings.entry = 'resume'`** — this is SCOBot compensating for LMSs that don't report `cmi.entry` reliably; trust `getEntry()` over raw `cmi.entry` for exactly this reason. On any decode/parse failure, or when no valid suspend data is found, it resets to `{ pages: [] }` rather than leaving stale state. Full model on [[Suspend-Data-and-Compression]].
4. **Thresholds.** Reads `cmi.completion_threshold` and `cmi.scaled_passing_score` from the LMS. If the LMS declares real values (not `''`/`'false'`/`'-1'`), the `completion_threshold` one wins over your course-authored option. `scaled_passing_score` is NOT symmetric — in the ordinary ≤ 1 case the LMS value never reaches `gradeIt()` (a source asymmetry; see [[Status-Scoring-and-Progress]]) — with one legacy exception: if the LMS reports a passing score `> 1` (a 0–100 scale some 1.2-era platforms still use), SCOBot divides it down into a 0–1 decimal first. Full grading pipeline on [[Status-Scoring-and-Progress]].
5. **Status sync.** Buffers the LMS's current `cmi.completion_status`/`cmi.success_status` into `this.buffer` so `gradeIt()` has a starting point.
6. **Comments.** Calls `getCommentsFromLMS()` automatically and fires `comments_lms` with `{ data }` if anything came back. Full API on [[The-Comments-API]].
7. **Max time.** Reads `cmi.max_time_allowed` into `settings.max_time_allowed`. (`initiate_timer` is a reserved option for enforcing it — nothing in source currently starts a countdown from it.)

```javascript
SCOBotUtil.addEvent(scobot, 'resume', (e) => {
    console.log('Resuming with', e.detail.suspend_data);
});
```

## Auto-wiring vs. explicit control

The constructor wires itself to the browser automatically — most content never calls `initialize()`/`terminate()` directly:

```javascript
// Inside the SCOBot constructor:
SCOBotUtil.addEvent(window, 'loaded', () => this.initSCO());      // 'loaded' -> DOMContentLoaded
SCOBotUtil.addEvent(window, 'beforeunload', () => this.exitSCO());
SCOBotUtil.addEvent(window, 'unload', () => this.exitSCO());
```

`'loaded'` is a shorthand `SCOBotUtil.addEvent` translates to the real `DOMContentLoaded` event — not a typo for `load`, and not dead code; this is genuinely how most content boots without calling `initSCO()` by hand. See the core page's Lifecycle summary for the same note in context.

If you need manual control — a splash screen gating the actual connect, a test harness, a non-DOM environment — call the pieces yourself:

```javascript
const connected = scobot.initialize();   // just the connect, no start()
if (scobot.makeBoolean(connected)) {
    scobot.start();                      // gather launch data, restore, etc.
}
// ... later ...
scobot.terminate();                      // low-level: commits, then LMSFinish/Terminate
```

`terminate()` is the low-level connector call `finish()`/`suspend()`/`timeout()` all end with — it commits pending data first, then calls the real `LMSFinish('')`/`Terminate('')`, and fires `terminated` on success. Calling it directly skips the `cmi.exit` value and status-update logic those three wrap it in — reach for `finish()`/`suspend()`/`timeout()` instead unless you have a specific reason not to.

---

## `exitSCO()` and `exit_type` routing

```javascript
scobot.exitSCO();   // guarded by isConnectionActive()
```

`exitSCO()` first checks `isConnectionActive()` — if the session isn't live, it does nothing at all (no event, no terminate). If it is, it fires `unload`, then switches on `settings.exit_type`:

| `exit_type` | Routes to |
|---|---|
| `'finish'` | `finish()` |
| `'suspend'` | `suspend()` |
| `'timeout'` | `timeout()` |
| anything else (including the default `''`) | `suspend()` — the safety default |

This is why a course that never explicitly sets `exit_type` still suspends cleanly on tab-close instead of silently doing nothing.

## `finish()` / `suspend()` / `timeout()` — the `cmi.exit` values

All three share a guard and a shape: check `isConnectionActive()`, write to `cmi.exit`, optionally run `updateStatus(true)`, flip `isStarted = false`, then `terminate()`. If the session is already closed, each one returns `'false'` immediately and touches nothing else.

| Call | `cmi.exit` | Runs `updateStatus(true)`? | Use for |
|---|---|---|---|
| `scobot.finish()` | `'normal'` | Yes | "Done"/"Submit" — the attempt is over |
| `scobot.suspend()` | `'suspend'` | No | "Save & Exit" — resumable, no status write |
| `scobot.timeout()` | `'time-out'` | Yes | Server/LMS-driven session timeout |

`finish()` also has one more step ahead of the `cmi.exit` write: if `settings.sequencing.nav.request` isn't the default `'_none_'`, it writes that value to `adl.nav.request` first — see [[Single-Pages-Managed-by-LMS-Navigation]] for that pattern.

```javascript
// A "Submit" button:
scorm.setvalue('cmi.score.raw', String(finalScore));
scorm.gradeIt();     // derives scaled/success/completion — see Status-Scoring-and-Progress
scorm.finish();      // cmi.exit = 'normal', status written, session terminated

// A "Save & Exit" button:
scorm.suspend();     // cmi.exit = 'suspend', no status write, session terminated
```

### The `isConnectionActive()` guard, post-5.2.1

Every one of `exitSCO()`/`finish()`/`suspend()`/`timeout()`/`setObjective()`/etc. checks `isConnectionActive()` before doing anything. That guard exists specifically to make double-calls and post-terminate calls safe no-ops rather than writes against a dead connection. Source carries an explicit comment at each of these call sites (`SCOBot.js`, lines 203, 218, 232, 243, 984, 1029) flagging a real historical bug class: a bare `this.isActive` (the *method* reference, not a call) is always truthy as a function object, so an older guard shaped like `if (this.isActive)` would pass even on a terminated session. The regression tests in `tests/content-api.test.js` ("Lifecycle guards" describe block) assert directly against this: calling `suspend()` or `setObjective()` after `terminate()` must return `'false'` and must not touch `cmi.exit` or write new CMI values. If you're writing your own guards around SCOBot calls, always call `isConnectionActive()` — never reference `isActive` (the method) without parentheses, and don't read `scobot.isActive` expecting a boolean (it's a zero-arg method, not a field — see [[Utility-Methods]] for the full `isActive()`/`isConnectionActive()`/`isLMSConnected()` naming map).

---

## Worked example — boot to exit

From the [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md), a real consumer's full lifecycle:

```javascript
import { SCOBot } from '@cybercussion/scobot';

const scorm = new SCOBot({
    debug: debugEnabled,
    prefix: 'SCOBot',
    use_standalone: true,     // failover to the mock LMS if none is found
    compression: true,
    exit_type: 'suspend',     // safety default; finish() overrides at the end
    happyEnding: false,       // gradeIt() is the honest scoring path
    scaled_passing_score: passingScore,
    ...(totals > 0 ? { completion_threshold: 1 } : {})
});

const connected = scorm.initSCO();
log.info(`SCORM initialized (entry: ${scorm.getEntry() || 'ab-initio'}, mode: ${scorm.getMode()})`);

// ... content runs, tracking position/answers via the Content API ...

// On teardown (disconnectedCallback in the player):
if (course.isReviewMode) {
    scorm.suspend();                  // review: never rewrite status
} else if (course.completionPercent === 100) {
    scorm.setvalue('cmi.score.raw', String(course.score));
    scorm.gradeIt();
    scorm.finish();                   // exit normal — the attempt ends
} else {
    scorm.suspend();                  // save-and-resume
}
```

---

## Gotchas

- **`exit_type` default is `''`, not `'suspend'`** — but `exitSCO()`'s `switch` falls through to `suspend()` for any unrecognized value, so the practical default behavior is "always suspends." Set `exit_type` explicitly if you want `finish()` on a hard exit path.
- **You cannot resurrect a terminated session.** Every terminating call and every Content API write method checks `isConnectionActive()` and returns `'false'` immediately once `terminate()` has run — there's no reconnect path within the same `SCOBot` instance.
- **`nolms` fires on a timer, independent of whether `use_standalone` rescues you.** If `initSCO()` seems to work fine (because the standalone mock kicked in) but you also see a `nolms` event, that's expected — see [[Utility-Methods]] for why the timer is scheduled before the standalone fallback check runs.
- **`start()` only runs once per instance.** If you need a truly fresh session mid-page-life, construct a new `SCOBot` instance — don't expect a second `start()` call to re-gather launch data or re-check resume state.

## Related pages

- [[SCORM-SCOBot-Documentation]] — the full Content API reference this page deep-dives
- [[Status-Scoring-and-Progress]] — what `updateStatus(true)` and `gradeIt()` actually write
- [[Suspend-Data-and-Compression]] — the resume-restore model in `start()`, step 3, in depth
- [[The-Comments-API]] — the automatic `comments_lms` pull in `start()`, step 6
- [[Utility-Methods]] — `isConnectionActive()`/`isLMSConnected()`/`isActive()` and the `nolms` timer
- [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) — worked example
