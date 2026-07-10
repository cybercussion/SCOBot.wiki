# Status, Scoring & Progress

## Why this page exists

This is the pipeline the core reference summarizes in a paragraph: `setTotals()` declares the shape, `setObjective()` maintains `cmi.progress_measure` as questions complete, and `gradeIt()` reads all of it back to derive `cmi.score.scaled`, gate `cmi.completion_status`, and gate `cmi.success_status`. It's the single most consequential piece of the Content API to get right — get the gating wrong and a learner either can't complete a course they finished, or gets credit for one they didn't touch. Everything below is read straight from `src/core/SCOBot.js` and cross-checked against the regression tests in `tests/content-api.test.js`.

---

## `setTotals(data)` — restored in 5.2.0

```javascript
scobot.setTotals({
    totalInteractions: '3',   // string, like everything else
    totalObjectives: '3',
    scoreMin: '0',
    scoreMax: '100'
});
// -> 'true' | 'false'
```

Call this **once**, right after connecting — before any `setObjective`/`setInteraction` calls. Two things happen:

1. `this.SCOBotManagedStatus = true` is set **unconditionally**, even if the connection isn't active — this is the flag `updateStatus()` checks later to decide whether it's allowed to manage score/status writes at all. (Everything else in `setTotals` *is* guarded by `isConnectionActive()`.)
2. Each field is individually gated by `isBadValue()` — `totalInteractions`/`totalObjectives` populate `settings.totalInteractions`/`settings.totalObjectives` (the denominators `setObjective` uses for `progress_measure` math, below); `scoreMin`/`scoreMax` are rounded to 7 significant figures (trueRound) and written straight to `cmi.score.min`/`cmi.score.max`.

Omit a field and it's simply skipped — `setTotals` is a partial-update API, unlike `setObjective` (below).

## `setObjective()` maintains `cmi.progress_measure` — in depth

The core reference covers the basic mechanic; here's the full picture including the part that matters on a *resumed* session.

Every `setObjective()` call with `completion_status: 'completed'` triggers a recount: SCOBot re-reads `cmi.objectives._count`, loops every objective's `completion_status` from the CMI (not from any local cache), counts how many are `'completed'`, and divides by `settings.totalObjectives` (from `setTotals`, rounded to 7 places):

```javascript
scobot.setTotals({ totalObjectives: '2', scoreMin: '0', scoreMax: '100' });
scobot.setObjective({ id: 'obj1', completion_status: 'completed', /* ...full shape, see below */ });
// cmi.progress_measure -> 0.5, buffer.progress_measure -> '0.5'
scobot.setObjective({ id: 'obj2', completion_status: 'completed', /* ... */ });
// cmi.progress_measure -> 1, buffer.progress_measure -> '1'
```

Two things worth internalizing:

- **The recount always re-reads the CMI**, so it's correct even if you call `setObjective` in a different order than the objectives were originally declared, or skip one entirely (progress just tops out below 1).
- **`settings.totalObjectives` defaults to `0`** if you never called `setTotals`, which means the `if (this.settings.totalObjectives > 0 && ...)` guard never fires — `setObjective` will happily write everything else but silently skip progress-measure maintenance. If `cmi.progress_measure` isn't moving, check that `setTotals` ran first.

> **`setObjective` is NOT a partial-field API — unlike `setInteraction`.** Only the `score` block is conditional (`if (data.score)`); `success_status`, `completion_status`, `progress_measure`, and `description` are written **unconditionally** on every call. Omit one and SCOBot writes the literal string `"undefined"` into that CMI element — not an empty string, the four-character word. Always pass the full objective shape:

```javascript
scobot.setObjective({
    id: 'obj1',
    score: { scaled: '1', raw: '1', min: '0', max: '1' },   // omit entirely to skip the score block
    success_status: 'passed',        // passed | failed | unknown
    completion_status: 'completed',  // completed | incomplete | not attempted
    progress_measure: '1',
    description: 'Which choices would you pick?'
});
```

## `gradeIt()` — the completion gate restored in 5.2.0

```javascript
scobot.setvalue('cmi.score.raw', '90');
scobot.gradeIt();   // -> 'true'
```

Three things happen, in order:

1. **`score.scaled`.** `(raw - min) / (max - min)`, written to `cmi.score.scaled` at 7 decimal places. If `max === min`, `scaled` is forced to `1` rather than dividing by zero.
2. **`completion_status`** (skipped entirely if the buffer already says `'completed'`). This is the part with the real subtlety: it reads `cmi.progress_measure` **from the CMI directly**, and only falls back to the in-memory `buffer.progress_measure` if the CMI value is empty/`'false'` (i.e., nothing's been committed yet). Then compares that against `buffer.completion_threshold` and writes `'completed'` or `'incomplete'`.
3. **`success_status`** (skipped if the buffer already says `'passed'`). Compares the just-computed `scaled` against `buffer.scaled_passing_score` and writes `'passed'`/`'failed'`.

### Why CMI-first, not buffer-first

The source comment above this block is worth reading verbatim-in-spirit: on a **resumed** session, a brand-new `SCOBot` instance is constructed with `buffer.progress_measure` at its construction default (`"0"`) — `start()` never rehydrates the buffer from the CMI's persisted `progress_measure`. If the learner's final page in the resumed session is non-interactive (no `setObjective` call fires), a buffer-first read would see `"0"` and incorrectly mark the course incomplete even though the CMI holds the real, previously-persisted progress. Reading the CMI first — falling back to the buffer only pre-commit — is what makes `gradeIt()` correct across a resume. This exact scenario is a named regression test:

```javascript
// tests/content-api.test.js — "gradeIt rehydrates progress_measure from CMI on resume"
// Session 1: both objectives complete -> cmi.progress_measure = '1' -> suspend() persists it.
// Session 2 (new SCOBot instance, resumed): learner finishes via a non-interactive page,
// so setObjective never fires this session. gradeIt() must still read the persisted '1'
// from the CMI, not the fresh buffer's '0' default.
expect(sbSession2.getvalue('cmi.completion_status')).toBe('completed');
```

### `completion_threshold` and `scaled_passing_score` — LMS wins (with one asymmetry)

Both are course-authored defaults (`completion_threshold: 0`, `scaled_passing_score: 0.7`) that `start()` attempts to override with LMS-declared values via `cmi.completion_threshold` / `cmi.scaled_passing_score` when present — the SCORM-correct intent. See [[Lifecycle-and-Sessions]], `start()` step 4, for exactly when that lookup happens. But the two don't reach `gradeIt()` the same way, and this is worth knowing precisely rather than assuming symmetry:

- **`completion_threshold`** always writes straight into `this.buffer.completion_threshold` when the LMS declares a valid value — and `gradeIt()` reads `this.buffer.completion_threshold`. This one works as described: LMS wins.
- **`scaled_passing_score`** only reaches the buffer in the *legacy* branch — when the LMS-declared value is `> 1` (the old 0–100 scale correction), it's converted and written directly to `this.buffer.scaled_passing_score`. In the ordinary `≤ 1` case (a normal, already-decimal LMS-declared passing score), `start()` instead writes to `this.settings.scaled_passing_score` — a field `gradeIt()` never reads at all. `this.buffer.scaled_passing_score` is only ever seeded once, from `settings.scaled_passing_score` **at construction time**, before `start()` has run. Net effect: an LMS declaring a normal decimal `cmi.scaled_passing_score` (the common case) does **not** actually change what `gradeIt()` uses to gate `success_status` — only the course-authored constructor option does, unless the LMS's declared value happens to be in the legacy `>1` form. This reads as a real source asymmetry, not documentation error — flagged here rather than silently describing symmetric behavior that isn't there.

## `updateStatus(ending)`

```javascript
// Called internally by finish()/timeout() with ending = true — you don't normally call this directly.
```

Two branches:

- **`SCOBotManagedStatus` is on (you called `setTotals`) and `doNotStatusUntilFinish` is set:** on `ending === true`, this is where the *buffered* score/progress/status values (accumulated across the session without touching the CMI) actually get flushed to `cmi.score.raw`/`.scaled`, `cmi.progress_measure`, `cmi.completion_status`, `cmi.success_status` — all at once, at exit. Useful for LMS platforms that re-launch graded content in review mode and you don't want intermediate values visible mid-session.
- **Otherwise:** fills in `success_status`/`completion_status` from your configured default option strings (`settings.success_status`/`settings.completion_status`), but only where the LMS doesn't already have a real `'passed'`/`'failed'` or `'completed'`/`'incomplete'` value, and **skips entirely if `happyEndingRequest` is already true** (i.e., `happyEnding()` already ran this session).

## `happyEnding()` — the blunt instrument

```javascript
scobot.happyEnding();   // -> 'true' | 'false'
```

Forces `passed`, `completed`, and a 100% score (`raw: '100'`, `min: '0'`, `max: '100'`, `scaled: '1'`) in one call, and sets `progress_measure` to `'1'`. Gated by the `happyEnding` option — `true` by default; set it `false` to disable the method entirely (it returns `'false'` unconditionally if disabled, even when connected). Good for content that genuinely has no graded scoring — a video, a policy-acknowledgment page — not a substitute for `gradeIt()` on anything with real objectives, since the two can produce contradictory CMI state if you mix them.

---

## The 100%-gate pattern — a real consumer

This is the pattern from the [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md), and it's worth studying because it resolves the exact ambiguity `gradeIt()`'s design assumes you'll handle yourself: *when* do you call it?

**Boot — conditional `completion_threshold`:**

```javascript
const options = {
    happyEnding: false,          // gradeIt() is the honest scoring path
    scaled_passing_score: passingScore,
    // Only set completion_threshold when the course actually has interactive
    // pages. A zero-interaction course (title cards, a scorecard) never
    // advances cmi.progress_measure at all — forcing threshold: 1 on it
    // would make it permanently uncompletable.
    ...(totals > 0 ? { completion_threshold: 1 } : {})
};
const scorm = new SCOBot(options);
scorm.initSCO();
scorm.setTotals({
    totalInteractions: String(totals),
    totalObjectives: String(totals),
    scoreMin: '0',
    scoreMax: '100'
});
```

**Per-question — `setInteraction` + `setObjective` together, one objective per interactive page:**

```javascript
// SCOBot's setInteraction persists data.weighting, not data.weight —
// pass both so the template's `weight` field actually reaches the CMI.
scorm.setInteraction({ ...interaction, weighting: interaction.weight });

scorm.setObjective({
    id: interaction.objective || interaction.id,
    score: { scaled: correct ? '1' : '0', raw: correct ? '1' : '0', min: '0', max: '1' },
    success_status: correct ? 'passed' : 'failed',
    completion_status: 'completed',
    progress_measure: '1',
    description: course.currentPage?.title || ''
});
scorm.commit();
```

**Exit — the gate itself:**

```javascript
scorm.setvalue('cmi.score.raw', String(course.score));   // written on every call — a running score
if (course.completionPercent === 100) {
    scorm.gradeIt();                                      // only fires at 100% page completion
}
scorm.commit();
```

The gate is deliberately on the player's own `completionPercent` (page-navigation progress), not on `cmi.progress_measure` — because at 100% page completion, every interactive page has necessarily called `setObjective({completion_status: 'completed'})`, which means `cmi.progress_measure` is already `1` by the time `gradeIt()` runs. The `completion_threshold: 1` set at boot (only for courses with interactive pages) and the `0` default (for courses without any) both resolve correctly at that point — that's *why* the threshold is conditional on `totals > 0` in the first place.

---

## Gotchas

- **`setObjective` writes literal `"undefined"` for any omitted field except `score`.** Covered above — bears repeating, since it's the single most common integration bug: partial "just update the status" calls silently corrupt `success_status`/`completion_status`/`description` unless you pass the whole shape every time.
- **`gradeIt()`'s completion check reads the CMI, not your in-memory state.** If you're testing scoring logic against a fresh mock each time, seed `cmi.progress_measure` (or run through real `setObjective` calls) rather than assuming a prior session's buffer carries over — it doesn't, by design.
- **`happyEnding()` and `gradeIt()`/`setObjective()`-driven scoring can disagree if mixed.** Pick one scoring path per course. The reference player disables `happyEnding` entirely (`happyEnding: false`) specifically to make `gradeIt()` the only path.
- **`totalObjectives` must be set before the first `setObjective({completion_status:'completed'})` call**, or progress-measure maintenance silently no-ops (the `> 0` guard just never passes).
- **LMS-declared `completion_threshold` genuinely wins over your option** — don't assume your `completion_threshold: 1` is what's actually in effect once `start()` has run against a real LMS that declares its own.
- **LMS-declared `scaled_passing_score` mostly does *not* win**, despite the intent — see the asymmetry called out above. In the common case (LMS declares an ordinary 0–1 value), `gradeIt()` keeps using your constructor-time option, not the LMS's value. Only a legacy `>1`-scale LMS declaration actually changes what `gradeIt()` gates against. Don't rely on LMS-side passing-score configuration to override your course's own `scaled_passing_score` option unless you've verified your target LMS reports it on the old 0–100 scale.

## Related pages

- [[SCORM-SCOBot-Documentation]] — the full Content API reference (Scoring & status summary)
- [[Lifecycle-and-Sessions]] — where LMS-declared thresholds get pulled in during `start()`
- [[Suspend-Data-and-Compression]] — the per-page state that usually accompanies objective tracking
- [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) — the 100%-gate pattern in full
