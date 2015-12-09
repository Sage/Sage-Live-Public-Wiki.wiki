### Overview

When creating a Trigger for an sObject, it is best practice to code all Trigger logic into an APEX class, outside of the Trigger itself.

The benefits of this are:

* Easier to read code, not having all the logic in once place
* As Triggers are executed in batches of 200, using a Static Class can collate all of the records, not just the relevant 200

The class used to implement the Trigger can access the Trigger context as if it was the trigger itself, see [Trigger Context Variables](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_context_variables.htm).

Example Trigger

<pre>

trigger Sage_COR_Job_Trigger on s2cor__Sage_COR_Job__c (before insert, before update, before delete) 
{
    if(Trigger.isDelete)
    {
        Sage_COR_Job_Trigger_Helper.ProcessJobDeletes(Trigger.Old);   
    }
    else
    {
		Sage_COR_Job_Trigger_Helper.ProcessJobs(Trigger.New);
    }
}

</pre>

Example Class

<pre>

public without sharing class Sage_COR_Job_Trigger_Helper 
{
    public static void ProcessJobs(List&lt;Sage_COR_Job__c&gt; items)
    {
        if(Trigger.isExecuting)
        {
            if(Trigger.isInsert && Trigger.isBefore)
            {
                for(Sage_COR_Job__c item : items)
                {
                    try
                    {
                        Id schedulable_id;
                        
                        // setup the original job...
                        schedulable_id = system.schedule(item.Name, item.CRON_Expression__c, new Sage_COR_Scheduled_Ledger_Alerts());    

                        item.Schedulable_Id__c = schedulable_id;
                        item.Active__c = true;
                    }
                    catch (Exception ex)
                    {
                        system.debug(ex.getMessage());
                        system.debug(ex.getStackTraceString());
                    }
                }
            }
        }
    }
    
    public static void ProcessJobDeletes(List&lt;Sage_COR_Job__c&gt; items)
    {
        if(Trigger.isDelete)
        {
            List&lt;Sage_COR_Job__c&gt; itemsToDelete = [SELECT Schedulable_Id__c, Active__c FROM Sage_COR_Job__c WHERE Id IN :Sage_COR_Extensions_List.SelectFieldId(items, Sage_COR_Job__c.Id)];
            
            for(Sage_COR_Job__c item : itemsToDelete)
            {
                if(item.Schedulable_Id__c != null)
                {
                    system.abortJob(item.Schedulable_Id__c);
                    item.Schedulable_Id__c = null;
                    item.Active__c = false;
                }
            }
            
            upsert itemsToDelete;
        }
    }
}

</pre>

**Note: If a Trigger causes an change to the record, the Trigger will likely fire again, there is a governor limit on the number of times a Trigger can fire (Sure this is 5 times) so be selective on what is created/updated/deleted in the Trigger logic**

**Parent Page**
* [ISV Guide](https://github.com/Sage/Sage-Live-Public-Wiki/wiki/ISV-Guide)