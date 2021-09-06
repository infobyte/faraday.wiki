# Executive Report

## Intro 
No more 3AM reporting!

The **Executive Report** feature lets you create (as the name implies) reports using the results obtained in each workspace. When an Executive Report is created, all the data from the Status Report is automatically processed and placed in a Word compatible document that can then be downloaded

## Managing Executive Reports
To manage your reports you need to access Faraday's Web UI and click on the Executive Report icon:

![Icon](./images/executive_reports/icon.png)

All the reports will be listed, including their information, status and link to download.

## Making a report

To create a new report, navigate to the Executive Report component and click on New. A form will open asking for the following fields:

* **Report Name** - name of the report file
* **USe only confirmed vulns for this report** - if this checkbox is selected, no false positives will be present in the final report
* **Tags** - when selected, vulnerabilities will be filtered by the selected tag. If more than one tag is selected, all vulns containing one of those will be present in the final report
* **Template** - select the template to use as a base for your report. Depending on the selected dataset the options will change. 
* **Title** - this is the name that will be used to create the cover of the report.
* **Client Name** - Client name to be used inside the report.

To edit a report, select it and click on the Edit button. A modal will appear allowing you to modify all the report fields. Save it and a brand new report will be generated, keeping the original version intact. 

If, instead, you want a new report that is exactly like an existing one but with the current data of your workspace, you can click on the Regenerate button in the reports list. Reports can only be regenerated one at a time, so the regeneration buttons are disabled while this action is being performed.

### Technical details tab


The following are a sort of placeholder fields for information that's commonly added to most reports. They are text fields and can be used for any relevant information, not just for what they're named after:

* Scope   
* Objectives   
* Summary   
* Conclusions   
* Recommendations   

![Excecutive](./images/executive_reports/executive_report_1.png)

Faraday processes all the information and spits out a shiny new report that is automatically available for download.

![Report](./images/executive_reports/template_faraday_word.png)


## Filtering

There are two main ways to manage the data that goes into the final report - **confirming** vulns and **tagging them** .


By default all of the vulnerabilities added **manually** are set as confirmed and all of those added **by a Plugin** are set as false positives . If the checkbox **"use only confirmed vulns"** is selected, the report will only contain **confirmed** findings.

If you need a custom report that includes only some of the findings in the workspace, you can also tag the desired vulnerabilities and then create a report only with that tag.

At least one vulnerability must be tagged in order to have the option to generate a tag-filtered report. When the form opens an option to select tags will appear. Keep in mind that one or more tags can be selected.

These two parameters (confirmed and tags) can be mixed to create different outcomes.


![Excecutive_report_for_test](./images/executive_reports/executive_report_2.png)

## Deleting a Report
From the Executive Report window, select the document and click on Delete ![delete](./images/executive_reports/delete_button.png)

## Templates

We use Jinja2 to create Report Templates. Check this [Artcile](/How) to get more information!

### Datasets
Faraday provides two different datasets to create Executive Reports - *generic* and *grouped*.

The  **generic  dataset**  provides one entry for each individual vulnerability with all of its fields readily available as a dictionary. The field parent contains an ID corresponding to the Vulnerability's parent (either a Host or a Service).

The  **grouped  dataset**  groups vulnerabilities by name and description. If two or more vulnerabilities share the same name and description, they will be presented as one. The field parent contains a Python Dictionary-style object with the parent IDs as keys and a Python Dictionary-style object containing evidence_subdoc, data and target as values. Tags and references will be merged for vulnerabilities that are grouped and not separated by parent.

Keep in mind that each template should be designed for a specific dataset and that these are not interchangeable. The default templates that come with your instance are located at

`/home/faraday/.faraday/executive_reports_templates/`



