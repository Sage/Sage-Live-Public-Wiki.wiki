### Overview

When creating Custom Objects, there are a few steps to keep the objects consistent and identifiable.

### Custom Object Prefix

When creating Custom Objects, it is important to follow the Sage convention to all objects are consistent.

Give the custom object a Label and Plural Label, then the Object name must be prefixed with Sage_XXX_ where XXX is the feature the objects belongs to i.e. WFM for Workforce Management.

When selecting a Data Type for Record Name, make sure you choose wisely as once manage packaged, this cannot be changed between types.  Use an Auto-Number when there is no point in the user giving the record a name, in the case of Employee it should be of type Text.  Note, simply call the field 'Name' not the suggested 'Employee Name'.

![ISV Guide - New Custom Object](https://github.com/Sage/Sage-Live-Public-Wiki/blob/master/isv-guide-new-custom-object.PNG)

Once a Custom Object has been created, the only other field that is necessary is an External ID field called UID.  The decision was taken to add a UID to every Custom Object so it can be used for uniquely identifying records.

![ISV Guide - UID Field](https://github.com/Sage/Sage-Live-Public-Wiki/blob/master/isv-guide-new-uid.PNG)

Make sure the field is of type 'Text' and the field is unique and marked as 'External ID'.

With this UID in place, an UPSERT can be performed using the External ID as the field to use to identify the record 

<pre>
Database.Upsert(employees, Sage_WFM_Employee__c.UID__c, true);
</pre>

The code performs an UPSERT of a list of employees, using the field UID__c on Custom Object Sage_WFM_Employee__c. 

Once the UID field has been created, there will sometimes be the requirements for a user to set the UID, this is the case for Tax Treatments, Codes and Rates, but in most cases Sage will auto-generate the UID and it must be Org unique.

To auto-generate a UID, create a workflow rule, select the Custom Object and then set the following criteria.

![ISV Guide - New Workflow](https://github.com/Sage/Sage-Live-Public-Wiki/blob/master/isv-guide-new-workflow.PNG)

If the user doesn't supply a UID on the creation of a record, then this criteria will be triggered.

Once the criteria is set, create a New Field Update and set the following

![ISV Guide - New Field Update](https://github.com/Sage/Sage-Live-Public-Wiki/blob/master/isv-guide-new-field-update.PNG)

To make the UID Org unique, we prefix the ID of the record with the OrgId so if this record gets exported to another Org, it will remain unique.

**Parent Page**
* [ISV Guide](https://github.com/Sage/Sage-Live-Public-Wiki/wiki/ISV-Guide)