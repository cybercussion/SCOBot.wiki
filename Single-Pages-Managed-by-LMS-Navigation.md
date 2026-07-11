You may need to build a single-page SCO that takes advantage of the LMS's next/previous buttons. SCORM 2004 introduced `adl.nav.request`, which lets you request `'continue'` or go back via `'previous'` — you can even check whether the call is supported before making it. It also lets the SCO call `'choice'` to jump around directly.

Building a SCO with multiple pages means using AJAX, an IFRAME, or a Flash movie to get there, which means building out all the player logic for moving forward/backward, saving (suspending), and submitting (exiting). Building single pages that behave this way instead can save you time to market.

SCORM 2004's `controlMode` element lets you specify whether the student (and the SCO) can "choose" where to go. `choice="false"` means neither the student nor the SCO can jump from SCO to SCO — they're limited to next/previous. `forwardOnly="true"` means the student can't go backwards. `choiceExit="false"` (defaults to true) stops a student or SCO from jumping past a point, restricting them to requesting `'continue'`.

### Sample to be placed within your `<organization>` within the imsmanifest.xml:
```xml
<imsss:sequencing>
    <!-- 
        Tips: 
        choice false removes the student selection 
        choiceExit false removes the ability for the student to jump past it 
        flow true tells the LMS to activate their next/previous buttons
        forwardOnly true would stop the student from going 'previous'.
    -->  
    <imsss:controlMode choice="true" choiceExit="true" flow="true" forwardOnly="false" />
</imsss:sequencing>
```
Where you place this in your imsmanifest.xml and organization structure matters — you may need it at more than one level depending on your structure. There's no tool I'm aware of for viewing the flow of a manifest file directly, so you're stuck editing the XML, repackaging, and uploading to an LMS to test.

## Caveats
To jump around with `'choice'`, the SCO needs to make requests that go beyond `'continue'` and `'previous'`, which means the page has to know about the other identifiers in the CAM package. You can sidestep hardcoding that by pushing these values in via launch data, so reordering pages in the XML doesn't require a code change — but that means the pages need to support reading launch data and/or launch parameters to pull out that behavior.

```javascript
var canContinue = scobot.getvalue('adl.nav.request_valid.choice.{target=PAGE-D}');
if (canContinue === 'true') {
    scobot.setvalue('adl.nav.request', '{target=PAGE-D}choice'); // On Terminate LMS will auto advance
} else {
    // Failover
    canContinue = scobot.getvalue('adl.nav.request_valid.continue');
    if(canContinue === 'true') {
        scobot.setvalue('adl.nav.request', 'continue');
    } else {
        // choice must be 'false' or someone missed control mode on a tier in the XML
    }
}
```
When the SCO terminates the LMS will take this request and auto launch the next SCO in line. This can be handy even on multi-page SCO's when you want to naturally progress the student thru a lesson or unit/chapter without leaving them to push the next button.

## 5.2.1 note: `sequencing.nav.request` does this for you on exit
Verified against source (`src/core/SCOBot.js`, `finish()`): the `scoBotDefaults` block carries a `sequencing: { nav: { request: '_none_' } }` option, and `finish()` checks it — if `settings.sequencing.nav.request !== '_none_'`, it calls `setvalue('adl.nav.request', ...)` for you as part of the normal exit sequence, before it sets `cmi.exit` and terminates. So instead of (or in addition to) calling `setvalue('adl.nav.request', ...)` directly like the snippet above, you can set the pending request once you know it (e.g. after the choice/continue check) and let the library fire it on exit:
```javascript
scobot.settings.sequencing.nav.request = '{target=PAGE-D}choice';
// ... later, on unload/finish, SCOBot writes adl.nav.request for you.
```
Either approach is valid — `setvalue('adl.nav.request', ...)` still works exactly like any other CMI element write. This just saves you from having to remember to set it yourself in every exit path. See [[SCORM-SCOBot-Documentation]] for the full config reference.

Sample Package: [One Page Progression.zip](http://bit.ly/2Bu9iLs)