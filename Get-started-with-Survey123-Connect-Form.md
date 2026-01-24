Survey123 is a simple and intuitive form-centric field app. A new survey can be created in either Survey123 Web or Survey123 Connect. While Survey123 Web is very user-friendly for beginners, it does not contain all the capabilities of Survey123 Connect, such as the barcode reader.
This article will focus on Survey123 Connect, demonstrating a summary of its major capabilities. Its aim is to help novice users.

Click [here](https://raw.githubusercontent.com/ivinnyaraujo/gis-maps-spatialanalysis-more/refs/heads/main/survey123_template_workflow.xlsx) to download the template form used for this article.

## Basic Info to Design Questions
The fields _type_, _name_,_label_, and _hint_ are essential to design questions.

* **Type:** Under _type_, select the question type in the dropdown of the cell. If you want to get the date and time, the type is _dateTime_, if you want to write a text, then select _text_, etc. Every form will contain a sheet called _type_. This sheet contains relevant information for you to select the best type to be used.

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/f5fc07cc-75f8-44c0-b339-9e9ddc045582)

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/b6c62397-acf3-4f26-8cb8-a0e04537b4c2)

* **Name & Label:** The _name_ is the schema name of the layer generated as a feature service when the survey is published. The name cannot contain spaces. In contrast, the _label_ is the alias name of the attribute.

* **Hint**: Used to add a full description of the question in the form.

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/9ab6ffcd-ff0f-4cfe-8f78-e1e22701103c)

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/8955de02-b8b2-4982-bc68-e4e15b76f550)


## Group Questions
The form can be divided into groups of related questions. To create these groups, use the _type_ **begin group** and label the group name. To end the group, use the _type_ **end group**. E.g. the form below is divided into 4 groups, each one with a unique group label.


![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/975ceb0d-5c72-441e-a4a0-eb3a50464f38)


## Using Constraints to Improve Data Quality

A few constraints can be added in the form to guarantee the data quality from field data capture, such as:
* Make a required question: if the field is essential to the survey, by making the question required, the survey form cannot be submitted. A required message can be added to inform the data collector that the question is required and even add further instructions (if applicable).

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/a145b23e-c282-4ecd-a581-20ee7528c939)

* Read Only and Default Values: you might want a field to auto-populate and not allow the data collector to modify that field. For instance, this can be applied to capture the date and time of the survey, in which the default value is _now()_ and the question is read-only.

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/e4c2f3f7-d35f-4b7a-b0a3-255a338cd96d)

* Apply Constraints Rules: the field _constraint_ can be used to specify rules for the data collected. For instance, to capture images in the form below, the constraint rule was set to allow a minimum of 1 image and a maximum of 3 images. This can also be applied to other cases. For example, if the value to be collected is from 0 to 100, this range will be the constraint used, helping to avoid typing errors.

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/05054caa-79e9-4e78-95ef-21385b645f4b)

## Add Nested Questions

Conditionals can be added to show or hide questions depending on the answer to the question above, creating nested questions.  In Survey123 Connect, the attribute _relevant_ is used for that.
In the example below, there are two possible answers for _Meter Box Type_: either _Smart_ or _Mechanical_. If it is _Smart_, 6 nested questions will appear below. If it is _Mechanical_, two questions will appear below. E.g. if _meter_serial_number_ is equal to _Smart_, then the _relevant_ field in the form is  _${meter_box_meter_type}='Smart'_.

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/5c0dc919-10f1-450d-b754-015c40710830)

![Nested Questions Survey123](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/1a7a3fad-ac80-4af4-a758-c00258c84142)

## Set Data Type Length

The _fieldLength_  field is used to set the length of the attribute. For instance, for _meter_serial_number_ the length was set to 100. This field is not required for data types that do not require length, such as integer and double.

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/adca8b20-661d-4fe4-baeb-f89f5175f9ff)

## Add a Designed Map to Pick a Geopoint

Add the map item ID URL in the _body::esri:style_ attribute. This will allow adding designed maps to the survey. The map can contain contextual layers that will support the field data capture, such as water network layers for this water meter example. This field can also include the minimum capture zoom level, such as _minCaptureZoomLevel=19_ in the example below.

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/3cb255ac-0ed8-48c3-94aa-885a91ebd1e9)

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/185e336f-1c65-414e-bea7-4cd07b718377)


## Barcode Reader to Optimise Typing Time and Reduce Typo Errors

_Barcode_ type can be used to allow barcode and QR code reading. This not only optimises typing time (especially for long codes) but also reduces the chance of typo errors during the field data capture (consequently improving the data quality of the survey).

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/40b752e6-b524-4980-a228-ea3923dea1c3)


https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/01d60030-7747-4831-896b-751dd1b17bd5

## Create a List to Use Single o Multi Selection Option

If the fields are known, a select list can be created, generating a horizontal, vertical, or dropdown menu option.

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/2731d9da-7fb2-4d88-b27d-e6a64fcb55c0)

* To create a list, select type _select_one [list name]_ (pick only one option) or _select_multiple [list name]_ (allow multiple selections)

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/0b493fc5-f61c-40f4-80e5-13cba0a57e63)

* Create list name E.g. list_current_registered_information_meter_serial_number, so the attribute will be _select_one list_current_registered_information_meter_serial_number_
* Go to form sheet _choices_ and add all the options to be available for the list you are creating

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/ba10c12a-bd9a-41f9-8aa2-c8cddb83758a)

## Calculate a Field to Preload Data From a CSV File
* If you want to pre-populate fields based on the values of a previous answer, a .csv file can be added to the survey in the _Media_ section of Survey123 Connect. See full details [here](https://doc.arcgis.com/en/survey123/desktop/create-surveys/xlsformformulas.htm#ESRI_SECTION1_A3C2F3566F974734B55ECECD31C6CA91).

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/9dad9356-c948-44f8-a72c-a31f41f318b4)
***Addresses, meter numbers, and models were merely invented. Used for training purposes only.**

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/9f08df4a-2f49-4ce3-ad5c-4face4ba0031)

* To preload the data from the CSV, the _pulldata()_ function is used. This function requires four parameters to be specified:


![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/9a8182c1-6044-412c-a33d-da0bfb122ad5)

* The _pulldata()_ function is added to the _Calculation_ field in Survey123 Connect Form:

![image](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/3c09d5a4-2652-4855-b60a-bcf8022f9909)

* The final result will be the below:

![pre-populate field from a csv file](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/1cbfac1f-00ff-4736-b25b-1b0e7101e8a4)

## Create Customised URLs to Auto Populate Values From Existing Layers - Integrating Field Maps and Survey123 Forms
* If you want to auto-populate fields based on the values of an existing layer, you can create customised URLs and add them to the existing layer pop-up on _Field Maps_. By using this workflow, we need to map the equivalent fields between the existing layer and the attribute name of the survey form in _Survey123_. This workflow automatically populates existing values on the survey form, without adding extra questions for the field crew to complete. These questions will be added as read-only and will be hidden from the survey form, however, they will be available on the layer for analytical purposes.

* This solution integrates _Field Maps_ and _Survey123_, by giving the contextual map view but also enabling users to open the survey from the layer pop-up in Field Maps.

```
https://survey123.arcgis.app?itemID=<formID>
  &field:asset_id={assetid}
  &field:client_ref={clientref}
  &field:service_status={status}
  &field:site_name={sitename}
  &field:site_address={address}
  &callback=https://fieldmaps.arcgis.app
```

* The URL acts as a “translator,” passing values from the layer into the survey form automatically.
  * The left side e.g. `field:asset_id` is the Survey123 field name.
  * The right side inside { } e.g. `{assetid}` is the Field Maps layer attribute.
* `itemID` → the ID of the Survey123 form
* `callback` → ensures the user returns to Field Maps after completing the survey

## Create Email Notifications For Submitted Answers From Survey123 Using FME Flow
* Generate a webhook in FME Flow and then insert the webhook URL into the Survey123 form
![Webhook URL generation and survey123 settings](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/392d945b-2dc7-485e-b81b-48b85e3844c8)

* Create a workspace that will fetch attribute values from the survey whenever a new answer is submitted (this is submitted in JSON format). The workspace will fetch the attribute and create a customised HTML message that will be sent via email (see sample [here](https://github.com/ivinnyaraujo/FME/blob/main/Fetch%20attributes%20from%20JSON%20and%20workflow%20to%20send%20Survey123%20email%20notification.fmw)). Once the workspace is complete, publish it at FME Flow.

![Fetch attributes from JSON and workflow to send Survey123 email notification_](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/346e0748-be2f-49b4-9d4e-0918a419649e)

* The next step is to create an FME Automation with the parameters below and start the automation. Whenever a survey123 inspection is complete in which _Follow up Required = Yes_, specified users will be notified.


![Survey123 email notification from FME Flow](https://github.com/ivinnyaraujo/ArcGIS-Field-Apps-Survey123-Field-Maps-and-More-/assets/93143603/ef22ab47-fa48-4ca3-ae04-a5d2210d903a)

Additional resources:
* [Working with Z values in Survey123](https://community.esri.com/t5/arcgis-survey123-blog/working-with-z-values-in-survey123/ba-p/895011)
* [Pulling data from geopoint questions](https://community.esri.com/t5/arcgis-survey123-blog/pulling-data-from-geopoint-questions/ba-p/896838)
* [Geopoints](https://doc.arcgis.com/en/survey123/desktop/create-surveys/geopoints.htm)
* [Survey123 Formulas](https://doc.arcgis.com/en/survey123/desktop/create-surveys/xlsformformulas.htm)
* [Survey123 Choice Filters](https://community.esri.com/t5/arcgis-survey123-blog/survey123-tricks-of-the-trade-choice-filters/ba-p/894046)
