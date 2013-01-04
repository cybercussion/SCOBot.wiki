## Pass or Fail
Within your content there is an approach to what passes or fails a student.  This may vary from presentation to presentation, but I've seen anything from just forcing the student to passed, to actually calculating and totaling up there performance.  In the design phase of a project, its a great idea to nail this down so developers designing these presentations can take advantage of SCORM to accomplish what is needed.
### Dependancies
imsmanifest.xml -- When creating the Content Aggregation Package, you can specify a 'minNormalizedMeasure' or scaled passing score in the SCORM world.  This means when the scaled score has exceeded the scaled passing score, the student will be set to 'passed'.
_Excerpt from a imsmanifest.xml_:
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