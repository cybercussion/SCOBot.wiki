Building a production SCORM course means more than writing code. You integrate SCOBot into your content, preview it against real SCORM Runtime APIs, verify live learner tracking, and study a working production example. Four complementary tools cover each phase of that workflow.

## SCOBot Packager

[The Packager](https://cybercussion.com/scobot/packager) is a Rust-based tool available for macOS, Linux, and Windows. It bundles your course content and previews it against real SCORM Runtime APIs, locally—no LMS account or upload cycle required to see your [[Quick-Start|SCOBot integration]] running.

## The LMS

[scobot.cybercussion.com](https://scobot.cybercussion.com) is where you verify real-runtime tracking. Upload your packaged course zip and confirm bookmark/resume, interactions, objectives, and score/completion behave correctly against a live LMS—not a local preview.

## Reference Player

The [axiom scobot-player2 branch](https://github.com/cybercussion/axiom/tree/scobot-player2) is a complete example of how to wire SCOBot into a real learning environment end-to-end:

- **Schema-validated content.** Run `npm run scorm` in the player repo to build course packages. The packager validates the course content (`data/scobot.json`) against the project's JSON Schemas with Ajv and refuses to zip the package if validation fails. The generated `imsmanifest.xml` references the ADL/IMS schemas, but the manifest itself is not XSD-validated by the toolchain.
- **Conversational authoring.** [AUTHORING.md](https://github.com/cybercussion/axiom/blob/scobot-player2/AUTHORING.md) is the player's page-authoring contract: describe a page to any coding agent, get schema-validated JSON with a human-confirmed answer key. The SCORM integration itself is walked through in [SCOBot_README.md](https://github.com/cybercussion/axiom/blob/scobot-player2/SCOBot_README.md) (the [[SCORM-SCOBot-Documentation|Content API]] in a real consumer).
- **Real patterns for [[Lifecycle-and-Sessions|lifecycle management]] and [[Status-Scoring-and-Progress|scoring logic]].** The player demonstrates course launch, learner resume, question interactions, per-question objective tracking, and completion gating.

Use this as your reference implementation when building your own SCOBot integration.

## npm Package

[`@cybercussion/scobot` on npm](https://www.npmjs.com/package/@cybercussion/scobot) is the JavaScript runtime library that powers your SCORM course. Install it in your content project:

```bash
npm install @cybercussion/scobot
```

Then initialize and connect to the LMS:

```javascript
import { SCOBot } from '@cybercussion/scobot';
const scobot = new SCOBot({ debug: true });
scobot.initSCO();
```

The package ships with both ESM and UMD builds, so you can use it in any JavaScript environment—module bundlers, native browser modules, or traditional `<script>` tags. The [[Quick-Start]] page walks through the five-step essentials to get tracking working. For comprehensive coverage of every method and option, see [[SCORM-SCOBot-Documentation]].

## The integration loop

These four tools work together in a natural sequence:

1. **Start locally** with the npm package + Packager. Develop your course content, wire up your SCOBot calls, and preview locally against the real SCORM Runtime APIs. This is fast iteration.
2. **Verify live tracking** by uploading to the LMS. The Packager preview and the LMS are complementary steps—local preview first, real-LMS verification second—not competing paths.
3. **Reference the player** when you're stuck. Look at how axiom handles the same patterns you're working on. Copy techniques, not entire files.
4. **Deploy to production** using the same package-and-verify loop on your target LMS.

The npm package is always involved. The player is a reference, not a dependency.

---

**Ready?** Pick up the [[Quick-Start]] to code your first SCOBot integration.
