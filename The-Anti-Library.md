I often get asked:
> Do I really need a library or framework for my content to communicate with SCORM?

It depends on what you're doing. I poke fun at "PowerPoint" SCOs — simple presentations that go the extra mile of giving the student credit just for visiting — but there's not much reason to lug around 30+ KB of infrastructure if you're only using 1% of it. That said, these presentations do have a valid place in learning. There's also history here: SCORM 1.2's spec is almost entirely optional, so the only base support you could rely on from 2001–2004 was a score, a lesson status, and a time value. That had a ripple effect on the years since, since not every LMS adopted SCORM 2004, or adopted more than a partial implementation of it.

## Possible benefits of a library
1. You may already have a proven, tested system for executing content. Rewriting something custom risks new issues; a library lets you duplicate that consistency instead.
2. You may benefit from up- or down-conversion between SCORM 1.2 and 2004, or a library that also supports AICC. These swiss-army-knife approaches do cost you bandwidth, though.
3. Richer feedback, logging, and get/set management rolled up together is handy — without a library there's next to no error control.
4. For the features you're using, you don't want SCORM logic scattered across your content objects. Nested SCORM calls buried in random parts of your content risk getting rewritten by a developer who doesn't realize the logic already exists elsewhere.
5. You leverage years of content built across mixed platforms.

## Bandwidth
If bandwidth is a concern and all you're doing is loading, initializing, setting a score/completion/success, then committing and terminating, hauling around a full library is overkill — especially on mobile or low-bandwidth connections. The bare minimum is really just Initialize and Terminate; wanting score, success, completion, and session time reported takes a bit more work than that.

A couple of ways to lighten the load while still taking advantage of caching: point your content at CDNs or a central media server. You take on a dependency on that domain/server being available, but it beats pushing the same file into every SCO. Sites like Cloudflare.com are a great free way to host, or work with already-hosted scripts like http://cdnjs.com.

## Example
> **Naming coincidence:** this example defines its own `initSCO()`, `exitSCO()` and `findAPI()` functions from scratch. This page predates SCOBot 5.x, and those names now happen to match *real* methods on the `SCOBot`/`SCOBotBase` classes (`initSCO()`, `exitSCO()`, and a lower-level, undocumented `findAPI()`). They are not the same code — this is a hand-rolled, jQuery-era mini-library written to illustrate what a bare-metal SCORM integration looks like without any library at all, not a preview of SCOBot's own implementation. If you're looking for the real 5.x methods, see [[SCORM-SCOBot-Documentation]] and [[Lifecycle-and-Sessions]].

Please note the following example is void of error management, and mostly assumes a connection.  That could be tacked on, but for now its going to try to connect to the API_1484_11 (LMS) and then initialize.  On exit, it will set the exit type, completion, success, score scaled, commit and terminate.
``` javascript
var API = {
        connection: false,
        path: false,
        startTime: {}
    };

// FindAPI Method
function findAPI(win) {
    var attempts = 0, limit = 500;
    while ((!win.API && !win.API_1484_11) && (win.parent) && (win.parent !== win) && (attempts <= limit)) {
        attempts += 1;
        win = win.parent;
    }
    if (win.API_1484_11) {//SCORM 2004-specific API.
        API.version = "2004";
        //Set version
        API.path = win.API_1484_11;
    /*} else if (win.API) {//SCORM 1.2-specific API
        API.version = "1.2";
        //Set version
        API.path = win.API;*/
    } else {
        return false;
    }
    return true;
}

// LMS Connected Method
function lmsConnected() {
    API.path.Initialize("");
    API.startTime = new Date().getTime();
}

// centisecsToISODuration for SCORM 2004 (Needed for Session Time)
function centisecsToISODuration(n, bPrecise) {
    var str = "P",
        nCs = Math.max(n, 0),
        nY = 0,
        nM = 0,
        nD = 0,
        nH,
        nMin;
    // Next set of operations uses whole seconds
    //with (Math) { //argumentatively considered harmful
    nCs = Math.round(nCs);
    if (bPrecise === true) {
        nD = Math.floor(nCs / 8640000);
    } else {
        nY = Math.floor(nCs / 3155760000);
        nCs -= nY * 3155760000;
        nM = Math.floor(nCs / 262980000);
        nCs -= nM * 262980000;
        nD = Math.floor(nCs / 8640000);
    }
    nCs -= nD * 8640000;
    nH = Math.floor(nCs / 360000);
    nCs -= nH * 360000;
    nMin = Math.floor(nCs / 6000);
    nCs -= nMin * 6000;
    //}
    // Now we can construct string
    if (nY > 0) {
        str += nY + "Y";
    }
    if (nM > 0) {
        str += nM + "M";
    }
    if (nD > 0) {
        str += nD + "D";
    }
    if ((nH > 0) || (nMin > 0) || (nCs > 0)) {
        str += "T";
        if (nH > 0) {
            str += nH + "H";
        }
        if (nMin > 0) {
            str += nMin + "M";
        }
        if (nCs > 0) {
            str += (nCs / 100) + "S";
        }
    }
    if (str === "P") {
        str = "PT0H0M0S";
    }
    // technically PT0S should do but SCORM test suite assumes longer form.
    return str;
}
// initSCO Method
function initSCO() {
    // Search for LMS API
    var win;
    try {
        win = window.parent;
        if (win && win !== window) {
            findAPI(window.parent);
        }
    } catch (e) {/* Cross Domain issue */
    }
    if (!API.path) {
        try {
            win = window.top.opener;
            findAPI(win);
        } catch (ee) {/* Cross domain issue */}
    }
    if (API.path) {
        API.connection = true;
        lmsConnected();
        return true;
    }
    // I was unable to locate an API for communication;
}

// Exit SCO Method
function exitSCO() {
    var session_secs;
    API.endTime = new Date().getTime();
    API.path.SetValue('cmi.exit', 'normal');
    API.path.SetValue('cmi.completion_status', "completed");
    API.path.SetValue('cmi.success_status', 'passed');
    API.path.SetValue('cmi.score.scaled', '1');
    // Could save session time, but it would take a little more code.
    session_secs = (API.endTime - API.startTime) / 1000;
    API.path.SetValue('cmi.session_time', centisecsToISODuration(session_secs * 100, true));
    API.path.Commit("");
    API.path.Terminate("");
}

// Events for Load/Unload
$(window).bind('load', initSCO);
$(window).bind('unload', exitSCO);
```