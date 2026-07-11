If you've integrated SCOBot and are running into data persistence or integrity issues, here's how to isolate the problem.

# Isolate the issue
Cut the noise — test just the specific feature that appears to be failing.

> Is the SCO terminating early?

Something is triggering that. A button click that relocates the URL will fire an unload event, which terminates the session.

> Is data not persisting?

The `cmi.exit` type can get switched to something other than `'suspend'` without you noticing. Step back through the logs to confirm it, then take that data to platform support.

> Is data being lost?

You can forget to commit the student's attempt, or a bad network connection can corrupt the post — this has happened repeatedly on hotel, airport, and other open hotspots. It takes deep tests and network logging to diagnose, and the cause can even be server-side (headers, security, cache settings).

# Approach the issue on several fronts
1. Write a QUnit test that automates the SCORM calls mimicking your use case.
2. Use the browser console to trigger SCORM calls or interact with the Runtime directly.
3. Log before/after state in your code.

SCOBot's `debug` boolean increases logging when needed — it can saturate the console fast, so use it deliberately.

For a repeatable harness away from the LMS, construct SCOBot with `use_standalone: true` to run your calls against the in-memory mock runtime instead of hunting for a real one — see [[Tooling]].

## Technical Support
Once you have definitive proof your content isn't the issue, take it to the LMS's technical staff. SCORM's been around since 2001 (AICC even earlier), and a large share of content only needs the "I was here" level of support — a status, maybe a score, and an exit. Richer interactivity and data tracking start stressing the LMS Runtime implementation, and results vary widely by platform, since each one competes on different features that aren't always the SCORM Runtime API. That's part of why SCORM gets used as a marketing checkbox by some and dismissed as a buzzword by others.

It doesn't take much to bust an LMS at its own game — run this project's QUnit tests to automate a student session and see how the LMS handles it.

## Tip
The SCOverseer bookmarklet is a fast way to see the student attempt values. It actively seeks out SCORM 1.2, SCORM 2004, or AICC and pulls the popular namespace values from the CMI object, rendering them in an HTML display — much easier than trolling through console logs or diagnostic reports. Free at https://cybercussion.com/bookmarklets/SCORM.
