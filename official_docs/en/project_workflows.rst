Organising field surveys
************************

This guide follows a campaign in which surveyors visit named sampling units in
two rounds. Each unit has a mapped shape and each surveyor must pass a protocol
test before taking a task. Use your own field protocol to define the dates,
required observations and evidence.

How the modules work together
=============================

* **Geometry Management** (``geometry_management``) stores the reusable shapes,
  such as plots, transects or points. Its administration page shows who has
  effective permission to upload with a shape.
* **Classification** (``classification``) gives sampling units stable identifiers
  and arranges them in a hierarchy. It links a unit to one or more geometries
  and provides the unit and parent choices in upload forms.
* **Survey Management** (``survey_management``) uses those units to create tasks
  for dated rounds. It controls applications and assignments, grants access
  to assigned shapes and matches uploaded observations to the work submitted
  for review.
* **Knowledge Test** (``knowledge_test``) publishes tests and awards
  certificates. A campaign can require certificates as a condition of
  application and assignment.

A unit is a classification concept. Its geometry describes where to work.
A task links that unit to a round and a version of the protocol template. The
unit selected on the form, the geometry shown on the map and the geometry
recorded as evidence serve different purposes.

1. Prepare the project
======================

In :doc:`Module administration <modules>`, enable Geometry Management and
Classification before setting up the campaign. Survey Management requires
Classification. Enable Knowledge Test if you want to qualify surveyors in
OpenBioMaps. Make the survey and test modules available to the intended
participants and coordinators as well as administrators. Membership of the
campaign's participant groups is checked separately.

Install the matching Classification, Survey Management and Knowledge Test
frontends through the SPA manager as needed. Ensure the updated
:doc:`background worker <jobs>` runs before opening surveys or tests to users.
The project administrator creates the first campaign and designates its
coordinators. Coordinators manage their campaigns using their profile workspace.

2. Create and map sampling units
================================

1. In Classification administration, create a hierarchical vocabulary.
   For example, put **North meadow** under **Meadows**, then add **Plot N-01**
   and **Plot N-02** below it. You can import the vocabulary from CSV.
   Check the column mapping and preview before applying the import. The
   concept's UUID remains stable when you rename its label.
2. Upload the sampling shapes to Geometry Management. For example, upload a
   GeoJSON file with a named polygon for each plot. In the administration
   view, select the shapes, choose the corresponding concepts and verify the
   assignment preview before applying it. Give the shapes names that surveyors
   can recognise on the map.
3. Check that the geometry is attached to each concept you plan to survey.
   A parent geometry is never inherited by its children. If a unit has several
   assigned shapes, Survey Management collects them for its task target.
   A generic template can use a unit without geometry. Distance checks
   require a target geometry.

Flat tag lists can describe characteristics such as accessibility or habitat.
Use the hierarchy for the sampling units and use these lists for attributes
you want to filter or edit independently.

3. Prepare the upload forms
===========================

1. Open :doc:`Upload form management <upload_forms>`. Prepare the observation
   form for the clients that will collect data. Publish an API form for mobile
   use. Use an existing web form if surveyors will also submit from a browser.
2. Add a list or autocomplete field sourced from Classification for the
   sampling unit. Configure its hierarchy and any parent fields, for example
   site and plot. Use this same unit field when defining the template's
   evidence source. A field recording GPS position or a map geometry serves
   as spatial evidence and is configured separately.
3. Check observation dates and the destination table's configured date
   column. Set up :doc:`observation lists <observation_events>` and the
   tracklog or attachment fields needed by the protocol. If the protocol
   records non-detection, define the value surveyors should enter. A submission
   with zero matching observation rows counts as missing evidence.
4. Save and publish the linked forms. Survey Management follows the latest
   published version in the same form family. Keep the form active and its
   destination consistent with the evidence source.

For example, store the plot concept UUID in ``sampling_unit`` and the observation
time in ``observed_at``. In the task template, select ``sampling_unit`` as the
source’s unit column. In the source table settings, configure ``observed_at``
as the observation date column. Use the actual column names from your project.

4. Publish a test and define the qualification
==============================================

1. In Knowledge Test administration, create questions about the protocol.
   Use text, images or audio where appropriate. Assemble a test from fixed
   or randomly drawn questions. Set the intended groups, pass threshold,
   availability and feedback policy. Preview the test, then publish it.
2. Create an active certificate, for example **Meadow survey qualification**.
   Choose the required tests and the validity period. A certificate with
   several required tests is earned after all of them are passed.
3. Ask a pilot surveyor to open Knowledge Test in their profile and take the
   published test. After passing, they can check its result and the
   certificate's status in the same workspace. Use the administration results
   view to check the award.

5. Create the campaign and assign work
======================================

1. Set the campaign's start and end, time zone, classification branches,
   participant groups and coordinators. Select the required certificate in
   the campaign settings. Create the **Spring** and **Summer** rounds within
   the campaign dates. Rounds in the same campaign cannot
   overlap or share an endpoint. Check the dates before creating tasks,
   because a round's dates are fixed once it has tasks.
2. Create a task template. Add each evidence source, its sampling-unit field
   and the published forms that write to it. Configure required sources and
   checks such as a minimum list duration, a distance from the plot or a
   required photo. Use the protocol's thresholds. A new template version
   leaves previous tasks linked to their original version.
3. In the hierarchy, select the units or branches, the round and the template.
   Review the task creation preview and apply it. A concept can have one task
   per round. Each task keeps a snapshot of its target geometry for review.
4. Assign an eligible surveyor or open recruitment. Individual applications
   let surveyors apply task by task. Branch packages contain the open,
   unassigned tasks within a selected branch for one round. The coordinator
   approves the application or assigns an eligible participant directly.
   Review the selection before a bulk assignment.

All required certificates must be valid at application and at assignment.
A participant can still submit a task already assigned to them after a
certificate expires or is revoked.

6. Synchronise and collect field data
=====================================

1. As a surveyor, open the assigned task from your profile and check the
   unit, round and forms. The task's web form link prefills the sampling-unit
   field. In the mobile app, select the same project and account,
   synchronise the project and update the linked form while online. Press
   and hold the form name to force an update if necessary.
2. On the mobile map, look for the assigned shapes among permanent sample
   plots. They can also appear on the map used to enter a position in a form.
   Enable the permanent-plot overlay if it is hidden. The overlay shows the
   location of the unit. When recording the observation, select the correct
   unit in the form and enter the position or geometry the protocol requires.
3. In a linked form, the Classification list for the unit and its configured
   parents is limited to eligible assigned units and their ancestors. This
   applies to web and mobile form choices. A form linked to the campaign may
   therefore have no unit choices until you have a task. If you have several
   assignments, use the task details to choose the right unit.
4. Record the observation date within the round, start and finish the
   observation list as required, and collect any track or photographs.
   Upload the records and attachments. Then open the task and submit it for
   review with the outcome and any explanation. Uploading data and submitting
   the task are separate actions.

The task grants access to the project's geometries currently linked to its
unit while the assignment is eligible. Reassignment or closure removes that
task's share. Manual shares and shares from other tasks can keep the geometry
available. Synchronise again to refresh the device's map data.

The choice filter applies only to forms explicitly linked to a survey template.
Standard form and data permissions still apply. In the classic web form, a
compatible ``obm_geometry`` field can also offer **Geometry from list** when
the geometry is available for upload.

7. Check the evidence and close the task
========================================

The worker matches observations by unit, observation date within the round
and the current assignee. It then uses observation-list metadata and linked
tracks or files to evaluate the template checks. Check the findings and the map
in the review workspace. The saved target on the task may differ from the
current shape if an administrator has edited the unit since task creation.

Accept the work or return it with an explanation. An inaccessible visit can
be submitted with an explanation and reviewed as an omission. Document the
reason when accepting a deviation. Wait for the worker to confirm the
decision. Use the coverage map and list to find units without tasks or work
that still needs review.

Before rolling out the campaign
===============================

Run one task with a participant account. Verify the certificate requirement,
assignment, permanent-plot overlay and unit choices on that account. Submit
an observation list and confirm the worker finds it in the task review.

* **Shape missing from the mobile map.** Check the geometry assignment on the
  concept and the participant's effective upload access in Geometry
  Management. Refresh the project on the device and check the map overlay.
* **The form has no units.** Check that the linked published form is active and
  points to the correct destination, the unit field uses Classification and
  the participant has an eligible task.
* **The task has no evidence.** Check the uploader account, unit, observation
  date, observation-list ID and successful upload. If the configuration or
  data was corrected, request a recheck from the task workspace.
