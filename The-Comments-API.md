# The Comments API

## Why this page exists

SCORM gives you two comment channels, and they're not symmetric: `cmi.comments_from_learner` is the SCO's own scratch space, and `cmi.comments_from_lms` is a read-only channel *the LMS* writes into — commonly used to deliver instructor feedback on a graded attempt back into the content. This is the same mechanism LMSs like Moodle use to surface manually-graded feedback to the learner; if you see `comments_from_lms` populated on a resumed session and didn't write it yourself, that's almost certainly an instructor comment from the gradebook side, not something your own SCO produced. SCOBot wraps both channels plus the write side of the learner channel.

All three methods below are verified against `src/core/SCOBot.js`.

---

## `getCommentsFromLMS()`

```javascript
scobot.getCommentsFromLMS();
// -> [{comment, location, timestamp}, ...]  or  'false' if not connected / count unreadable
```

Reads `cmi.comments_from_lms._count`, then loops and reads `.comment`/`.location`/`.timestamp` for each index. Returns `'false'` (not an empty array) if the connection isn't active or the count can't be parsed as a number — that distinction matters if you're branching on the return value: check `!== 'false'` before treating it as an array.

You don't usually need to call this yourself — `start()` already calls it automatically and fires the `comments_lms` event with `{ data }` if it returns anything other than `'false'`. See [[Lifecycle-and-Sessions]] for where that happens in the boot sequence.

```javascript
SCOBotUtil.addEvent(scobot, 'comments_lms', (e) => {
    renderInstructorFeedback(e.detail.data);   // array of {comment, location, timestamp}
});
```

## `getCommentsFromLearner()`

```javascript
scobot.getCommentsFromLearner();
// -> [{comment, location, timestamp}, ...]  (empty array if none)  or  'false' if not connected
```

Same shape and loop as `getCommentsFromLMS()`, but with one deliberate difference in source: **an empty result and "not connected" are distinguishable here.** A zero count returns `[]`; only a dead connection returns `'false'`. That's the opposite convention from most other Content API getters (`getObjective`, `getInteraction`, `getBookmark` all collapse "not found" and "not connected" to `'false'`) — code against it accordingly if you're checking truthiness generically across getters.

## `addLearnerComment(comment, location = '')`

```javascript
scobot.addLearnerComment('This section was confusing.', 'page_5');   // location optional
scobot.addLearnerComment('Enjoyed the course!');                      // no location
// -> 'true' | 'false'
```

Appends to `cmi.comments_from_learner` at the next open index, and **stamps the timestamp automatically** via `new Date().toISOString()` — you don't pass one.

> **Signature change from 4.x.** The prior method was `setCommentFromLearner(msg, loc, dateObj)` — a positional `Date` was a required third argument. 5.x renamed it to `addLearnerComment(comment, location = '')` and removed the timestamp parameter entirely; the timestamp is generated internally on every call. If you're migrating 4.x content, drop the third argument along with the rename — passing one now is simply ignored (it's not part of the function's parameter list at all).

---

## Worked example

```javascript
import { SCOBot } from '@cybercussion/scobot';

const scorm = new SCOBot({ use_standalone: true });

SCOBotUtil.addEvent(scorm, 'comments_lms', (e) => {
    // Instructor left feedback on a prior graded attempt — show it on resume
    showFeedbackPanel(e.detail.data);
});

scorm.initSCO();

// Learner leaves a comment before exiting:
document.querySelector('#feedback-submit').addEventListener('click', () => {
    const text = document.querySelector('#feedback-text').value;
    if (text) {
        scorm.addLearnerComment(text, scorm.getBookmark());   // tag with current page
        scorm.commit();
    }
});
```

---

## Gotchas

- **`comments_from_lms` is a dead end on SCORM 1.2.** The connector's `getSCORM12Map()` explicitly ignores any key containing `comments_from_lms` — `getvalue()` returns `'false'` for it outright rather than attempting a translation, because 1.2 has no equivalent data model element. `getCommentsFromLMS()` will therefore reliably return `'false'` against a 1.2 LMS; don't build UI that assumes it might succeed there.
- **`comments_from_learner` is *not* on that ignore list**, which is a real, source-verified asymmetry worth flagging: on a SCORM 1.2 LMS, `addLearnerComment()`/`getCommentsFromLearner()` still attempt literal writes/reads against dotted names like `cmi.comments_from_learner.0.comment` — which isn't a real SCORM 1.2 CMI element (1.2's actual comment field is the single un-indexed `cmi.comments`). A spec-conformant 1.2 LMS will typically reject these calls with an error code rather than silently no-op the way `comments_from_lms` does; `setvalue`/`getvalue` will just return `'false'` for the individual field(s), not throw. If you need learner comments on a course that might run under a 1.2 LMS, don't assume this API round-trips there — test against your target LMS.
- **`getCommentsFromLearner()` and `getCommentsFromLMS()` disagree on what "nothing here" looks like** (`[]` vs `'false'`) — see above. Don't reuse one truthiness check for both.
- **The auto-timestamp is `toISOString()` always**, regardless of `time_type`/SCORM version — unlike interaction timestamps, comment timestamps aren't format-branched per API version in source.

## Related pages

- [[SCORM-SCOBot-Documentation]] — the full Content API reference
- [[Lifecycle-and-Sessions]] — where `start()` auto-pulls LMS comments and fires `comments_lms`
- [Axiom SCOBot Player 2 Integration Guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) — worked example
