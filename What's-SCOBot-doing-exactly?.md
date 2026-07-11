## Highlevel — the 5.x pillars

SCOBot 5.2.1 is an ES6 class-based Content API (`import { SCOBot } from '@cybercussion/scobot'`) built around four pillars:

* **The 1.2/2004 bridge & polyfill.** One `setvalue`/`getvalue` surface talks to either SCORM Runtime — `findAPI` walks up through parent/opener windows to locate `API` (1.2) or `API_1484_11` (2004), and the connector layer maps Content-API-shaped calls (`cmi.mode`, `cmi.entry`, `cmi.exit`, objective `status`, etc.) down to whichever version's real element names, so your content code doesn't need version-specific branches.
* **The mock LMS.** With `use_standalone: true`, SCOBot skips the runtime search and spins up its own in-memory `SCOBot_API_1484_11` mock instead of failing — a real no-LMS dev loop (see [[Quick-Start]]) rather than a stub that just returns `false` for everything.
* **Suspend data compression.** Suspend data is a structured JSON object (`{ pages: [] }` by default) rather than a raw string you manage yourself, with an optional `compression: true` flag that runs it through `lz-string` before it hits the 4k/64k character ceiling (SCORM 1.2 / 2004 respectively). See [[Suspend-Data-and-Compression]].
* **The Content API itself.** Rollup helpers for interactions and objectives, `setTotals`/`gradeIt`/`updateStatus`/`happyEnding` for scoring and completion, `setBookmark`/`getBookmark`, restored classic methods (`getEntry`, `getInteraction`, `getSecondsFromStart`), and event triggers (`load`, `unload`, `resume`, `comments_lms`, `exception`, `nolms`) your code can listen to instead of polling. See [[SCORM-SCOBot-Documentation]] for the full reference.

Plus the load-bearing detail work underneath all four:

* Auto-initializes on `window` load and auto-exits on `beforeunload`/`unload` — you don't have to wire that up yourself, though you can call `initSCO()`/`exitSCO()` explicitly if you need finer control.
* Evaluates the very first time you enter the SCO, or subsequent times based on entry and suspend data.
* Warns (via `debug`) when you're pushing suspend data past the SCORM-version character limit, which the LMS itself may or may not enforce.
* `debug(msg, lvl)` is callable — both an internal logging channel and a public method you can use yourself. See [[How-to-Debug]].
* Auto-formats date objects to/from SCORM 2004 or 1.2 duration and timestamp strings, and auto-formats correct-response patterns for `setInteraction`.
* `setTotals` + `setObjective` + `gradeIt` give you an auto-scoring/progress mechanism keyed off objective performance, so your SCO player doesn't have to compute completion itself. See [[Status-Scoring-and-Progress]].
* `happyEnding()` is the friendly one-call shortcut for auto-scoring and completing the attempt when you don't need the fine-grained sequence.


## SCORM Runtime API vs Content API
Anyone new to SCORM should be aware that the Runtime API provided by the LMS will enforce the SCORM Specification.  This is completely separate from what the content uses to communicate with the Runtime API.
This project includes a very light weight local mimic of that runtime that IS NOT the actual Runtime API.  This creates a JSON Object which includes the CMI, and ADL namespaces.  Please keep in mind you cannot really use the ADL Sequence and Navigation feature locally in a single SCO.  This feature typically would require a Table of Contents or other hierarchical structure for a Course, Lesson, Unit, Topic, Chapter, Module etc ...
Developers have used this to store data, and write it to `localStorage` or route it to a endpoint.  There are many options here in a non-LMS scenario, but its important to note this project does not include any further libraries for those options.  It does however expose event triggers you can listen to, and handle on your own without having to edit SCOBot.

A full SCORM Runtime API for SCORM 1.2 and SCORM 2004 is provided at https://scobot.cybercussion.com.  This includes a sample Lesson Viewer, and other tips parsing imsmanifest files and integrating it into your portal.