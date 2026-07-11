This gives a general overview of what a SCORM CAM can accomplish. _Note: you may also hear this called a "PIF," a Package Interchange File._ It's not necessarily meant to be manually created, but you can do this with some basic tools:
* A zipping tool (commonly built into the OS). Tip: some LMSs are temperamental about zip format — hidden files like `.DS_Store`, `.svn`, `.git`, etc. can invalidate the package. I have a SCOZipper tool for OS X (Mac) linked on the Wiki Home page.
* A text editor — Notepad, TextEdit, or something more advanced like UltraEdit, Oxygen, or Aptana Studio for editing the XML manifest.

A CAM is the mechanism for delivering a content package to an LMS that supports SCORM 2004. It uses a manifest, `imsmanifest.xml`, describing the package: the sequence and navigation of your content's organization, the resources it uses, and optional parameters to control content behavior.

![CAM Directory](https://cybercussion.com/css/img/CAMDirectory.png "CAM Directory")

Alongside the manifest are all the schemas that validate the markup and metadata, required to sit in the root of your package. It would've been nice if they lived in their own folder, but that's not how it works — the root ends up looking cluttered.

The package needs to be self-contained. Don't zip the parent folder that houses these files — if you do, the LMS may fail to import it because it can't find `imsmanifest.xml` inside a subfolder of your package.

You'll notice a folder called "content." This is the only folder I place directly in the package root — it holds the Shareable Content Object(s) being bundled. You can place files directly in the package root instead, but for organization I recommend a dedicated content folder so it doesn't cross-contaminate with the files the CAM itself requires. To recap: everything else in the package exists to make the import succeed.

## Designing your delivery
A manifest's scope is meant to stand on its own, be part of a course, or convey many courses. The spec doesn't offer consensus on how to push a very large CAM, largely because repositories vary in how they store content, and you're stuck moving large packages over FTP or HTTP either way. But you don't necessarily need to bundle content into a CAM/PIF at all — `imsmanifest.xml` can point to a fully qualified URL, like a content repository you host separately. If that repository has security wrapped around it, that's its own set of hurdles.

## Manifest: imsmanifest.xml
This file has mandatory and optional contents depending on how simple or complex your package is. Think of it as a structured inventory, or a table of contents. XML, like HTML, is tag-based: you open and close tags like `<tag identifier="001"></tag>`, with attributes (also called nodes or elements) inside them. An unclosed tag, mismatched quotes, or a typo in a tag name produces invalid markup that will fail to import — the tools above help avoid that, or you can open the XML directly in a browser (IE, Firefox, Chrome, Safari) to confirm it loads.

## Mandatory parameters with some optional values to consider:
Note: open `imsmanifest.xml` itself to see the actual XML formatting — this list keeps things to bullet points rather than embedding markup in prose.
* **Manifest**
    * **Identifier** – Identifies the manifest; unique only within the manifest itself, not globally (a common question). Identifiers are normally handed out by authoring systems, so if you're doing this by hand, take care not to duplicate any across the package. No spaces allowed.
    * **Version** – Increment as you release the CAM to distinguish between manifests sharing an identifier — think software release numbers (1.0, 1.1, 2.0…). Max 20 characters.
    * **Metadata**
        * **Schema** – "ADL SCORM": rarely changes.
        * **SchemaVersion** – "2004 3rd Edition": rarely changes unless you're publishing in 4th edition, which depends on the LMS's SCORM edition support.
    * **Organizations**
        * **Default** – Points to your default organization identifier.
        * **Organization**
            * **Identifier** – Unique ID within the manifest. When doing this by hand, I typically follow an `ORG-000`, `ORG-001` convention for readability.
            * **Adlseq:objectivesGlobalToSystem** (optional) – Defaults to true.
            * **Title** – 200-character limit for this tier's title.
                * **Item** – Can nest many levels, typically mirroring your table-of-contents structure; appears 0 or more times. If you have one or more SCOs at this level, add them here.
                    * **Identifier** – Your own internal SCO ID, e.g. `ACT-000`, `ACT-001`.
                    * **Identifierref** – Points to the resource identifier for this item (SCO).
                    * **Isvisible** (optional) – Defaults to true; set false to hide it from the structure.
                    * **Parameters** (optional) – `?name=value&#038;state=WA` format, pushed into the SCO's launching file, 1000-character limit. Use it to pass a theme, grade, or other values that change the SCO's look or behavior. `&#038;` is the entity for an ampersand — a raw `&` breaks the XML markup.
                    * **Structure** (optional) – Defaults to hierarchical, 200-character limit.
                    * **Adlseq:objectivesGlobalToSystem** (optional) – Defaults to true.
                    * **Title** – 200-character limit for the SCO's title.
                    * _Advanced optional values at this level also include Launch Data, completion threshold, scaled passing score, time limit, time limit action, and attempt limit — covered later._
    * **Resources**
        * **Resource**
            * **Identifier** – Unique ID. I typically use `RES-000`, `RES-001`, etc.
            * **Type** – `webcontent` (I haven't found another setting used for this).
            * **Adlcp:scormType** – `sco`, or `asset` for shared dependencies (see Shared Assets below).
            * **Xml:base** (optional) – Specify a folder, e.g. `content/QUnit_Tests/`, so you don't re-enter it per file below. This could even be a fully qualified URL to a media server, meaning the SCOs themselves don't have to ship inside your CAM package — just the `imsmanifest.xml` (food for thought).
            * **Href** – Typically `index.html`, `player.html`, or whatever your launching file is.
            * **Dependency** (optional element)
            * **Identifierref** – `common_files` or the name of your shared asset resource.
            * **File** (one element per file used by the SCO)
            * **Href** – `index.html`

## Shared Assets/Resources
Typically managed by a system, but doable by hand. You may have several SCOs sharing core files — CSS, JS, HTML — or audio, images, video. This saves the student bandwidth by letting each SCO pull from a shared asset pool included with the CAM package, and shrinks the package's overall file size. To take advantage of it:

* Evaluate which files are shared between all SCOs in your package.
* Adjust the `index`/`player.html` file paths to go back a directory, since assets are no longer relative to the launching file — use `../` to walk up the tree. Example: `<script src="js/jquery-1.8.3.min.js">` becomes `<script src="../shared/js/jquery-1.8.3.min.js">`.
* Consider a base-path or domain variable added to all your file paths — from launch parameters (above) or hardcoded — for sweeping design changes later.
* Consider designating shared vs. local assets at the authoring level, including a workflow for promoting a file to "shared" and updating every SCO in the CAM package that used it.

## Advanced Optional Values
Every item in the manifest can carry a series of parameters to increase control over its behavior.

1. **Launch Data** – Called `adlcp:dataFromLMS` in the manifest. This passes name=value pairs, formatted as a query string, into the SCO — usable as long as the SCO is built to read the values. Document these parameters with your SCO developer(s).
1. **Completion Threshold** – A decimal/percentage (0–1) for how much content the student needs to view to be "complete." Example: set 0.9 and the student needs to complete 90% of their objectives or view 90% of the pages, depending on how the SCO defines "complete." Beware: setting this lets the LMS manage completion via the SCO's `cmi.progress_measure`.
1. **Scaled Passing Score** – A decimal/percentage (0–1) for how well the student needs to do to "pass." Example: set 0.6 and the student needs 60% or higher.
1. **Limit Conditions** – `attemptLimit` caps how many times the student can view the SCO, managed by the LMS. `attemptAbsoluteDurationLimit`, in PTHMS time format, caps how long the student has to complete the SCO, managed by the SCO. Verify the LMS actually supports the attempt-limit parameter, and that the SCO has a timer implemented — otherwise these are just suggestions.
1. **Flow Control** – Specify whether the SCO can auto-advance to the next SCO, and/or restrict the student's movement to forward-only or limit their ability to choose.

### Examples
[Sequence & Navigation: Prerequisite Example with status and scoring](https://gist.github.com/cybercussion/11192402)
