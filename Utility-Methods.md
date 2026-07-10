# Utility Methods

## Why this page exists

Below the Content API (`SCOBot`) sits the connector (`SCOBotBase`) — the layer that actually finds the LMS, tracks connection state, and does time/latency bookkeeping. Most content never touches this layer directly beyond `setvalue`/`getvalue`, but a handful of its methods are genuinely useful diagnostics, and a couple of naming collisions in this area have caused real bugs. This page is the connector-level surface: connection-state queries, latency, debug logging, and the small math/validation helpers that live alongside them. Verified against `src/connector/SCOBotBase.js` and `src/core/SCOBot.js`.

---

## `isConnectionActive()` vs. `isLMSConnected()` vs. `isActive()` — three methods, do not conflate

These look interchangeable and answer three different questions:

| Method | Backed by | Answers | Resets on `terminate()`? |
|---|---|---|---|
| `isConnectionActive()` | `this.API.isActive` | Is the session live *right now*? | Yes — flips `false` |
| `isActive()` | `this.API.isActive` (identical body to `isConnectionActive()`) | Same question, older/shorter name | Yes |
| `isLMSConnected()` | `this.API.connection` | Was an LMS API *ever* found during `init()`? | **No** — stays `true` for the life of the instance |

```javascript
scobot.isConnectionActive();   // 'live right now' — the guard every Content API write uses
scobot.isLMSConnected();       // 'an LMS was found at some point' — doesn't mean you can write
```

Use `isConnectionActive()` (or its twin `isActive()`) before any write you're not sure is safe. Use `isLMSConnected()` only for "should I show LMS-only UI at all" — it stays `true` even after a clean `finish()`, so it's useless as a write guard.

### The naming trap that caused a real bug

`isActive` exists as **both** a boolean-valued field (`this.API.isActive`) **and** a zero-argument method on the instance (`this.isActive()`) — same word, different things, at different object depths. An older guard shaped like `if (this.isActive)` (missing the parens, and/or reading the wrong depth) evaluates the *method reference itself*, which is a function object — always truthy, regardless of connection state. Every terminating and write method in `SCOBot.js` (`exitSCO`, `finish`, `suspend`, `timeout`, `setObjective`, `getObjective`) carries a source comment flagging this explicitly and calls `isConnectionActive()` instead. The regression tests in `tests/content-api.test.js` ("Lifecycle guards" describe block) assert that `suspend()`/`setObjective()` correctly return `'false'` and touch nothing after `terminate()` — that's this bug class, pinned down. If you're writing your own connection guards around SCOBot, always **call** `isConnectionActive()`; never branch on a bare method reference.

---

## `checkLatency()`

```javascript
scobot.checkLatency();   // -> average round-trip ms per getvalue() call, as a 2-decimal string, e.g. "200.00"
```

Returns `SCOBotUtil.calcAverage(this.settings.latency_arr)` — the average of every entry SCOBot has pushed to `settings.latency_arr` since construction. That array is populated automatically, once per `getvalue()` call, timing the gap between issuing the LMS request and getting a response back:

```javascript
// inside getvalue(), every call:
const start = new Date();
// ... LMSGetValue / GetValue ...
const end = new Date();
this.settings.latency_arr.push({ lat: Number(end) - Number(start), v: n });
```

`calcAverage` returns `"0.00"` if the array is empty (nothing read yet), and a two-decimal-place string otherwise (via `.toFixed(2)`) — `checkLatency()` itself takes no arguments and needs no setup; it's live from construction.

This method has one notable history: for years it existed in source but was undocumented anywhere in the public wiki except a single mention inside [[General-Problems]]'s latency section (`scorm.checkLatency()`, referenced there for exactly this purpose — spotting slow LMS commits). It's real, it's tested (`tests/scorm2004.test.js`: seeding `settings.latency_arr` manually and asserting `checkLatency()` returns `"200.00"`), and it now has a proper home here.

```javascript
// A simple debug overlay:
setInterval(() => {
    console.log(`Avg LMS round-trip: ${scobot.checkLatency()}ms`);
}, 5000);
```

## `getSecondsFromStart()`

```javascript
scobot.getSecondsFromStart();   // -> elapsed seconds since start(), 2-decimal round
```

Technically a `SCOBot` (Content API layer) method, not `SCOBotBase` — grouped here because it's the same kind of session-diagnostic utility as `checkLatency()`. Computes `(Date.now() - settings.startTime) / 1000`, rounded via `trueRound(..., 2)` (below). `settings.startTime` is stamped once, at the top of `start()` — see [[Lifecycle-and-Sessions]]. **Restored in 5.2.0** with a correctness fix: the 4.x original computed `startTime - now`, which is negative; 5.x source carries an explicit comment noting the correction. If you're comparing against very old integration notes, expect the sign to be flipped from what they describe.

## `debug(msg, lvl)` — callable, plus the `debug` option

```javascript
new SCOBot({ debug: true });   // turns logging on at all
scobot.debug('Custom trace message', 3);   // and it's directly callable, any time
```

`debug` does double duty: it's a boolean constructor option that gates whether logging happens at all, **and** a method you can call directly with your own messages — same log-level scheme SCOBot uses internally:

| `lvl` | Console method |
|---|---|
| `1` | `console.error` |
| `2` | `console.warn` |
| `3` | `console.info` |
| `4` | `console.log` |
| anything else / omitted | `console.log` (default case) |

If `settings.debug` is `false`, every call to `debug()` (yours or SCOBot's internal ones) is a silent no-op — it's not a log-level filter, it's an all-or-nothing switch. Pair it with `prefix` (default `'SCOBotBase'` — **not** auto-changed to `'SCOBot'` by the Content API layer; pass `{ prefix: 'SCOBot' }` explicitly if you want your own logs to read that way, the way the reference player does) to keep your own trace lines visually distinct from SCOBot's.

## `isBadValue(v)` / `trueRound(v, dec)` — public prototype helpers

```javascript
scobot.isBadValue(null);        // true
scobot.isBadValue(undefined);   // true
scobot.isBadValue('NaN');       // true
scobot.isBadValue('');          // true
scobot.isBadValue('valid');     // false

scobot.trueRound(10.12345678, 7);   // 10.12346
scobot.trueRound(10.1, 2);          // 10
```

Both live on the `SCOBot` class under a source comment reading `// --- Internal Helpers ---`, but they're plain instance methods with no privacy enforcement — genuinely callable from content code, and SCOBot uses them internally throughout (`setTotals`, `setInteraction`, `setObjective`'s progress-measure math all call `isBadValue`/`trueRound`). `isBadValue` checks membership in a fixed sentinel string (`'|null|undefined|false|NaN|| |'`) rather than doing type coercion — worth knowing if you're deciding whether to reuse it for your own validation versus writing your own falsy-ish check; it treats the literal string `'NaN'` and an empty string as bad, but wouldn't catch, say, `0` (the number `0` isn't in the sentinel list and isn't `''`).

`trueRound` is `parseFloat(v.toPrecision(dec))` — precision (significant figures), not fixed decimal places, which is why `trueRound(10.1, 2)` returns `10`, not `10.10`.

---

## Worked example — a debug harness

```javascript
import { SCOBot } from '@cybercussion/scobot';

const scorm = new SCOBot({
    debug: true,
    prefix: 'MyCourse',
    use_standalone: true
});

scorm.initSCO();

document.querySelector('#diag-panel').textContent = JSON.stringify({
    connectionActive: scorm.isConnectionActive(),
    lmsEverFound: scorm.isLMSConnected(),
    avgLatencyMs: scorm.checkLatency(),
    secondsElapsed: scorm.getSecondsFromStart()
});

scorm.debug(`MyCourse: diagnostics rendered at ${scorm.getSecondsFromStart()}s`, 3);
```

---

## Gotchas

- **`nolms` fires on a fixed timer, regardless of whether `use_standalone` rescues the session.** `init()` schedules the `nolms` event (`setTimeout(..., 1000)`) as soon as no real LMS API is found — *before* it checks `settings.use_standalone`. So a course with `use_standalone: true` that successfully fails over to the mock LMS will still see `nolms` fire about a second later. Treat `nolms` as "no real LMS API was found," not as "your data will not be persisted" — the mock may well be persisting to `localStorage` at that same moment. Don't wire a "your progress isn't being saved" warning banner directly to this event without also checking `settings.standalone`.
- **`isActive` vs `isActive()`** — see above. This is the single most common source of "why did my guard let a dead-session write through" bugs in this codebase's own history. Always call it.
- **`getMode()` has two different implementations depending on which class you're holding.** `SCOBotBase.getMode()` reads `this.API.mode`, a field that's never actually populated anywhere in the connector — always `''`. `SCOBot` overrides it to return `settings.mode` (captured during `start()`). Since you always instantiate `SCOBot`, not a bare `SCOBotBase`, this mostly doesn't bite — but if you ever find yourself holding a raw `SCOBotBase` reference (a test harness, a custom subclass), don't expect `getMode()` to work. Full detail on [[SCORM-SCOBot-Documentation]]'s Session info section.
- **`checkLatency()`'s array grows for the life of the instance** — every `getvalue()` call, no cap, no reset method in source. On a very long-running SCO with thousands of reads, this is an unbounded array; not likely to matter for typical course lengths, but worth knowing if you're doing something unusual (a long-lived kiosk session, for instance).

## Related pages

- [[SCORM-SCOBot-Documentation]] — the full Content API reference
- [[Lifecycle-and-Sessions]] — where `settings.startTime` is stamped and the `nolms` timer's context
- [[Status-Scoring-and-Progress]] — `isBadValue`/`trueRound` in their primary internal use
- [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) — worked example
