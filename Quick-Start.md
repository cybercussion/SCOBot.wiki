All the configuration, all the APIs, all the docs = fatigue. Totally get it.

Bypassing the full [[SCORM-SCOBot-Documentation|core reference]], this is as lean as it gets — the same sequence the [npm README](https://github.com/cybercussion/SCOBot#readme)'s quick start walks through, condensed.

## 1. Install

```bash
npm install @cybercussion/scobot
```

```javascript
import { SCOBot } from '@cybercussion/scobot';
```

No bundler? See [[Using-SCOBot-with-AngularJS-and-Angular-2|Using SCOBot with Frameworks & Modules]] for native `<script type="module">`, import maps, and the UMD script-tag fallback.

## 2. Initialize and connect

```javascript
const scobot = new SCOBot({
    debug: true,             // console logging
    use_standalone: true,    // fail over to the built-in mock LMS if none is found
    compression: true,       // lz-string-compress cmi.suspend_data
    exit_type: 'suspend'     // default exit routing
});

// initSCO() = initialize() + start(): learner info, entry/mode, suspend restore — one call.
if (scobot.initSCO() === 'true') {
    console.log(`Connected. Mode: ${scobot.getMode()}, Entry: ${scobot.getEntry() || 'ab-initio'}`);
}
```

You almost never need to call this explicitly, either — SCOBot's constructor already wires `initSCO()`/exit to the browser's load/unload events. See [[Lifecycle-and-Sessions]] for the auto-wiring detail; the explicit call above is for content that wants to control exactly when the connection happens.

## 3. Declare totals — once

```javascript
scobot.setTotals({
    totalInteractions: '3',
    totalObjectives: '3',
    scoreMin: '0',
    scoreMax: '100'
});
```

SCOBot uses this to maintain `cmi.progress_measure` for you as objectives complete, and `gradeIt()` (step 6) gates completion on it.

## 4. Bookmark + per-page state

```javascript
scobot.setBookmark('page_5');
scobot.setSuspendDataByPageID('page_5', 'Quiz Page', { answered: true, choice: 'b' });

// ...on relaunch:
scobot.getBookmark();
scobot.getSuspendDataByPageID('page_5');
```

No hand-rolled `suspend_data` JSON blob to manage — SCOBot owns the `{ pages: [] }` shape. Full model on [[Suspend-Data-and-Compression]].

## 5. Record a question — interaction and objective

```javascript
scobot.setInteraction({
    id: 'q1',
    type: 'choice',               // true-false, choice, matching, fill-in, performance, ...
    learner_response: ['b'],      // SCOBot handles the SCORM encoding
    result: 'correct',
    weighting: '1',
    timestamp: new Date().toISOString(),
    latency: 'PT12S'
});

scobot.setObjective({
    id: 'q1',
    score: { scaled: '1', raw: '1', min: '0', max: '1' },
    success_status: 'passed',
    completion_status: 'completed',
    progress_measure: '1',
    description: 'Question 1'
});

// ...read back any time:
scobot.getInteraction('q1');
scobot.getObjective('q1');
```

## 6. Grade and exit

```javascript
scobot.setvalue('cmi.score.raw', '90');   // gradeIt's input (min/max from setTotals)
scobot.gradeIt();                          // derives score.scaled + success_status, gates completion
scobot.finish();                           // ends the attempt — or suspend() to save-and-resume
```

`gradeIt()` and `finish()` are both source-verified against `src/core/SCOBot.js` — full mechanics on [[Status-Scoring-and-Progress]] and [[Lifecycle-and-Sessions]].

> **All CMI values are strings.** `scobot.setvalue('cmi.score.raw', String(90))`, not `90`. This applies to every Content API call above too — `setTotals`, `setInteraction`, `setObjective`, `setBookmark` all expect their numeric-looking fields as strings.

## The raw escape hatch

Anything the Content API doesn't wrap is still one call away:

```javascript
scobot.setvalue('cmi.location', 'slide_5');
scobot.getvalue('cmi.learner_preferences.audio_level');
```

Both transparently bridge SCORM 1.2 ↔ 2004 syntax — see [[SCORM-SCOBot-Documentation]]'s Data access section for the full key-mapping table.

## No LMS handy? Develop against the standalone mock

`use_standalone: true` (already set above) fails over to SCOBot's built-in mock LMS — same `SCOBot_API_1484_11` mock the test suite uses (see [[Editing-the-QUnit-tests|Testing SCOBot (vitest)]]) — persisting everything to `localStorage` under the key `SCOBot_Mock_Data`. Everything in steps 2–6 behaves identically against it: `initSCO()`, `commit()`, bookmarking, interactions, the works. This is the fastest dev loop — no LMS, no package, no upload, just a browser tab and a refresh.

## UMD (script tag, no build step)

```html
<script src="node_modules/@cybercussion/scobot/dist/scobot.umd.cjs"></script>
<script>
  // The UMD build exposes window.SCOBot as a namespace object bundling all
  // named exports — unwrap the constructor rather than `new`-ing it directly.
  const { SCOBot } = window.SCOBot;
  const scobot = new SCOBot({ use_standalone: true });
  scobot.initSCO();
</script>
```

## When you're ready to test for real

* Package your content using SCORM 1.2 or SCORM 2004.
* [SCOBot Packager](https://cybercussion.com/scobot/packager) — bundles content and previews it against real SCORM Runtime APIs locally before it ever touches a customer's LMS.
* [scobot.cybercussion.com](https://scobot.cybercussion.com) — upload the package and verify tracking against a real runtime, view the data model live, and debug LMS communication issues.
* Deploy on your target LMS, assign, and test.

## Related pages

- [[SCORM-SCOBot-Documentation]] — the full Content API reference
- [[Using-SCOBot-with-AngularJS-and-Angular-2|Using SCOBot with Frameworks & Modules]] — ESM, import maps, and framework wrapping
- [[Editing-the-QUnit-tests|Testing SCOBot (vitest)]] — the mock APIs and how the test suite runs
- [[Lifecycle-and-Sessions]] · [[Status-Scoring-and-Progress]] · [[Suspend-Data-and-Compression]] — the mechanics behind steps 2, 3/6, and 4 above
