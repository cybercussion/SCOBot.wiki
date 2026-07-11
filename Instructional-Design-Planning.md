I've worked across a variety of phases in developing and managing e-learning content, and roles are rarely cut and dry — there's constant overlap in who knows what and how to get results. As an Instructional Designer, you shouldn't need to concern yourself with the SCORM standard (or any e-learning standard) — that's for the tech people. Your focus is design: itemizing what makes your content tick. Developers translate that into communication with a Learning Management Server using their own tools. This page blends in the base understanding you need, and goes a little beyond it so you can connect the dots.

## Scoring
This is the planning part. Think through the types of presentations you're building so you can define a scoring approach: does everything get points, percents, or fractions of points? With 10 equally weighted questions, the math is simple — 7 correct out of 10 is 70%. Weight certain questions higher because they're more important or harder, and you can even give partial credit (say, 0 to 5 points on a question, with partial credit landing somewhere in between). All of it rolls up and gets evaluated against your scaled passing score (more on that below) — so the real question is: what do you consider a passing score?

You can also just say "they looked at it" and call that 100% by default. It's ultimately up to you. Just don't be afraid of a little math.

Example approaches:
* **Objectives** – Define objectives per interaction, and SCOBot rolls up and calculates the scoring.
* **DIY** – One question per page. Increment a "correct" counter by 1 each time; correct/total gives you the scaled score, and the correct total is your raw score. Max equals total questions, min equals zero. Scaled score at or above the scaled passing score means passed, otherwise failed.
* **Auto-Score** – Skip the math entirely: set scaled score to 1 and success status to passed. I call this a happy ending.

### Dependencies
This depends heavily on your implementation. If content is hand-built, templated, or produced through a CMS/authoring tool, you'll need to know its scoring capabilities. Developers need this information up front, since it affects other systems that depend on real-time scoring.

## Pass or Fail
Your content needs an approach to what passes or fails a student — this varies by presentation, from simply forcing a pass to fully calculating and totaling performance. Nail this down in the design phase so developers can use SCORM to implement it correctly.

### Dependencies
`imsmanifest.xml` — when building the Content Aggregation Package (CAM), you can specify a `minNormalizedMeasure`, SCORM's scaled passing score. Once the scaled score exceeds it, the student is set to "passed."
_Excerpt from an imsmanifest.xml_:
```xml
<imsss:sequencing>
    <imsss:objectives>
        <imsss:primaryObjective satisfiedByMeasure="true">
            <!-- equates to cmi.scaled_passing_score at 60% -->
            <imsss:minNormalizedMeasure>0.6</imsss:minNormalizedMeasure>
        </imsss:primaryObjective>
    </imsss:objectives>
</imsss:sequencing>
```
This next part depends heavily on the implementation and how the developer uses SCORM: when you force a pass, you'd typically also want the scaled score set to 100%. Sometimes that doesn't happen, and you end up with "passed" and a 0% score. If you see that, just have the developer set the scaled score to 1 (100%).

If you have several test questions or interactions, they all pool together — important to know when testers go through the content and answer questions. If the scores don't add up, something's gone wrong and developers need to fix it.

### Conclusion
The SCO may default if no scaled passing score is provided — convey this requirement to the development team. Objectives defined within interactions may also carry their own scaled passing score; SCORM doesn't provide a facet for defining this, so it has to be handled at author time if you need it.

You decide what success means. The content can judge right from wrong, but the full rollup of that performance is typically calculated by the content itself — which is why nailing these requirements down for your development team matters.

## Complete or Incomplete (or unknown)
What counts as progress? Flipping through pages? Watching a certain amount of video? Answering at least 8 of 10 questions? You define progress within the content. Developers implement it, but skipping this definition up front tends to cause rework later.

Some approaches:
* **Page Turns** – Increment progress as the student turns through the pages.
* **Last Page** – Set progress to 100% only on the final page (no tracked progress along the way).
* **% of Video** – A single-page SCO with a video: base progress on how much they watched.
* **Objectives** – Base it on how many objectives they completed.

### Dependencies
Within the CAM (the transport package to an LMS), you can pass a completion threshold. _Excerpt from the XML_:
``` xml
<adlcp:completionThreshold>0.75</adlcp:completionThreshold>
```
This lets the content compare its progress to the threshold to decide completed vs. incomplete.
**Be aware: if you set a completion threshold, the LMS maintains the completion status if the SCO doesn't set one itself.**

### Conclusion
Developers can default this internally if it's not provided elsewhere, but you need to work out whether it's a global value or set per SCO, and have the developers implement accordingly.

## Exit Types
This matters more than I used to give it credit for. You have a few exit strategies to choose from, and they have real consequences for how the LMS handles learner attempts and resuming. SCORM doesn't dictate how an LMS manages attempts, but it is clear about the behavior tied to each exit type:
* `""` – Undetermined. The SCO is unable to decide the exit type.
* `"normal"` – A finish/submit-style exit.
* `"suspend"` – Lets the student come back and resume the attempt.
* `"time-out"` – A timed task ran out of time.
* `"logout"` – Deprecated going forward, so I generally ignore it as an option; it behaves like normal.

Under the spec, `""` (undetermined), `"normal"`, `"time-out"`, and `"logout"` all create a new attempt when the student relaunches the SCO — a clean slate. SCORM makes no rules about how (or whether) an LMS stores prior attempts. Food for thought.

### What does this mean?
When a student launches a SCO, they start with a clean slate — "ab-initio" (the beginning) of their session. If they exit in anything other than `'suspend'`, returning resets the attempt and starts a new one: prior data and answers are gone from that attempt (though possibly retained in a prior session on the LMS).
