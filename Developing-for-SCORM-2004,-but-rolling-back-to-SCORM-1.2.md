## Disclaimer
Consider this requirement before you build the content, not after. If your customer wants this flexibility, it needs to factor into how feature-rich the content is. Also be aware some platforms expose both Runtime APIs and either translate one standard to the other, or — more unfortunately — leave one API with no data to respond with. Be careful about your deployments, or you may run into subtle, solvable, but surprising issues.

## Considerations
There are a number of differences between the SCORM 1.2 and 2004 specs. The big one to plan around: what you effectively lose, and what you potentially lose.

Most of the SCORM 1.2 spec is optional. If you're only recording session time, total time, light scoring, and a status of pass/fail/complete/incomplete, you should be safe. But if you're using Objectives, Interactions, or student data/preferences, the LMS may not support them.

There are also character limits to consider. Suspend data drops from 64K characters to 4096. Bookmarking goes from 1000 to 255. You lose the ability to *read* interactions back — you're essentially just posting them with no way to retrieve stored data. One glaring gap: SCORM 1.2 has no `description` field for objectives or interactions, so the context behind them is lost. You'll know the student interacted with something, and have latency and a result, but the actual answer means nothing on its own — "a" is just "a," "t" for true, but true about what? SCORM 2004 fixed this.

Success Status and Completion Status roll up into a single Lesson Status in 1.2 — passed, failed, complete, or incomplete — which leaves some LMSs unable to mark the SCO "completed." Mileage varies here, and it's a well-known, widely reported issue.

If you're building a genuinely SCORM-version-agnostic course, look closely not just at what kinds of data you're recording, but how much of it — many pages can stress your suspend-data budget fast. It's common to save answers, arrays, and other delimited formats via Suspend Data; it remains an effective way to recall student entries or restore state on return. Plan for this up front, or you may end up repackaging content later.

Comments are easy to overlook, but there's no appending support — it's a bulk 4096-character string with no way to append, so you'd need to build your own manager to maintain it (the LMS is only expected to read from it). Alternatively, manage comments in the SCO itself and display them as an option in review mode.

## Advanced Technical Detail
### Attempts
SCORM 1.2 doesn't have a real concept of multiple attempts. The spec is vague on `cmi.core.exit` values other than `'suspend'` (`""`, logout, timeout, normal): LMS behavior seems to set `cmi.core.entry` to blank, signifying neither the start nor a continuation of the attempt, without explicitly calling out that mode should become `'review'`. SCORM 2004 cleaned this up — an end-of-attempt is explicit, and a new, clean attempt is served on the next launch.

#### Expansion on differing points of view
Digging into the SCORM 1.2 Runtime spec, the LMS appears free to decide how it sets `cmi.core.lesson_mode` based on `cmi.core.lesson_status` — SCORM doesn't specify a defined behavior here, leaving it LMS-specific.

That's why some platforms seem to ignore `cmi.core.exit` types. If you set `'suspend'` intending the student to continue, you'd expect to stay in `'normal'` mode — yet some platforms still launch you in `'review'` mode. SCORM 2004 disallows any `'set'` value calls in both `'browse'` and `'review'` modes; SCORM 1.2 platforms sometimes allow `LMSSetValue` calls in those other modes anyway. (If they blocked `'set'` calls outright, plenty of SCORM errors would trigger, and the student couldn't add further assessment data.) The spec itself half-contradicts this, stating elsewhere that `'review'` mode means the student has already been seen and graded — but if you're suspending, you haven't actually completed the attempt. This is the part of platform behavior that makes people pull their hair out.

### Comment Differences

* Comments From Learner: 4096-character string
* Comments From LMS: 4096-character string
* No append ability like in SCORM 2004, and no direct support for location or timestamp — those queries return `false`.

### Location (Bookmarking)

* SCORM 1.2 uses `cmi.core.lesson_location` (a `CMIString255`), reduced to 255 characters vs. 1000 in SCORM 2004.

### Max Time Allowed (part of student data)

* Optionally supported.
* SCORM 1.2 responds with `'0000:00:00'`. SCOBot normalizes this to look like a SCORM 2004 response.

### Objectives

* Optionally implemented feature in SCORM 1.2.
* `cmi.objectives.n.score.scaled` is unsupported — returns `false`.
* `cmi.objectives.n.progress_measure` is unsupported — returns `false`.
* `cmi.objectives.n.description` is unsupported — returns `false`.
* `cmi.objectives.n.completion_status` and `success_status` merge into a single `status`. Choose which status type to record by setting the SCOBot default `scorm_status_persist` to `"success_status"` or `"completion_status"`.

### Interactions

* Optionally implemented feature in SCORM 1.2.
* All interactions are write-only. If you were planning on reading data back like SCORM 2004, factor that into your rollback plan — Suspend Data is a viable alternative.
* `cmi.interactions._count` and `_children` are readable, as is `cmi.interactions.n.objectives._count`.
* `cmi.interactions.n.type` doesn't support `'long-fill-in'` or `'other'`.
* `cmi.interactions.n.correct_responses.n.pattern` uses a simpler, different delimiter format than SCORM 2004.
* `cmi.interactions.n.student_response` vs. `learner_response` — a namespace change in SCORM 2004.
* `cmi.interactions.n.latency` and time use the simpler `[HH]HH:MM:SS.SS` format.
* `cmi.interactions.n.result` uses `"wrong"` instead of SCORM 2004's `"incorrect"`, and has no support for `'unknown'`.

### Suspend Data

* Reduced to 4096 characters in SCORM 1.2.

### Student Preferences and Data

* Optionally implemented in SCORM 1.2.

There are more subtle namespace differences, but the above covers the major ones.

More info in a PDF: [Namespace Breakdown](http://bit.ly/2BunXpZ)
