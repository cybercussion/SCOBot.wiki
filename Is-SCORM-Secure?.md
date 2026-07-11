I get asked often whether the Runtime API is secure.

> The straight answer is no.

There are things the platform side can do to mitigate the common issues, though.

1. **Bookmarklets or cheatlets** — These let a student inject code that connects to the Runtime API and automatically reports a good score and status, giving the illusion the content was completed. If your content is more complex, you'll often see it in the data: reported objectives and interactions with a false or implausibly short session time. That's your forensic trail for confirming whether a student actually took the content. A portal can block domain access for scripts injected via cross-site scripting (XSS), though older browsers ignore these protections.
2. **Direct Console Interaction** — Modern browsers ship with developer inspectors. Unless you fully control student access to the LMS, this lets a student issue SCORM commands directly against the Runtime API. Code can also be added to detect and halt direct console communication.

There's more than one way to skin a cat here, too. Parents and administrators sometimes install key-loggers or other monitoring tools to spy on or restrict computer use — and that can flip around on a teacher just as easily. If a teacher's portal or spreadsheet passwords get exposed this way, a student now has the means to adjust their own grades.

## Controlled Access
For some customers, shipping a Shareable Content Object without any Digital Rights Management is a frightful idea. This IP is commonly sold bundled with a platform or deployed to third-party platforms, which means securing it takes other measures — access keys, cross-domain scripting, or hosting assets on a locked-down repository.

## Security through Obscurity
It's always worth avoiding correct answers in human-readable formats. I've seen code placed directly in HTML where the answer is inspectable — the same applies to XML, JS/JSON, and CSV files. Encoding/decoding takes extra steps and makes your data models harder to read in production, but it's usually time well spent.

### Do you show the correct answer in feedback?
A common trick: disconnect from the network, run through all the questions to see the feedback, write down the correct answers, then reconnect and take the test for real.

### Do you leave answers to questions exposed in HTML, or another format?
The console in any modern browser gives instant access to source code, network traffic, and every resource your content uses. This isn't a SCORM-specific problem — it's inherent to how the web's languages work. A popular pattern that reads like an open book:
```xml
<answers>
     <answer id="1" correct="false">Bob</answer>
     <answer id="2" correct="true">Frank</answer>
     <answer id="3" correct="false">Mike</answer>
     <answer id="4" correct="false">Seth</answer>
</answers>
```
