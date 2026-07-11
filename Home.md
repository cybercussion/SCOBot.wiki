![Documentation](https://cybercussion.com/css/img/SCOBot.png)

***
So you just built some content, and then your client asks...
> Hey, does this use SCORM??

You don't have to use SCORM — but if portability across LMSs is the goal, it's the standard your client is asking about, and the spec runs thousands of pages. This wiki is the fast path through it. SCOBot is the Content API you drop into your Shareable Content Object (SCO) so you're not hand-rolling SCORM's read/write rules, time formatting, interaction encoding, or suspend-data shape yourself.

## Install

```bash
npm install @cybercussion/scobot
```

```javascript
import { SCOBot } from '@cybercussion/scobot';
```

## What the Content API actually buys you

SCOBot sits on top of the raw SCORM 1.2/2004 Runtime API and trades `cmi.*` string plumbing for a purpose-built surface: `setBookmark`/`setSuspendDataByPageID` for resume state, `setInteraction`/`setObjective` for question-level tracking, and `setTotals`/`gradeIt` to derive score and completion — while still bridging SCORM 1.2 and 2004 underneath so your content code doesn't fork by version. Two things worth knowing before you write a line of code: every value the Runtime API accepts is a **string** (`scobot.setvalue('cmi.score.raw', String(90))`, not `90` — and that rule reaches into every Content API call above too), and you don't need an LMS on hand to develop against it — `use_standalone: true` fails over to a built-in mock LMS backed by `localStorage`, so `initSCO()`, bookmarking, interactions, and grading all work from a bare browser tab. Start with [[Quick-Start]] for the five-step walkthrough, or [[SCORM-SCOBot-Documentation|the full reference]] for everything else.

> Looking for the LMS side of the equation — an actual Runtime API to test against? Head to [scobot.cybercussion.com](https://scobot.cybercussion.com).

***

## Documentation

### Getting Started
* [[Quick-Start]] — npm install to a working SCO in five steps
* [[Using-SCOBot-with-AngularJS-and-Angular-2|Using SCOBot with Frameworks & Modules]] — ESM, import maps, and framework wrapping
* [[Editing-the-QUnit-tests|Testing SCOBot (vitest)]] — how the test suite runs, and the mock APIs it runs against
* [[What's-SCOBot-doing-exactly?|What's SCOBot doing, exactly?]] — the 5.x feature pillars, high level

### API Reference
* [[SCORM-SCOBot-Documentation|Core API Reference]] — the full Content API: install, options, lifecycle, data access, scoring
* [[Lifecycle-and-Sessions]] — initSCO, start, exitSCO, resume, and `cmi.exit` routing
* [[The-Comments-API]] — learner comments and LMS instructor feedback
* [[Status-Scoring-and-Progress]] — setTotals, setObjective, gradeIt, updateStatus, happyEnding
* [[Suspend-Data-and-Compression]] — the `{pages:[]}` model, lz-string compression, size limits
* [[Utility-Methods]] — the SCOBotBase connector surface underneath SCOBot itself

### SCORM Knowledge
* [[SCORM-2004-Content-Aggregation-Model|SCORM 2004 Content Aggregation Model]] — packaging, imsmanifest.xml, schemas
* [[SCORM-Modes,-Credit-&-Behaviors|SCORM Modes, Credit & Behaviors]] — normal/review/browse, credit/no-credit
* [[Developing-for-SCORM-2004,-but-rolling-back-to-SCORM-1.2|Developing for SCORM 2004, but rolling back to SCORM 1.2]]
* [[Single-Pages-Managed-by-LMS-Navigation]] — `adl.nav.request`, controlMode, letting the LMS drive
* [[Is-SCORM-Secure?]] — the honest answer, and what mitigates it

### Troubleshooting
* [[How-to-Debug]] — the `debug` option, log prefixes, and the exit sequence
* [[General-Problems]] — hard-won LMS-specific quirks and workarounds
* [[SCORM-Debugging-Tips]] — isolating data persistence and integrity issues

### Tooling
* [[Tooling]] — SCOBot Packager, the LMS, the reference player, and the npm package, together

### Background
* [[The-Anti-Library]] — do you even need a library for this content?
* [[Instructional-Design-Planning]] — scoring approach and planning, for non-developers
* [[Elearning-Titles-and-Responsibilities]] — where the roles blur on an e-learning project
* [[SCOBot-removal-of-jQuery-dependency-(Audit)-for-Version-4.0.0|jQuery Dependency Removal Audit (4.0.0)]] — historical, 2014

***

## SCORM Support/Guidance links
* [SCOBot SCORM Standards Breakdown](http://bit.ly/2BunXpZ)
* [ADL SCORM 2004 3rd Edition](http://www.adlnet.gov/capabilities/scorm/scorm-2004-3rd#tab-resources)
* [Claude Oystn](http://www.scribd.com/doc/59315414/SCORM-Interactions)
* [Visual Guide SCORM 1.2 & 2004](http://bit.ly/zKxBFr)
* [SCORM Poster](http://scorm.com/wp-content/assets/scorm_ref_poster/RusticiSCORMPoster.pdf)  Please note: at the time I linked this there are some discrepancies in this document.
* [Brandon Bradley's XMind Diagram](http://www.xmind.net/share/brandonbradley/xmind-421310/)
* [Gist example: CMI Object Post session](https://gist.github.com/4675334)
* [LMS Runtime](http://scorm.com/scorm-explained/technical-scorm/run-time/)
* [Test Wrapper](http://www.ostyn.com/standards/scorm/samples/scorm2004testwrapwrap.htm)
