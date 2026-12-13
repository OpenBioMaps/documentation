Form editor
***********

Enable the project module ``form_editor`` and give both its intended users and
its administrators access. In its settings, choose the published API forms to
offer. On the upload page, choose **Open in the form editor** next to one of
those forms, or open the form editor from your profile. The workspace lets you
submit forms and browse the records you sent.

Administrators can configure attached forms, including forms limited to one
attached row. The records browser can filter on attached rows and JSON items
where the administrator has configured those filters. A list filter offers a
searchable selection of values. A JSON item filter can combine numeric
comparisons on the same item. JSON form fields require the
``project_forms_data.json_schema`` supervisor update and a Project API release
that supports JSON fields.

To support saved form drafts, apply the per-project **form_drafts table**
Supervisor update and use a Project API release that supports drafts.
