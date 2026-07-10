# Testing SCOBot (vitest)

> **The test suite moved off QUnit.** SCOBot 5.x's tests are [Vitest](https://vitest.dev/) unit tests against `jsdom`, living in `tests/*.test.js` in the SCOBot repo. The filename of this wiki page is unchanged so old links still resolve, but everything below describes the current suite — there's no QUnit HTML runner in the loop for the supported test path anymore. The original QUnit HTML harnesses are preserved under `tests/legacy/` for historical reference (they aren't collected by Vitest's `include` glob and don't run in CI) — see [Legacy QUnit harnesses](#legacy-qunit-harnesses-not-run-in-ci) below if you're hunting for them.

## Running the suite

```bash
npm install
npm test              # runs `vitest` — watch mode locally, single run under CI
npx vitest run         # explicit one-shot run, any environment
npx vitest run tests/content-api.test.js   # a single file
npm run coverage       # vitest run --coverage (v8 provider)
```

CI (`.github/workflows/ci.yml`) runs `npm test` on Node 18.x and 20.x against every push/PR to `v5` — Vitest detects the non-interactive environment and runs once rather than staying in watch mode.

## The mock APIs

Tests never talk to a real LMS — they construct one of SCOBot's two bundled mock Runtime APIs directly and point SCOBot at it:

| Mock | File | Simulates |
|---|---|---|
| `SCOBot_API_1484_11` | `src/mocks/SCOBot_API_1484_11.js` | SCORM 2004's `API_1484_11` interface. This is the same mock `use_standalone: true` fails over to at runtime — testing against it and developing against it are the same code path. |
| `MockAPI_12` | `tests/mocks/MockAPI_12.js` | SCORM 1.2's `API` interface, for the 1.2 ↔ 2004 bridging tests (`tests/scorm12.test.js`). |

Both implement the real `Initialize`/`SetValue`/`GetValue`/`Commit`/`Terminate` (and 1.2's `LMSInitialize`/etc.) surface with in-memory state, so SCOBot's connector code runs unmodified against them — no test-only branches in `src/`.

## The pattern: `tests/content-api.test.js`

This is the file to copy when you're adding a test for a new or changed method. The shape:

```javascript
import { describe, it, expect, beforeEach } from 'vitest';
import SCOBot from '../src/core/SCOBot.js';
import SCOBot_API_1484_11 from '../src/mocks/SCOBot_API_1484_11.js';

describe('Content API additions (5.2.0)', () => {
    let scobot;

    beforeEach(() => {
        document.body.innerHTML = '';
        window.API_1484_11 = undefined;
        window.API = undefined;
        window.API_1484_11 = new SCOBot_API_1484_11();   // plant the mock where init() looks for it
        scobot = new SCOBot();
        scobot.initSCO();
    });

    describe('Bookmarking', () => {
        it('setBookmark stores cmi.location and getBookmark returns it', () => {
            expect(scobot.setBookmark('page_4')).toBe('true');
            expect(scobot.getBookmark()).toBe('page_4');
        });
    });
});
```

The `beforeEach` block is the whole trick: plant the mock on `window` under the name SCOBot's `init()` searches for (`window.API_1484_11` for 2004, `window.API` for 1.2 — see `tests/scorm12.test.js`), *then* construct `SCOBot` and call `initSCO()`. Every subsequent `it()` gets a freshly connected instance with no state from the previous test.

Other tests worth knowing about while you're in there:

- **`tests/mock_strictness.test.js`** — tests the mock API's own SCORM-spec enforcement (write-order dependencies like "set `cmi.interactions.N.id` before `.type`," duplicate-ID rejection, write-only fields returning error `405` on read). Useful if you're extending the mock itself, not SCOBot.
- **`tests/basic.test.js`** / **`tests/scobot.test.js`** / **`tests/scorm2004.test.js`** — core connector and Content API coverage.
- **`tests/scorm12.test.js`** — the 1.2 ↔ 2004 key-mapping table exercised end-to-end (see [[SCORM-SCOBot-Documentation]]'s Data access section for the mapping itself).

Every test file is real vitest — `describe`/`it`/`expect`/`beforeEach`/`afterEach`/`vi` from the `vitest` package, `jsdom` as the DOM environment (`vite.config.js`'s `test.environment: 'jsdom'`). No SCOBot-specific test framework to learn.

## Why tests fail that "work locally"

This carries over from the QUnit era and is still true: a failing assertion doesn't always mean broken code.

- **Course-specific thresholds.** `scaled_passing_score`/`completion_threshold` in your `imsmanifest.xml` (`minNormalizedMeasure`/`completionThreshold`) can differ from what a generic test expects — a test asserting `'incomplete'` can legitimately see `'completed'` against a course authored with a `0` threshold. See [[Status-Scoring-and-Progress]] for how `gradeIt()` derives these.
- **Launch data differences.** `cmi.launch_data` content is course-specific; don't assume a fixture's launch data matches your content.
- **Cosmetic vs. real failures.** Timezone/offset differences in date-format assertions, or an old browser's ISO 8601 duration parsing landing a few milliseconds off, are not the same class of bug as a broken `setInteraction()` encode.

## These are meant to be edited

Fine-tune the suite to your own scoring and progress protocols — if your content only ever sets score and completion status, you don't need interaction/objective coverage. Add your own `*.test.js` files under `tests/` following the `content-api.test.js` shape above; anything matching `tests/**/*.{test,spec}.js` (per `vite.config.js`) is picked up automatically.

## Legacy QUnit harnesses (not run in CI)

`tests/legacy/` still has the original QUnit HTML runners (`qunit_SCOBot_dev_full.html`, `qunit_SCOBot_prod_basic.html`, `qunit_SCOBot_prod_full.html`, `qunit_SCOBotBase.html`) plus the era's built library (`js/scorm.bot.min.js`, `js/scorm.bot.pack.js`) and QUnit test scripts (`js/test/scobot.js`, `scobot_basic.js`, `scobot-prod.js`, `scobotbase.js`) — kept for anyone diffing old behavior against new, not part of the supported test path. (The HTML runners also reference a `js/scorm/SCOBot_API_1484_11.js` mock that's no longer shipped — that directory holds only a README now — so don't expect them to run as-is.) If you're extending test coverage, write a Vitest file per the pattern above; don't add to the legacy HTML harnesses.

## Related pages

- [[SCORM-SCOBot-Documentation]] — the full Content API reference every test above is exercising
- [[Status-Scoring-and-Progress]] — the totals/objectives/gradeIt pipeline behind the threshold-related "failures" above
- [[Quick-Start]] — installing and running the package outside the test suite
