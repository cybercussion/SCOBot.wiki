# SCORM/SCOBot Documentation — the Content API Reference

## About

> First and foremost — this is not the SCORM Runtime Environment. This is a library for the Shareable Content Object (SCO). It locates the SCORM 1.2/2004 Runtime API that the LMS exposes, then gives you a modern, string-safe, promise-free interface on top of it: initialize, get/set value, commit, terminate — plus everything the raw spec makes you build yourself (bookmarking, suspend-data shape, interaction encoding, scoring math, time formatting). If you're looking for the LMS side of the equation — an actual Runtime API to test against — see [scobot.cybercussion.com](https://scobot.cybercussion.com).

SCOBot ships as two layers you use together:

- **`SCOBotBase`** — the connector. Finds the LMS API, initializes/terminates the session, and exposes `setvalue`/`getvalue` with automatic SCORM 1.2 ↔ 2004 translation.
- **`SCOBot`** — the Content API, documented here. It extends `SCOBotBase` and adds the higher-level surface most content actually needs: bookmarking, suspend-data-by-page, interactions, objectives, totals-driven scoring, and lifecycle auto-wiring (load/unload).

This page covers **`SCOBot`** (which is what you'll instantiate for content). For the raw connector surface it's built on, see [[Utility-Methods]].

**Version:** this reference documents **SCOBot 5.2.1**, the release line that restored the higher-level Content API (`setBookmark`, `getBookmark`, `getEntry`, `getSecondsFromStart`, `getInteraction`, `setTotals`, and the `gradeIt()` completion gate) after it had been trimmed down in an earlier 5.x pass. Anything below marked **"restored in 5.2.0"** means: it existed in 4.x, was missing for a stretch of 5.x, and is back — verified against source, not carried over from memory.

**Worked example:** the [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) is a full, real consumer of this API — boot, totals, bookmark/suspend-per-page, interaction+objective recording, and grade/exit — worth reading alongside this page.

---

## Install

### npm / ESM (bundlers, native `<script type="module">`)

```bash
npm install @cybercussion/scobot
```

```javascript
import { SCOBot } from '@cybercussion/scobot';
```

### UMD (script tag, no build step)

```html
<script src="node_modules/@cybercussion/scobot/dist/scobot.umd.cjs"></script>
<!-- Exposes window.SCOBot as a namespace object: { SCOBot, SCOBotBase, SCOBotUtil, SCOBot_API_1484_11 } -->
<script>
  const { SCOBot } = window.SCOBot;   // unwrap the constructor — there's no bare global to `new` directly
  const scobot = new SCOBot({ use_standalone: true });
</script>
```

See [[Using-SCOBot-with-AngularJS-and-Angular-2]] (retitled "Using SCOBot with Frameworks & Modules") for import-map and framework-wrapper patterns.

---

## Initialization — `new SCOBot(options)`

```javascript
import { SCOBot } from '@cybercussion/scobot';

const scobot = new SCOBot({
    debug: true,              // verbose console logging
    use_standalone: true,     // fail over to the built-in mock LMS if none is found
    compression: true,        // lz-string-compress cmi.suspend_data
    exit_type: 'suspend',     // suspend | finish | timeout — routes exitSCO()
    scaled_passing_score: 0.7,
    completion_threshold: 1   // set conditionally in real courses — see [[Status-Scoring-and-Progress]]
});
```

Options merge in this order — each layer can override the one before it — via a plain `Object.assign` (shallow merge, so a partial nested object like `sequencing: { nav: { request: 'finish' } }` **replaces** the whole `sequencing` object rather than merging into it):

1. `SCOBotBase` connector defaults
2. `SCOBot` Content API defaults (`scoBotDefaults`, below)
3. the `options` object you pass to `new SCOBot(options)`

The full merged option surface (both layers, since `new SCOBot(options)` is what you actually call) is in the [Config reference](#config-reference) at the bottom of this page — the highlights:

- **`compression`** (default `false`) — run `cmi.suspend_data` through `lz-string` before writing it. See [[Suspend-Data-and-Compression]].
- **`base64`** (default `false`) — legacy `atob`/`btoa` obfuscation of suspend data. Off by default in 5.x; `compression` is the modern path. Don't combine both — `start()` checks `compression` first, then `base64`, then falls through to a plain `encodeURIComponent`.
- **`happyEnding`** (default `true`) — gates whether `happyEnding()` (below) is allowed to run at all.
- **`exit_type`** (default `''`, inherited from `SCOBotBase`) — `exitSCO()` switches on this to decide `finish()` / `suspend()` / `timeout()`; anything unrecognized (including the default empty string) falls through to `suspend()` as a safety default.
- **`scaled_passing_score`** (default `0.7`) and **`completion_threshold`** (default `0`) — the inputs `gradeIt()` uses to derive `success_status` and gate `completion_status`. `completion_threshold` is overridden by an LMS-declared `cmi.completion_threshold` during `start()`; `scaled_passing_score` is NOT (except via a legacy >1 branch) — see [Scoring & status](#scoring--status) and [[Status-Scoring-and-Progress]] for the asymmetry.

---

## Lifecycle summary

SCOBot auto-wires itself to the browser's `DOMContentLoaded`/`beforeunload`/`unload` events in its constructor — for most content you never call `initialize()`/`terminate()` yourself. (Internally this is requested as `SCOBotUtil.addEvent(window, 'loaded', ...)`; `'loaded'` is a shorthand the event-binding helper translates to `DOMContentLoaded`, a holdover from the legacy player — it is not a typo for the standard `load` event, and auto-init does fire.) The full call graph, resume semantics, and `cmi.exit` routing live on [[Lifecycle-and-Sessions]]; the short version:

| Call | What it does |
|---|---|
| `scobot.initSCO()` | `initialize()` + `start()` in one call: connects to the LMS, then gathers mode/entry, restores suspend data, syncs thresholds, and pulls LMS comments. Fires `load` on success, `exception` on failure. |
| `scobot.exitSCO()` | Guarded by `isConnectionActive()`. Fires `unload`, then routes to `finish()` / `suspend()` / `timeout()` per `settings.exit_type` (default: `suspend()`). |
| `scobot.finish()` | Sets `cmi.exit = 'normal'`, runs `updateStatus(true)`, terminates. Use for a "Done"/"Submit" action. |
| `scobot.suspend()` | Sets `cmi.exit = 'suspend'`, terminates — no status write. Use for "Save & Exit". |
| `scobot.timeout()` | Sets `cmi.exit = 'time-out'`, runs `updateStatus(true)`, terminates. |

All three terminating calls (`finish`/`suspend`/`timeout`) check `isConnectionActive()` first and return `'false'` immediately if the session is already closed — you cannot call them twice or resurrect a terminated connection.

```javascript
// Manual control instead of auto-wiring (rare — most content just lets the
// constructor's load/unload listeners drive this):
const connected = scobot.initSCO();       // 'true' | 'false'
// ... your content runs ...
scobot.finish();                          // or scobot.suspend() / scobot.timeout()
```

---

## Data access — `setvalue` / `getvalue`

> **All CMI values are strings.** SCORM's Run-Time Environment doesn't know what a number or boolean is — it's a string-typed key/value bus, full stop. Pass `'85'`, not `85`. This applies to every Content API method below too: `setTotals`, `setInteraction`, `setObjective`, `setBookmark` all expect their numeric-looking fields as strings.

For anything the Content API doesn't wrap, drop to the raw connector calls — this is the "1:1" escape hatch:

```javascript
scobot.setvalue('cmi.learner_preferences.audio_level', '0.8');
scobot.getvalue('cmi.learner_preferences.audio_captioning');
```

Both `setvalue`/`getvalue` transparently bridge SCORM 1.2 and 2004 syntax so your content code doesn't fork on API version. `getSCORM12Map()` handles this — when the connector is talking to a 1.2 API it rewrites 2004-style names on the way in and out:

| 2004 key | 1.2 key |
|---|---|
| `cmi.location` | `cmi.core.lesson_location` |
| `cmi.entry` | `cmi.core.entry` |
| `cmi.mode` | `cmi.core.lesson_mode` |
| `cmi.exit` | `cmi.core.exit` |
| `cmi.score.raw` / `.min` / `.max` | `cmi.core.score.raw` / `.min` / `.max` |
| `cmi.scaled_passing_score` | `cmi.student_data.mastery_score` |
| `cmi.max_time_allowed` | `cmi.student_data.max_time_allowed` |
| `cmi.learner_id` / `cmi.learner_name` | `cmi.core.student_id` / `cmi.core.student_name` |
| `cmi.session_time` / `cmi.total_time` | `cmi.core.session_time` / `cmi.core.total_time` |
| `cmi.learner_preferences.audio_level` | `cmi.student_preferences.audio` |
| `cmi.learner_preferences.delivery_speed` | `cmi.student_preferences.speed` |
| `cmi.learner_preferences.language` | `cmi.student_preferences.language` |
| `cmi.learner_preferences.audio_captioning` | `cmi.student_preferences.text` |
| `cmi.success_status` / `cmi.completion_status` | both collapse to `cmi.core.lesson_status` |
| `cmi.objectives.N.success_status` / `.completion_status` | `cmi.objectives.N.status` |
| `cmi.interactions.N.timestamp` | `cmi.interactions.N.time` |
| `cmi.interactions.N.learner_response` | `cmi.interactions.N.student_response` |

A few keys have no 1.2 equivalent at all and are silently ignored (return `'false'` from `setvalue`/`getvalue`) rather than thrown at a 1.2 LMS: `cmi.comments_from_lms.*`, `cmi.score.scaled`, `cmi.progress_measure`, `adl.nav.*`. `cmi.exit === 'normal'` also translates to an empty string on 1.2 (it has no `'normal'` exit value), and an interaction `result` of `'incorrect'` becomes 1.2's `'wrong'`.

`getvalue()` normalizes a few rough edges for you: `'undefined'`/`null`/`'null'` responses become `''`, and 1.2's empty-time sentinel `"0000:00:00.0"` also becomes `''`. Both `setvalue` and `getvalue` fire matching `setvalue`/`getvalue` events (see [Events](#events)) and return `'false'` outright if called before `initialize()` succeeds — always guard with `isConnectionActive()` if you're not sure.

---

## Bookmarking — `setBookmark` / `getBookmark`

> **Restored in 5.2.0.**

The classic "where was the learner" pointer, backed by `cmi.location` (255 chars on 1.2, 1000 on 2004).

```javascript
scobot.setBookmark('page_5');   // -> 'true' | 'false'
scobot.getBookmark();           // -> stored location, '' if never set, 'false' if not connected
```

`getEntry()` (also restored in 5.2.0) tells you whether this is a fresh attempt or a resume — SCOBot determines this more reliably than some LMSs report it natively (see [Session info](#session-info)) below.

---

## Suspend data — `setSuspendData` / `setSuspendDataByPageID` / `getSuspendDataByPageID`

Full model, compression, and size-limit details live on [[Suspend-Data-and-Compression]]. The short version: SCOBot keeps `settings.suspend_data` as a single JSON object shaped `{ pages: [] }`, and gives you a per-page-ID helper instead of hand-rolling that blob yourself:

```javascript
// Store or update a page's state — added if the id is new, updated in place otherwise
scobot.setSuspendDataByPageID('page_5', 'Quiz Page', { answered: true, choice: 'b' });

// Read it back (on relaunch, after start() has restored suspend_data)
scobot.getSuspendDataByPageID('page_5');   // -> {answered:true, choice:'b'} or 'false'
```

Both are guarded by `isConnectionActive()` and both call the lower-level `setSuspendData()` internally, which stringifies `settings.suspend_data` and encodes it per your `compression`/`base64` settings before writing `cmi.suspend_data`.

---

## Interactions — `setInteraction` / `getInteraction`

Interactions record a question: timestamp, latency, correct-response pattern(s), the learner's response, and a result — with the wire format differing per interaction type. SCOBot handles the encoding so you pass native JS shapes (arrays, objects) and it produces the SCORM-legal delimited strings (`[,]`, `[.]`, `[:]`, `{case_matters=...}`, etc.) for you, both on write (`encodeInteractionType`) and on read-back (`decodeInteractionType`).

`setInteraction(data)` is a genuine **partial update** — every field is individually gated (`isBadValue`/`undefined` checks), so you only need to send what changed. It writes by numeric index under `cmi.interactions.N.*`; in `interaction_mode: "state"` (default) it looks up an existing index by `data.id` and updates in place, in `"journaled"` mode (or automatically for SCORM 1.2, which is write-mostly by nature) it always appends a new index.

```javascript
scobot.setInteraction({
    id: 'q1',                 // required
    type: 'choice',           // see the 10 types below
    objectives: [{ id: 'obj1' }],
    timestamp: new Date(),    // Date object or ISO string — SCOBot formats it per API version
    correct_responses: [{ pattern: ['a', 'b'] }],
    weighting: '1',           // note: written as "weighting"; getInteraction reads it back as "weight" (below)
    learner_response: ['a', 'c'],
    result: 'incorrect',      // correct | incorrect | neutral
    latency: new Date(),      // Date object -> auto-computed latency vs. timestamp; or pass a pre-formatted duration string
    description: 'Which choices would you pick?'
});
```

If you pass Date objects for `timestamp`/`latency`, SCOBot computes latency for you and formats both per the active SCORM version (`HH:MM:SS.SS` on 1.2, ISO 8601 duration on 2004). If a `learner_response` is present with no explicit `latency`, SCOBot auto-calculates latency from "now" against the interaction's original timestamp.

### The 10 interaction types

SCOBot's encoder supports every type in the SCORM `interactionType` vocabulary. Formats below are still accurate to source — this table is worth keeping bookmarked.

**True-False**
```javascript
scobot.setInteraction({
    id: '1', type: 'true-false',
    objectives: [{ id: '1_1' }],
    timestamp: startTime,
    correct_responses: [{ pattern: 'true' }],   // only one correct answer supported
    weighting: '1',
    learner_response: 'true',
    result: 'correct',
    latency: endTime,
    description: 'This is the question?'
});
```

**Choice** — order of the short identifiers is *insignificant*.
```javascript
scobot.setInteraction({
    id: '2', type: 'choice',
    objectives: [{ id: '2_1' }],
    timestamp: startTime,
    correct_responses: [{ pattern: ['a', 'b'] }],   // SPM: 10 patterns, ids max 36 chars
    weighting: '1',
    learner_response: ['a', 'c'],
    result: 'incorrect',
    latency: endTime,
    description: 'Which choices would you pick?'
});
```

**Sequencing** — order of the short identifiers *is* significant (this is the distinction from Choice).
```javascript
scobot.setInteraction({
    id: '5', type: 'sequencing',
    objectives: [{ id: '5_1' }],
    timestamp: startTime,
    correct_responses: [{ pattern: ['c', 'b', 'a'] }],   // SPM: 5 patterns, ids max 36 chars
    weighting: '1',
    learner_response: ['a', 'c', 'b'],
    result: 'incorrect',
    latency: endTime,
    description: 'Place these options in order'
});
```

**Matching**
```javascript
scobot.setInteraction({
    id: '6', type: 'matching',
    objectives: [{ id: '6_1' }],
    timestamp: startTime,
    correct_responses: [{
        pattern: [                      // SPM: 5 patterns
            ['tile_1', 'target_2'],
            ['tile_2', 'target_1'],
            ['tile_3', 'target_3']
        ]
    }],
    weighting: '1',
    learner_response: [
        ['tile_1', 'target_2'],
        ['tile_2', 'target_1'],
        ['tile_3', 'target_3']
    ],
    result: 'correct',
    latency: endTime,
    description: 'Place these steps in the matching order.'
});
```

**Fill-In**
```javascript
scobot.setInteraction({
    id: '3', type: 'fill-in',
    objectives: [{ id: '3_1' }],
    timestamp: startTime,
    correct_responses: [{
        pattern: {
            case_matters: true,       // optional
            order_matters: true,      // optional
            lang: 'en',                // optional, 2-3 letter code
            words: ['car', 'automobile']
        }
    }],
    weighting: '1',
    learner_response: { lang: 'en', words: ['car', 'automobile'] },
    result: 'correct',
    latency: endTime,
    description: 'Which choices would you pick?'
});
```

**Long Fill-In**
```javascript
scobot.setInteraction({
    id: '4', type: 'long-fill-in',
    objectives: [{ id: '4_1' }],
    timestamp: startTime,
    correct_responses: [{
        pattern: { lang: 'en', case_matters: false, text: "It's been a long day" }
    }],
    weighting: '1',
    learner_response: { lang: 'en', text: "There was one, but it's been a long day." },
    result: 'correct',
    latency: endTime,
    description: 'Which choices would you pick?'
});
```
> SCORM 1.2 has no `long-fill-in` type — `setInteraction` silently downgrades it (and `other`) to `fill-in` when talking to a 1.2 API.

**Performance** — accepts step/value pairs, including numeric ranges per step.
```javascript
scobot.setInteraction({
    id: '7', type: 'performance',
    objectives: [{ id: '7_1' }],
    timestamp: startTime,
    correct_responses: [{
        pattern: {
            order_matters: false,
            answers: [                  // up to 125 choice-style, 250 literal
                ['step_1', { min: 5, max: 6 }],
                ['step_2', 'answer_1'],
                ['step_3', 'answer_3']
            ]
        }
    }],
    weighting: '1',
    learner_response: [
        ['step_1', '5.148'],
        ['step_2', 'answer_1'],
        ['step_3', 'answer_3']
    ],
    result: 'correct',
    latency: endTime,
    description: 'Match some values and fill in a decimal.'
});
```

**Numeric**
```javascript
scobot.setInteraction({
    id: '8', type: 'numeric',
    objectives: [{ id: '8_1' }],
    timestamp: startTime,
    correct_responses: [{ pattern: { min: 10, max: 11 } }],   // only one range allowed
    weighting: '1',
    learner_response: '10.5',
    result: 'correct',
    latency: endTime,
    description: 'Fill in a random decimal like 10.5.'
});
```

**Likert** (survey-style)
```javascript
scobot.setInteraction({
    id: '9', type: 'likert',
    objectives: [{ id: '9_1' }],
    timestamp: startTime,
    correct_responses: [{ pattern: 'strongly_agree' }],   // SPM: 1 pattern
    weighting: '1',
    learner_response: 'strongly_agree',
    result: 'correct',
    latency: endTime,
    description: 'Do you like to answer surveys?'
});
```

**Other** — the escape hatch for anything that doesn't fit the above.
```javascript
scobot.setInteraction({
    id: '10', type: 'other',
    objectives: [{ id: '10_1' }],
    timestamp: startTime,
    correct_responses: [{ pattern: 'Anything we want.' }],
    weighting: '1',
    learner_response: 'Anything we want.',
    result: 'correct',
    latency: endTime,
    description: "What is the 'other' interaction type?"
});
```

### Get Interaction

> **Restored in 5.2.0.**

```javascript
scobot.getInteraction('q1');   // -> decoded object, or 'false' if not found
```

Returns:

```javascript
{
    id, type,
    learner_response,   // decoded back through decodeInteractionType()
    result,
    weight,              // note: reads cmi.interactions.N.weighting, but the key is "weight" here — not "weighting"
    latency,             // '' on SCORM 1.2 (not exposed there)
    timestamp,           // reads .time on 1.2, .timestamp on 2004
    description          // '' on SCORM 1.2 (not exposed there)
}
```

The `weighting` → `weight` field-name mismatch between what you *send* (`setInteraction`'s `data.weighting`) and what you *get back* (`getInteraction`'s `.weight`) is a real asymmetry in the source, not a typo in this doc — code against it accordingly.

Decoding is fully implemented for `true-false`, `choice`, `sequencing`, `matching`, `fill-in`, and `performance`; `numeric`, `likert`, `long-fill-in`, and `other` come back as their raw stored strings (no structured decode).

> Reading interactions back is a SCORM 2004 feature. SCORM 1.2 is effectively write-only for `cmi.interactions` — most 1.2 LMSs won't let you read them, so treat `getInteraction()` as a 2004-era convenience, not a cross-version guarantee.

---

## Objectives — `setObjective` / `getObjective`

```javascript
scobot.setObjective({
    id: '1_1',
    score: { scaled: '0', raw: '0', min: '0', max: '1' },   // optional block — omit entirely to skip score
    success_status: 'unknown',        // passed | failed | unknown
    completion_status: 'not attempted', // completed | incomplete | not attempted
    progress_measure: '0',
    description: 'The answer is a true-false interaction'
});
```

> **Unlike `setInteraction`, `setObjective` is NOT a partial-field API.** Only the `score` block is conditional (`if (data.score)`); `success_status`, `completion_status`, `progress_measure`, and `description` are written unconditionally on every call — omit one and SCOBot writes the string `"undefined"` into that CMI element. Always pass the full objective shape on every call, even when "updating."

`getObjective(id)` reconstructs the object you passed, or returns `'false'` if the id doesn't exist:

```javascript
scobot.getObjective('1_1');
// -> { id, score: {scaled, raw, min, max}, success_status, completion_status, progress_measure, description }
// -> 'false' if not found or not connected
```

### Progress measure maintenance (restored essence, 5.2.0)

If you've declared totals via `setTotals` (below), `setObjective` automatically maintains `cmi.progress_measure` for you: every time you mark an objective `completion_status: 'completed'`, SCOBot recounts how many objectives are `completed` out of `settings.totalObjectives` and writes the ratio to `cmi.progress_measure`. You never compute this yourself — just call `setTotals` once, then `setObjective` per question.

```javascript
scobot.setTotals({ totalObjectives: '2', scoreMin: '0', scoreMax: '100' });
scobot.setObjective({ id: 'obj1', completion_status: 'completed', /* ... */ });
// cmi.progress_measure is now 0.5
scobot.setObjective({ id: 'obj2', completion_status: 'completed', /* ... */ });
// cmi.progress_measure is now 1
```

---

## Scoring & status — `setTotals` / `gradeIt` / `updateStatus` / `happyEnding`

Full walkthrough (including the 100%-gate consumer pattern) lives on [[Status-Scoring-and-Progress]]. Summary:

### `setTotals(data)` — restored in 5.2.0

Declare totals **once**, right after connecting, so SCOBot can manage scoring and progress on your behalf. This also flips on `SCOBotManagedStatus` internally, which `updateStatus()` checks at exit.

```javascript
scobot.setTotals({
    totalInteractions: '3',
    totalObjectives: '3',
    scoreMin: '0',
    scoreMax: '100'
});
```

### `gradeIt()` — the completion gate restored in 5.2.0

Derives `cmi.score.scaled` from raw/min/max, then gates `cmi.completion_status` against `completion_threshold` and `cmi.success_status` against `scaled_passing_score`:

```javascript
scobot.setvalue('cmi.score.raw', '90');   // gradeIt's input
scobot.gradeIt();                          // -> 'true'
```

- **`score.scaled`** = `(raw - min) / (max - min)`, written to `cmi.score.scaled`. If `max === min`, scaled is forced to `1` (avoids a divide-by-zero).
- **`completion_status`** — reads `cmi.progress_measure` from the CMI directly (falling back to the in-memory buffer only if the CMI hasn't been written yet, e.g. before any `setObjective` call), compares it against the effective `completion_threshold`, and sets `'completed'` or `'incomplete'`. Reading CMI first (rather than trusting the in-process buffer) matters on a *resumed* session where a new `SCOBot` instance never saw the prior session's `setObjective` calls — the persisted CMI value is the only authoritative source there.
- **`success_status`** — compares the freshly-computed `scaled` against `scaled_passing_score` and sets `'passed'`/`'failed'`. Skipped (left alone) if `success_status` was already `'passed'`.

`completion_threshold` honors an LMS-declared value: during `start()`, if `cmi.completion_threshold` is present and not `'false'`/`'-1'`, SCOBot writes it straight into the grading buffer `gradeIt()` reads — the course-authored default only applies when the LMS doesn't declare one. `scaled_passing_score` gets a look-up during `start()` too, but the result is asymmetric: only the legacy branch (LMS value greater than `1`, a 0–100 scale some 1.2-era platforms use, divided down to a 0–1 decimal) reaches the grading buffer. An ordinary ≤ 1 LMS-declared value lands in `settings`, which `gradeIt()` never reads — the constructor option effectively stands. Full detail on [[Status-Scoring-and-Progress]].

### `updateStatus(ending)`

Called internally by `finish()`/`timeout()` (with `ending = true`) — not usually something you call directly. If `SCOBotManagedStatus` is on (i.e., you called `setTotals`) and `doNotStatusUntilFinish` is set, this is where the buffered score/progress/status values actually get written to the CMI (deferred until exit — useful for platforms that re-launch graded content in review mode). Otherwise it fills in `success_status`/`completion_status` defaults from your configured option strings, but only where the LMS doesn't already have a real value set, and skips entirely if `happyEnding()` already ran (`happyEndingRequest` flag).

### `happyEnding()`

The blunt instrument: force `passed`, `completed`, and a 100% score in one call. Gated by the `happyEnding` option (default `true` — set it `false` to disable the method entirely, which the reference player does since it uses `gradeIt()` as its honest scoring path instead).

```javascript
scobot.happyEnding();   // -> 'true' | 'false'
```

If you're also using Objectives/Interactions, be aware `happyEnding()` and SCOBot's own scoring math can disagree — it's a shortcut for content that genuinely doesn't need graded scoring (a video, a presentation), not a substitute for `gradeIt()`.

---

## Session info

```javascript
scobot.getMode();                 // 'normal' | 'browse' | 'review' — captured by start()
scobot.getEntry();                // '' | 'ab-initio' | 'resume' — restored in 5.2.0
scobot.getSecondsFromStart();     // elapsed seconds since start(), 2-decimal round — restored in 5.2.0
```

`getMode()` is overridden at the `SCOBot` level — the `SCOBotBase` connector's own `getMode()` reads `API.mode`, a field that's never actually populated by the connector, so always call it on your `SCOBot` instance, not a bare `SCOBotBase`.

Some LMSs don't report `cmi.entry` reliably. SCOBot compensates: if `entry` comes back empty *and* suspend data was successfully restored, it locally sets `entry` to `'resume'` so your content can trust `getEntry()` over the raw CMI value.

### `isConnectionActive()` vs. `isLMSConnected()` — do not conflate

These answer different questions and diverge after `terminate()`:

- **`isConnectionActive()`** — is the session live *right now*? Backed by `API.isActive`, which flips `true` on a successful `initialize()` and back to `false` on `terminate()`. This is the guard every Content API method uses internally before writing.
- **`isLMSConnected()`** — was an LMS API ever found? Backed by `API.connection`, set once during `init()`'s API search and never reset. It stays `true` even after the session terminates — useful for "should I show LMS-only UI at all," not "can I write right now."

Full connector-level surface (`checkLatency()`, `debug()`, `isBadValue()`/`trueRound()` as public prototype helpers, etc.) lives on [[Utility-Methods]].

---

## Comments

Full API (including the 4.x auto-timestamp signature change and the Moodle instructor-feedback flow) is on [[The-Comments-API]]. Quick reference:

```javascript
scobot.getCommentsFromLMS();          // -> [{comment, location, timestamp}] or 'false'
scobot.getCommentsFromLearner();      // -> [{comment, location, timestamp}], [] if none, or 'false' if not connected
scobot.addLearnerComment('Great course!', 'page_5');   // location is optional, timestamp is automatic
```

`start()` also pulls LMS comments automatically and fires a `comments_lms` event (below) if any exist — you don't have to call `getCommentsFromLMS()` yourself just to know whether there's something to show.

---

## Events

SCOBot fires DOM-style custom events via `SCOBotUtil.addEvent`/`triggerEvent`. Every event below is a real `triggerEvent` call site, verified against source — nothing here is aspirational:

```javascript
SCOBotUtil.addEvent(scobot, 'load', (e) => {
    // initSCO() succeeded — safe to start rendering content now
});
```

| Event | Fired from | Payload | Notes |
|---|---|---|---|
| `load` | `initSCO()` | — | The primary "safe to begin" signal. Fires only after `initialize()` reports connected. |
| `unload` | `exitSCO()` | — | Fires before the terminating call (`finish`/`suspend`/`timeout`) runs — your last chance to wrap up. |
| `resume` | `start()` | `{ suspend_data }` | Fires when a prior session's suspend data was found and successfully parsed. |
| `comments_lms` | `start()` | `{ data }` | Fires when `getCommentsFromLMS()` (run automatically during `start()`) returns anything other than `'false'`. |
| `exception` | `initSCO()` | `{ error }` | Fires when `initialize()` fails — the LMS API couldn't be reached or didn't report success. |
| `nolms` | `SCOBotBase.init()` | `{ msg }` | Fires ~1 second after construction if no LMS API could be located at all. The timer is scheduled before the `use_standalone` fallback check, so it still fires even when `use_standalone` rescues the session with the mock LMS — don't treat `nolms` alone as "content will not persist." |
| `terminated` | `terminate()` | — | Low-level connector event; fires after a successful terminate call. |
| `getvalue` | every `getvalue()` call | `{ n, v, error: {code, message, diagnostic} }` | Chatty — useful for a debug/trace log, not for normal content flow. |
| `setvalue` | every `setvalue()` call | `{ n, v, error: {code, message} }` | Same as `getvalue`, but no `diagnostic` field — that's getvalue-only. |
| `StoreData` | the standalone mock API | (mock-specific) | Only fires when `use_standalone: true` and no real LMS was found — rebroadcast from the mock so you can observe local persistence. |

---

## Config reference

The full merged option surface for `new SCOBot(options)` — connector layer first, then the Content API layer on top of it.

### Connector options (`SCOBotBase`)

| Option | Default | Notes |
|---|---|---|
| `debug` | `false` | Enables console logging via `debug(msg, lvl)` (levels: 1 error, 2 warn, 3 info, 4 log). |
| `throw_alerts` | `false` | Accepted but currently a no-op — nothing in source reads it. |
| `prefix` | `'SCOBotBase'` | Log-line prefix. **Not** auto-changed to `'SCOBot'` by the Content API layer — pass `{ prefix: 'SCOBot' }` explicitly if you want that (the reference player does). |
| `exit_type` | `''` | `suspend` \| `finish` \| `timeout`. Empty/unrecognized falls through to `suspend()` in `exitSCO()`. |
| `success_status` | `''` | Default fill-in value `updateStatus()` uses if the LMS has no real value yet. |
| `use_standalone` | `false` | If no LMS API is found, fail over to the built-in mock (`SCOBot_API_1484_11`) with `localStorage` persistence instead of failing outright. |
| `time_type` | `'UTC'` | `UTC` \| `GMT` \| `''`. Affects interaction timestamp formatting. |
| `cmi` | `null` | Pass a pre-seeded runtime object into the mock API for non-LMS testing. |

### Content API options (`SCOBot` — `scoBotDefaults`)

| Option | Default | Notes |
|---|---|---|
| `interaction_mode` | `'state'` | `'state'` updates an interaction by id in place; `'journaled'` always appends a new entry (history). SCORM 1.2 always behaves as journaled regardless of this setting. |
| `launch_data_type` | `'querystring'` | `'querystring'` (spec-standard) or `'json'` — how `cmi.launch_data` gets parsed into `settings.launch_data`. |
| `initiate_timer` | `true` | Reserved for `max_time_allowed` timer management. |
| `scorm_strict` | `true` | Intended to truncate values exceeding common LMS length limits. |
| `scorm_edition` | `'3rd'` | SCORM 2004 edition hint. |
| `scorm_status_persist` | `'success_status'` | On SCORM 1.2, controls whether `updateStatus()` treats `completion_status` as the persisted value in the collapsed `lesson_status` field. |
| `useJSONSuspendData` | `true` | `JSON.stringify`/`parse` the suspend-data object. Turn off only if you manage the shape entirely yourself. |
| `suspend_data` | `{ pages: [] }` | The live suspend-data object; see [[Suspend-Data-and-Compression]]. |
| `base64` | **`false`** | Legacy `atob`/`btoa` obfuscation. Default flipped to `false` in 5.x (`compression` is preferred). |
| `compression` | `false` | `lz-string`-compress `cmi.suspend_data`. |
| `happyEnding` | `true` | Gates whether `happyEnding()` is callable. |
| `doNotStatusUntilFinish` | `false` | Defer score/status writes until `finish()`/`timeout()` instead of writing as you go. |
| `sequencing.nav.request` | `'_none_'` | If set to a real SCORM 2004 navigation request, `finish()` writes it to `adl.nav.request` before terminating. |
| `scaled_passing_score` | `0.7` | Input to `gradeIt()`'s success calculation; overridable by an LMS-declared `cmi.scaled_passing_score`. |
| `completion_threshold` | `0` | Input to `gradeIt()`'s completion gate; overridable by an LMS-declared `cmi.completion_threshold`. |
| `max_time_allowed` | `''` | Captured from `cmi.max_time_allowed` during `start()`. |

---

## Related pages

- [[Lifecycle-and-Sessions]] — the full initSCO/start/exit call graph and `cmi.exit` semantics
- [[Suspend-Data-and-Compression]] — the `{pages:[]}` model, compression, and size limits
- [[Status-Scoring-and-Progress]] — the totals → objectives → gradeIt pipeline in depth
- [[The-Comments-API]] — LMS/learner comments and the Moodle instructor-feedback flow
- [[Utility-Methods]] — the connector-level surface: latency, debug, and internal helpers
- [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) — worked example
