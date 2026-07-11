As of the 5.x Content API, `setvalue()` does not gate writes by mode at all — check the source (`SCOBotBase.js`'s `setvalue()`) and there is no `mode` guard anywhere in the write path. Every `setvalue()` call is forwarded straight to `LMSSetValue`/`SetValue` as long as the connection is active, regardless of whether you're in 'normal', 'browse' or 'review' mode. Whether that write actually sticks is entirely up to the LMS Runtime API — some platforms silently ignore it, some let it through (see below).

This is a change from older library behavior, which used to hold 'normal' mode as a requirement before it would even attempt a call, and blocked "setvalue" on your behalf if you weren't in it. That control made sense at the time — you shouldn't be adjusting information after a student's attempt has been submitted for a grade — but it meant SCOBot itself was deciding what to block, at the library level, regardless of your use-case. Today that decision belongs to the consumer: if you don't want a student changing their answers in review mode, guard the write calls yourself before you make them, rather than relying on the library to stop you. The reference player does this with an `isReviewMode` check — every write path (`goToPage`, `markPageComplete`, `recordInteraction`, `finalizeScore`) tests `!course.isReviewMode` before touching the Content API at all, so nothing gets sent to `setvalue()` in the first place. See the [player's integration guide](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) for the pattern.

> Whether or not an LMS persists any of the data sent by the SCO, while in a mode of review or browse, is outside the scope of the SCORM.

![What gear are you in?](http://cybercussion.com/css/img/shift2.jpg)

## Cause & Effect

Say you don't want the student changing their answers any further in 'review' mode — but Moodle (SCORM 1.2) actually launches a graded, suspended attempt in 'review' mode. Now you've disabled input for review mode, and when the student relaunches their suspended attempt, they can no longer answer questions at all.

From a UX standpoint this is a mess to manage from the SCO side. Can I change my answers and have it update my attempt? Will it even save? Typing into a form only to have the answers vanish is an experience — just not a good one. You want to warn the student their data may not be recorded, but there's no reliable, universal way to know what's actually possible on a given platform.

This is the #1 complaint I get: "It's not recording my data" — and you can't just ask "well, what mode or credit were you in?" Reliability shouldn't be a four-letter word, and you shouldn't accept further changes to the student's attempt in review mode, especially ones that touch score or outcome.

You also want to status the attempt accurately so suspend/score/progress display correctly — but platform-specific rules may launch the SCO in a mode other than 'normal' regardless of what exit type ('suspend' or otherwise) was set. It's one thing for something to work as specified, another for how it actually behaves in the wild. Too many platforms don't properly manage the end of a student attempt: any exit type other than 'suspend' is attempt-ending. 'Suspend' means resume the same attempt later. The LMS is responsible for generating a new, clean attempt once the student either hasn't exceeded an attempt limit, or has the ability to review prior work.

## Interpretation (Browse & Review)

In SCORM 2004:
> **Browse** The SCO is presented **without the intent** of recording any information about the current learner session.

> **Review** The SCO has previously recorded information about the learner attempt and is presented **without the intent** of updating this information with data from the current learner session.

In SCORM 1.2:
> **Browse** The student wants to preview the materials, but not necessarily challenge the SCO for a grade.

> **Review** The student has already seen the material at least once and has been graded.

This leaves it to the LMS whether it lets the SCO record the attempt with this altered data. It also requires both browse and review modes to set `cmi.credit` to `no-credit` — so the likely intent is to withhold credit for changes made in these modes while still letting the student adjust their answers. Food for thought.

There's no clear line drawn around "what counts as graded." Does that mean you shouldn't set a score until the very end of the SCO? In Moodle's case, setting any score at all — even 1% — meant "graded," regardless of exit type. Suspend your attempt after that, and on relaunch you land in review mode. In Moodle's defense, you could read SCORM 1.2's review-mode definition ("already seen the material and been graded") to justify that. But the problem is the student didn't see the material — they suspended.

## Credit vs. No Credit .. huh?

Launch in 'review' or 'browse' mode, and SCORM requires the LMS to set `cmi.credit` to `no-credit`, tied to `cmi.mode` in SCORM 2004. In practice: whatever the student does in a no-credit session **will not change or enhance their score** — but nothing stops the SCO from giving the illusion that it will, unless you build in a signal that the data isn't being recorded. And later the spec adds that "the LMS is free to do what it wants with the data." Head spinning yet?

SCORM 1.2 places no restriction on whether the LMS sets credit or no-credit. But in no-credit, `cmi.core.lesson_status` cannot be altered; in browse mode it can only be set to `'browsed'`.

For a pre-test or practice section, no-credit mode makes total sense — the student's interactions won't affect their score.

### How this plays out in SCORM 2004
Worth repeating plainly:
* **Browse** — presented without the intent of being recorded. Credit set to **no-credit**.
* **Review** — previously recorded, presented without the intent of being recorded further. Credit set to **no-credit**.
* **Normal** — presented with the intent of being recorded. Credit can be **credit** or **no-credit**. **This is the default mode when no other mode applies.**

#### No-credit data...
>Without the intent of being recorded

>Any information communicated by the SCO is informative

>The LMS is free to do what it wants with the data

In other words, the SCO can still submit data against the API, but the LMS may or may not act on it — not exactly the reliable UX you're after.

### Locked in an endless attempt?
SCORM 1.2 says nothing about generating a clean attempt after a `''`, logout, or timeout exit. So the end of an attempt may just leave your entry mode set to `''` instead of `resume`, and your mode set to `review`. This is the murkiest part of determining when something is truly done, submitted, or turned in — and if the student makes changes afterward, would the teacher even know or care? Think of these more like sessions where data was added or removed; if the student was already graded, the extra effort may have no effect.

SCORM 2004 made this much clearer: the LMS is responsible for generating a new, clean attempt.

> A subsequent learner attempt on the SCO will involve a new set of run-time data.

## Partially Implemented Standards

Some platforms partially implement SCORM 2004 on top of SCORM 1.2 logic — a skeleton implementation that supports 2004 calls in a fairly lazy way. It tends to produce more implementation and behavioral issues, and the resulting finger-pointing tends to reach stakeholders.

## Take away

Your content may be Shareable, but know your platform's capabilities, or your deployment may hit friction. How much of this can you rely on? Do you have a way to get answers from your platform team? Can you demo a system before you buy it?

If you're on SCORM 2004, consider alerting the student when `cmi.credit` is `no-credit` that their actions won't affect their score or status.

`cmi.core.credit` (SCORM 1.2) and `cmi.credit` (SCORM 2004) are more reliable signals than checking whether you're in `'normal'` mode if you're managing user expectations around any of this.

Over time, some of this got fleshed out across platforms — but you may still find yourself in the wild, wild west.

![Get your boots dusty?](http://cybercussion.com/css/img/wild_west_bot.jpg)
