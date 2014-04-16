## Disclaimer
If it doesn't go without saying, you may actually need to consider this requirement before you even build your content.  If your customer desires this flexibility, it will need to go into the thought process depending on how feature rich your content is.

## Considerations
There are a number of differences within the SCORM 1.2 specification.  One of the more major things to consider is what you effectively lose, and what you potentially lose.
Most the SCORM 1.2 specification was optional.  If you are just planning on recording session time, total time, some light scoring and a status of pass, fail or complete or incomplete you should be safe.  However, if you have Objectives and Interactions, Student data and preferences, the LMS may not support them.

Aside from the above, there are also character limits to consider.  Suspend data drops from 64K characters, down to 4096.  Bookmarking goes from 1000 to 100.  You lose the ability to 'read' from the interactions so you are essentially just posting interactions with no ability to retrieve the data stored in them.  One glaring oversight is the fact the 'description' of objectives and interactions didn't exist.  So the context of those interactions and objectives is lost.  You'll simply know the student interacted with things and have a level of latency, and result.  The actual answer "a" would mean nothing.  "t" for true, is nice but what was true?  This was made better in SCORM 2004.

Success Status and Completion Status are rolled up into a Lesson Status.  This is a combo of passed, failed, complete, incomplete which can leave some LMS's unable to mark the SCO "completed".  Mileage on this one will vary.  And as you may or may not have seen online this is a popular issue.

So if you are absolutely looking for a way to build a SCORM 2004 course, but have the ability to fall back to SCORM 1.2, this means you need to take a closer look at not only the types of information you're recording, but the amount of information you are recording.  Many pages can actually stress your suspend data space.
Commonly content developers save answers, arrays, and other delimited formats via Suspend Data.  This is still an effective place to ensure you can recall the student entry, or place objects back where the student left them. Ultimately, this may have your re-packaging your content if you don't take this into consideration up front.

Comments are normally over looked, but there is no 'appending' support.  This is just a bulk 4096 character string with no ability to append comments.  You would have to come up with a manager to maintain it, but a LMS is supposed to be able to read from this string.  Alternatively, you could manage it in the SCO itself and display these in review mode as an option.