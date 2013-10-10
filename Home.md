![Documentation](http://cybercussion.com/vault/docu.jpg)

I'm doing my best to get this project documented.  I use it in several projects and have written hundreds of QUnit tests (and many more could always stand to be written).  I've broken down more Wiki pages to aid in helping you understand this project.  I can't teach you SCORM though, thats something you need to get familiar with on your own.

You can visit the core of the documentation at [SCOBot Documentation](https://github.com/cybercussion/SCORM_API/wiki/SCORM-SCOBot-Documentation)
or about the [SCORM CAM Packaging.](https://github.com/cybercussion/SCORM_API/wiki/SCORM-2004-Content-Aggregation-Model)
I've also included some base Instructional value to some of the decision making that goes into an approach for building content.  This will be on-going for a little while, but you can view that [here.](https://github.com/cybercussion/SCORM_API/wiki/Instructional-Design-Planning)

### Tools:
I've added a beta tool used to add some transparency to SCORM called "SCOverseer".  This is a bookmarklet that will allow you to display values occurring in a SCO you are testing without having to wade thru seas of endless line items in the console, or logs on the LMS.

[Test LMS Page](http://www.hivelms.com/test.html) - see the Green Bookmarklet on that page (drag it to your bookmarks bar).  I'll find a better home for it later after I formally release it.  Please keep in mind this bookmarklet only works with SCORM 2004 right now, but I'll try to add support for SCORM 1.2 soon.

SCOBot and the SCORM_API use the console for logging, if they are enabled, so that you can also "inspect element" and move to the "console" tab to view trace messages which can often be a great help.

### Cross Domain Warning
You may find yourself looking into this if your customer(s) desire to host their content from a central server using a different domain than your LMS. Try to look into the following:
* Easiest and least complicated solution is to find out if you can point an HTML file to the CSS, JS, or other binaries to the media server?  This would allow you to push a simple HTML file to the LMS, but it's taking all the assets from the media server.  This gets around the cross-domain issue.  This would also make your CAM packages very lightweight!  This also would have to be done at Author-time or you would need to go back and point to CDN's or the media server.  Other bonuses to this approach allow you to have a greater amount of caching vs. forcing the end user to download framework/libraries and other scripts over and over.
* More Complicated Solutions in the past have used Flash, Java and IFRAME proxies to solve the issue.  This begins to get more murky as you're talking about a LMS and Content API solution. Performance concerns arise if you have an extremely chatty course.  Use of proxies and callbacks to get around the same origin policy security error have a cost.

### SCORM Support/Guidance links
* [ADL SCORM 2004 3rd Edition](http://www.adlnet.gov/capabilities/scorm/scorm-2004-3rd#tab-resources)
* [Claude Oystn](http://www.scribd.com/doc/59315414/SCORM-Interactions)
* [Visual Guide SCORM 1.2 & 2004](http://bit.ly/zKxBFr)
* [SCORM Poster](http://scorm.com/wp-content/assets/scorm_ref_poster/RusticiSCORMPoster.pdf)  Please note: at the time I linked this there are some discrepancies in this document.
* [Brandon Bradley's XMind Diagram](http://www.xmind.net/share/brandonbradley/xmind-421310/)
* [Gist example: CMI Object Post session](https://gist.github.com/4675334)
* [LMS Runtime](http://scorm.com/scorm-explained/technical-scorm/run-time/)
* [Test Wrapper](http://www.ostyn.com/standards/scorm/samples/scorm2004testwrapwrap.htm)