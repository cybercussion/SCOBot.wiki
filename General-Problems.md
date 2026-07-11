### SCOBot Integration with other Technologies
If you're using the full SCOBot package, it has to locate the LMS Runtime first. The rest of your page is often still loading in parallel, and if you don't wait for SCOBot's `load` event, you can end up communicating out of order. Don't start your content presentation — including plugins or other presentation tech like WebGL or Canvas — until `load` fires, or build some management to guarantee it.

Asynchronous loading of other assets (JSON, XML, CSV, etc.) is fine on its own, but your presentation is also relying on a prepared connection to the LMS Runtime, and that has to be respected the same way.

### Learning Curve
Not all of SCORM's features are apparent, which often leads to proprietary decisions that make your content less portable. Research what needs to be built and whether SCORM fits the use case. SCORM is an entirely string-based communication model over JavaScript, with read/write and character limits baked into the spec — treat it like any other technology you'd evaluate before committing to.

### LMS Player vs SCO Player
When building several presentations, you can chain them into a single SCO with many "pages," or build single pages and let the LMS manage navigation between them. The distinction matters: presenting multiple pages within one SCO requires AJAX or an IFRAME/frameset. Since the Content API connects to the LMS Runtime, loading and unloading individual pages means repeatedly invoking and locating that runtime API, and you have to manage when to exit and terminate. Once the Runtime API is terminated, you cannot reconnect and resume making requests.

An LMS Player is typically a navigation hierarchy (tree, or tabs/sub-tabs), though it can be custom — accordion, dropdown, etc. LMSs commonly launch SCOs in IFRAMEs, new windows, tabs, or popups, since SCOs are interactive standalone web pages.

An SCO Player typically has next/previous controls like a video player. Theme, layout, and navigation are entirely custom, and mobile/screen-size support rests on both the SCO and the LMS hosting it. Portability matters a lot here — every file the SCO needs must be fully qualified or bundled in the package.

### HTTP, HTTPS, and Local
Protocol-relative paths let you ship a script or asset reference without hardcoding a protocol. If you package the QUnit tests pointing to `http://` and serve the SCO over HTTPS, any CDN or media-server request will fail. Switch the paths to `//` instead of `http://` and it works for both HTTP and HTTPS.

Locally, though, that same `//` path will fail, because it resolves against `file://` and there's nothing there. Worth keeping in mind.

### `<a href="#">`... triggers unload event
Any HTML link — commonly a Bootstrap button or similar — that leaves a bare `#` in the URL can cause a false positive on the unload event and terminate your SCO.

Workaround:
```javascript
e.preventDefault(); // in button click function/event
```
### Flash course in a SCO data not saving
Seen on an LMS running HTTPS/SSL, reported on IE8. There are documented issues with cache headers in this situation — the fix is to correct the server's headers. See [no-cache issue via HTTPS/SSL](http://helpx.adobe.com/flash-player/kb/flash-player-issues-secure-sockets.html#main_Data_Lloading_fails_when_using_a_no_cache_header_Pragma). (Early-2010s, IE8/Flash — Flash is EOL since Dec 2020 and IE retired in 2022; kept for the archaeology.)

### Flash movie misbehaving in IE 11
[ActiveX Filtering](http://ie.microsoft.com/testdrive/browser/activexfiltering/about.html) can prevent it from working. More [here](http://www.infoworld.com/article/2609519/microsoft-windows/ie11-leaves-flash-media-hanging-on-youtube--more-major-sites.html). (2016-era; Flash is EOL since Dec 2020 and IE11 retired in 2022 — archival.)

### `<body>` events reliability bug
Certain legacy Mozilla deployments had trouble firing the `unload` event reliably on the `body` tag. SCOBot shifts this to `window` instead (`document` for IE8 reliability), managed through SCOBotUtil.js and baked in if you use the full SCOBot package. This is a fairly common issue across other libraries too.

### Strict Mode in JavaScript blocks `arguments.callee.caller`
Some legacy LMS systems try to identify who's calling the SCORM API/API_1484_11 by referencing `arguments.callee.caller`. With SCOBot's compiled/minified code, strict mode blocks this and it fails. Workaround: use the source build and remove the `"use strict";` statement from the function objects. See [Strict Mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions_and_function_scope/Strict_mode).

### SCORM 1.2 deployment not marked 'completed' on LMS
SCORM 1.2 rolls everything into a single `lesson_status`: passed, failed, completed, or incomplete. Some LMS systems won't mark the SCO completed if the last status recorded was "passed."

### Mime-types stressing server or service API's support
Using JSON files can trip up legacy systems, so it's generally safer to serve `.js` over `.json` for portability. This can also bite you if you're calling a RESTful API that speaks JSON. These are server-side issues, so they're often harder to get fixed.

### LMS Exposes SCORM 1.2 and 2004 Simultaneously
This happens on a few platforms and makes your find-API algorithm's job harder. Normally a platform should expose only the API it intends to use, based on how the content was packaged, but shortcuts get made — you may need to force your SCO to look for a specific SCORM version.

Some platforms have also added SCORM 2004 support in name only: they exposed `API_1484_11`, but the implementation underneath is still SCORM 1.2. You may find you can't exit a SCO in "normal" mode/terminate — it just returns and reloads your old attempt — or hit other behaviors that diverge from spec.

### SCORM Latency
This shows up on platforms with a non-cached Student Attempt behind the Runtime API — commonly an hourglass or beachball with no obvious reason, since the student can still click buttons and scroll. This video covers it at a high level:

[![SCORM Latency Presentation](https://i.ytimg.com/vi/NPcOh348jLQ/2.jpg)](https://www.youtube.com/embed/NPcOh348jLQ)

Non-cached means every get/set makes a round trip to the server, which is latent and hurts the student's experience. If your platform team asks you to make fewer SCORM calls, that's usually a sign they're nearly self-inflicting a denial-of-service on their own server because of how they implemented the Runtime.

Beyond the SCO→LMS→server chain, every `commit` call is supposed to save the current student attempt on the LMS side — you usually won't see how the LMS does that, but SCOBot has latency detection: call `scorm.checkLatency()` to get the average latency between commits. The SCOverseer bookmarklet also surfaces latency.

### You can't get attempts (count) from the LMS or SCORM
There's no exposed method for finding out how many times content has been launched, which has led people to extraordinary measures to support this use case anyway — but what actually counts as an attempt?

An attempt runs from the SCO initializing in normal mode (as opposed to browse or review) until it terminates with exit type `""`, `"normal"`, `"logout"`, or `"timeout"`. Exiting with `"suspend"` is still the same attempt, resumed later.

For SCORM 2004, some have gone as far as building a global objective to track attempts — considered a dark art by most, since it means working into the Sequence & Navigation spec, which gets more painful with a larger table of contents. Shared State Persistence, where supported, is another possible place to track it, but it's a rare, optional add-on to SCORM.

Cookies and local storage are both single-machine approaches — no good if the student switches computers.

Some content instead uses a retry button and withholds `"normal"` exit type until the student hits a finish/done/certificate page. That lets you track attempts internally and adjust scoring based on retry count, at the cost of losing the LMS's own historical attempt tracking.

Which leads to the next issue.

### Attempt can't end (or finish)
Some platforms don't give the student a retry option — getting another attempt becomes an admin-level ask: email, phone, or begging the teacher. Content can be part of the problem here too. It's common to see content exit in "suspend" mode with no way to retake the activity, quiz, or exam. There are legitimate reasons to restrict retakes, and occasional reasons to allow them — that's a conversation with the teacher.

If the content's default exit type is "suspend" and the student fails the attempt, they can get stuck on the score-review page with no way to change the outcome — the LMS treats it as "in progress" with, say, a 33% failing grade. Some platforms added a "done" button on the table of contents so students could explicitly signal completion. Ultimately, you may need to evaluate the content to set the exit type to "normal" or `""` on the final page, or let the student retake the activity.

### Rogue Objective
A single empty objective sometimes shows up when a SCO first starts, on certain platforms, for reasons that remain unclear. It throws off objective counts and SCOBot's auto-score feature. Currently the only fix is reviewing it with the platform, or building in detection to ignore the rogue objective.

### Duplication of Assets
SCORM's portability goal doesn't mean every SCO needs its own copy of every shared file. Packaging content means finding publishing models that take advantage of CDNs or static content servers. When SCOs share a JavaScript framework or library, it's common for each one to bundle its own copy, forcing students to re-download the same files repeatedly. The alternative: register "common files" in imsmanifest.xml so all SCOs can access them. You can't always rely on CDN access due to network constraints, but it's worth considering when designing your publishing options.

### Third Party Content and Implementation
Content built on other SCORM libraries or frameworks is often unique in how and when it communicates, which complicates troubleshooting. Some implementations check for specific SCORM error codes and break if they don't get the exact one expected — that typically means digging into the content's JavaScript, and you may need help if you're unfamiliar with it.

SCOBot has been used alongside weak or limited SCORM implementations to mimic their original functionality while adding SCORM 1.2 and/or 2004 support, without recoding the content. This helps with converting SCORM 2004 down to 1.2. Converting 1.2 up to 2004 typically still needs a converter, since SCOBot speaks 2004 natively with rollback support to 1.2. Combined with the SCOBot Packager, this lets you quickly make edits or file replacements and bundle content for whichever delivery version you need.
