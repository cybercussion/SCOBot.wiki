# SCORM/SCOBot Documentation
## About
The SCORM_API, SCOBot, and Local_API_1484_11 were put together to assist anyone looking to implement SCORM in their content.  The specification is rather large, and after several years working with it myself, I opted to try and get ahead of it last year after working with several projects that left me in a lurch.  Anyone knows much of the physical JavaScript written in the early 2000's is for a lack of a better term 'hard on the eyes'.  I wanted to blend in JSLint, JQuery, QUnit and dive into the specification(s) for SCORM.  It started off actually building a JSON based object to work with on the LMS side (API_1484_11).  I decided I had one side almost finished, why not try to do the same for the content side.
Anyone that starts out with SCORM, thats worked with say Web Services or any other point to point communication, will be blissfully surprised how unfortunately boiled down the standard gets described.  They'll tell you "just Initialize, Get/Set Value, Commit and Terminate".  Sure, those are API's you can call, but they don't tell you much of what you have to do to get that to all work.  So this is a manifestation of that, and my attempt to modernize the code along the way.

## Implementation Choices
You can choose to run this commando.  You'd only need to attach the 'js/scorm/SCORM_API.js' to your project and write against the standard yourself.  There are lots of checks and balances when you choose to do this.  You will write much code to manage the values your getting, how you'll handle them etc.  The sequence in which you make the calls.  The number of calls.  This would be up front and intimate with the standard.

If you'd like the 'just add water' approach, I've written the 'js/scorm/SCOBot.js' to be used in conjunction with the 'js/scorm/SCORM_API.js'.  This will 'auto-pilot' its way thru initialization coming embedded with load and unload events.  It will retrieve your Bookmarking, Suspended Data, Mode type, Entry type and manage your completion/success status and progress measure if you choose to let it.

Lastly, you can take along the 'js/scorm/Local_API_1484_11' if you choose.  This will mimic the LMS so when you run this locally it will still 'talk' to what it thinks is the LMS.  It won't be able to store or persist any of your data between sessions, but it gives you a eye into how things are behaving in your content prior to deploying it.  Right now its not a full enforcement of the 2004 Specification, so you can break some rules, but it does a good job of tracing out the session's CMI object in the browser console as well as other messaging which aid in development.

## Getting Started
### Implementation into your HTML
These `<script>` tags can be added to your presentation layer to include them in your project(s).

`<script type="text/javascript" src="js/scorm/Local_API_1484_11.js"></script>`
`<script type="text/javascript" src="js/scorm/SCORM_API.js"></script>`
`<script type="text/javascript" src="js/scorm/SCOBot.js"></script>`

### Implementation into your HTML or JavaScript
I've included the name space and some of the options you can pass into these when they are instantiated.

`var scorm  = new SCORM_API({`

 	`debug: true,               // true or false`

	`time_type: "GMT",          // UTC, GMT or ""`

 	`exit_type: 'suspend',      // suspend or finish`

 	`success_status: 'unknown'  // passed, failed, unknown`

    `}),`

    `SB     = new SCOBot({`

 	`interaction_mode: 'state'  // state or journaled`

    `});`
a