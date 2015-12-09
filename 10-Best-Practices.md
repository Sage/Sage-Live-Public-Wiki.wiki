# 10 Best Practices

### Bulkify

Bulkification is required when developing on Salesforce1 because of the governor limits imposed by the platform.  In traditional hosting environments or on-premise development, database round trips are cheap therefore inserting one record at a time on whilst iterating a collection is perfectly acceptable, however on Salesforce1 if your collection is larger than 100 then there will be an issue where the DML governor limit is reached and the transaction will abort with an uncatchable exception.

Also, with the Salesforce database being one very large database table holding everyone's data together using isolation models, finding your segment of data is time and resource consuming, so while they are there in your space, get as much as possible.

The avoid such issues, creating a in-memory collection of the items and inserting them in one pass is required.

<pre>

List&lt;CustomObject__c&gt; collection = new List&lt;CustomObject__c&gt;();


for(integer 1 = 0; i &lt; 500; i++)
{
	CustomObject__c obj = new CustomObject__c
	(
		Name = 'Item ' + i
	);

	collection.add(obj);
}

Database.insert(collection, true);

</pre>

Also, DML statements are not limited to one type at a time, you can insert/update/upsert up to 10 different types in one statement, so consider this when collecting records for DML.

<pre>

List&lt;sObject&gt; objectsToInsert = new List&lt;sObject&gt;();

objectsToInsert.add(new CustomObjectX__c( Name = 'X' ));
objectsToInsert.add(new CustomObjectY__c( Name = 'Y' ));
objectsToInsert.add(new CustomObjectZ__c( Name = 'Z' ));

database.insert(objectsToInsert, true);

</pre>

### Batchify

Batchification is the term used to process large numbers of records in one asynchronous future process; and the main benefit for this is the increase in governor limits such as number of records able to be read via SOQL increasing from 50,000 to 100,000.


Batch processes require the implementation of an class 'Database.Batchable', and the query parameter of the default constructor retrieves the records that are being batch processed.


<pre>

public with sharing class CustomObject_Batch implements Database.Batchable&lt;sObject&gt;
{
	global final String Query;
	
	public Sage_ACC_Batch_Bank_Transactions(String q)
    {
        Query = q;
    }
    
    public Database.QueryLocator start(Database.BatchableContext BC)
    {
        return Database.getQueryLocator(Query);
    }

    public void execute(Database.BatchableContext BC, List<sObject> scope)
    {
		// batch logic
	}
	
	global void finish(Database.BatchableContext BC)
    {
    }
}

</pre>


To execute a batch process


<pre>

database.executeBatch(new CustomObject_Batch('SELECT ...'));

</pre>



### APEX Sharing

When developing APEX classes, it is required (especially for Security Review) to be explicit whether the want the APEX to respect the sharing rules for that particular user who the code is executing under. There are two options for sharing:

#### With sharing

With sharing will execute the code respecting the sharing rules and access privileges of that perticular user, meaning if they do not have access to a specifi
c custom object and the APEX queries that object, the user will receive an error.


<pre>

public with sharing class ApexClassX
{
}

</pre>

#### Without sharing

Without sharing will execute teh code without respecting the sharing rules and access privileges of that particular user and effectively treat the user as a Salesforce System Administrator (phenominal cosmic power) and retrieve data or execute any operationg with full access.


<pre>

public without sharing class ApexClassY
{
}

public class ApexClassZ
{
}

</pre>

** Note: The default sharing type for APEX if not explicitly set will be WITHOUT SHARING (I know, I don't know why either&hellip;) **

*Caveat: Classes that are without sharing will not becessarily fail security review, you will just be asked to justify the reasons for executing as System Administrator and if the response is deemed to be reasonable then you will be fine, but remember, be explicit!*


### SOQL - Iterating Collections

When reading data from the database using SOQL the usual pattern would be to store the collection of records in the heap and iterate over them immediately after.

<pre>

List&lt;CustomObject__c&gt; collection = [SELECT Name FROM CustomObject__c WHERE Name LIKE '%foo%'];

for(CustomObject__c item : collection)
{
	// do something with item
}

</pre>

Unfortunately with Salesforce1 there is also a heap limit for that transaction! So the best practice (if applicable) is to immediately iterator over the collection as it is read from the query.

<pre>

for(CustomObject__c item : [SELECT Name FROM CustomObject__c WHERE Name LIKE '%foo%'])
{
	// do something with item
}

</pre>


### DML

When performing DML operations there are a couple of considerations

#### AllOrNone


DML can be performed in multiple ways, with slightely different syntax but a huge difference in execution.


<pre>

List&lt;CustomObject__c&gt; collection = new List&lt;CustomObject__c&gt;();
collection.add(new CustomObject__c ( Name = 'X' ));

insert collection;

</pre>


This approach will insert the collection of records into the database (great!) but if one record does not pass validation or the required fields requirement then the whole transaction will be rolled back and thrown out.  If this is what you want then excellent.


However, you may want to insert the records that would have been successful or at very least, identify which records did fail.


<pre>

List&lt;CustomObject__c&gt; collection = new List&lt;CustomObject__c&gt;();

collection.add(new CustomObject__c ( Name = 'X' ));
collection.add(new CustomObject__c ( Name = null ));

database.saveresult[] results = database.insert(collection, false);

</pre>


The difference in this approach is the addition of the second parameter which effectively tells the platform to insert what it can and return a collection of the insert results (those that inserted and those that failed).


**Note: the 'insert collection' notation is shorthand for database.insert(collection, true);**

#### External Ids

Salesforce1 has the concept of external id custom fields on standard or custom objects, which is, as it advertises, somewhere to store the id from an external system&hellip; but how does this differ from a normal text custom field?


Consider the following scenario

<pre>

// insert one record into the database 
List&lt;CustomObject__c&gt; collection = new List&lt;CustomObject__c&gt;();

collection.add(new CustomObject__c ( Name = 'X' ));

database.upsert(collection, true);

// insert one more record into the database
List&lt;CustomObject__c&gt; collection1 = new List&lt;CustomObject__c&gt;();

collection1.add(new CustomObject__c ( Name = 'X' ));

database.upsert(collection1, true);


</pre>

The outcome of the above is that there are two records in the database with the same name, which isn't terrible, but not necessary (I know, unlikey code block to write, be use your imagination).

So, how does an external id resolve the situation?

<pre>


// insert one record into the database 
List&lt;CustomObject__c&gt; collection = new List&lt;CustomObject__c&gt;();

collection.add(new CustomObject__c ( Name = 'X', External_Id__c = 'Test' ));

database.upsert(collection, CustomObject__c.External_Id__c, true);

// insert one more record into the database
List&lt;CustomObject__c&gt; collection1 = new List&lt;CustomObject__c&gt;();

collection1.add(new CustomObject__c ( Name = 'Y', External_Id__c = 'Test' ));

database.upsert(collection1, CustomObject__c.External_Id__c, true);

</pre>

The outcome of this scenario is 1 record in the database! (hoorah!)

The addtional parameter in the upsert operation is instructing the platform to take notice of the external id that is being provided because this is what will determine the uniqueness of this record. But, what is the NAME of the record at this point? (answers on a postcard).


### Triggers

#### Write the logic somewhere else&hellip;

It is advised with triggers to encapsulate the logic not within the trigger itself, but in another class, and I guess there are a couple of good reasons.


1. Trigger logic can be complex because there are lots of scenario's in which a trigger can fire (before insert, after insert, before update, after update, before delete, after delete, before undelete) and if you want to code against all of these then your class file will soon become complex and unamangeable.


2. The maximum number of records passed to a trigger at any one time is 200, and there is no way of knowing what the full picture looks like, you could be on the first wave of 15 (300 records).  If you implement a static class to handle the trigger logic then you can heap the records and collect the records for further processing (if applicable).


<pre>

trigger CustomObject_Trigger on CustomObject__c (after insert, after update) 
{
	if(Trigger.IsAfter)
	{
		if(Trigger.IsInsert)
		{
			CustomObject_Trigger_Insert_Helper.HandleTrigger(Trigger.New);
		}
		else if(Trigger.IsUpdate)
		{
			CustomObject_Trigger_Update_Helper.HandleTrigger(Trigger.New);
		}
	}
}

public with sharing class CustomObject_Trigger_Insert_Helper
{
	public static void HandleTrigger(List&lt;CustomObject__c&gt; collection)
	{
		// some trigger logic...
	}
}

</pre>

Also, the class that handles the trigger logic has access to the trigger context becasue it is being called in the context of the trigger execution so you could also write the following

<pre>

trigger CustomObject_Trigger on CustomObject__c (after insert, after update) 
{
	CustomObject_Trigger_Helper.HandleTrigger(Trigger.New);
}

public with sharing class CustomObject_Trigger_Helper
{
	public static void HandleTrigger(List&lt;CustomObject__c&gt; collection)
	{
		if(Trigger.IsExecuting)
		{
			if(Trigger.IsAfter)
			{
				if(Trigger.IsInsert)
				{
					CustomObject_Trigger_Insert_Helper.HandleTrigger(Trigger.New);
				}
				else if(Trigger.IsUpdate)
				{
					CustomObject_Trigger_Update_Helper.HandleTrigger(Trigger.New);
				}
			}
		}	
	}
}

</pre>


**Note: This class can be called from any context so be sure to check if it is within the context of a trigger using 'Trigger.IsExecuting'**


#### You better watch out, recursion's about

Trigger logic can sometimes be quite complex, taking into account race conditions and executing contexts, but one significant thing to consider is recursion.

There is a limit in Salesforce1 for a maximum of 5 iterations of a trigger logic before an uncatchable exception is thrown and this is generally caused by the following.

<pre>

List&lt;CustomObject__c&gt; collection = [SELECT Name FROM CustomObject__c WHERE Name LIKE '%foo%'];

for(CustomObject__c item : collection)
{
	// do something with item
	item.Name = item.Name + ' bar';
}

database.upsert(collection, true);


trigger CustomObject_Trigger on CustomObject__c (after update) 
{
	CustomObject_Trigger_Helper.HandleTrigger(Trigger.New);
}

public with sharing class CustomObject_Trigger_Helper
{
	public static void HandleTrigger(List&lt;CustomObject__c&gt; collection)
	{
		if(Trigger.IsExecuting)
		{
			if(Trigger.IsAfter)
			{
				if(Trigger.IsUpdate)
				{
					List&lt;CustomObject__c&gt; collection1 = [SELECT Name FROM CustomObject__c WHERE Name LIKE '%foo%'];
					
					for(CustomObject__c item : collection1)
					{
						item.Name = item.Name + ' bar';
					}	
					
					database.upsert(collection1, true);
				}
			}
		}	
	}
}

</pre>

The 'database.upsert' within the trigger will cause the trigger to execute again, and again, and again until if hits the governor limit.

So, you need to be selective (and sensible) about the logic within the trigger.


### Visualforce - Extensions

When implementing Visualforce pages, the general pattern is to extend/override the standard UI for a custom object and this is knows as implementing an extension.

The benefits of extensions over controllers is the functionality you get for free such as Save() and Cancel() methods, loading of the record without having to write a specific query and access other methods in the ApexPages.StandardController.

Otherwise, all of the above has to be written from scratch when there is literally no need to.


<pre>

&lt;apex:page standardController="CustomObject__c" extensions="CustomObject_Ext"&gt;

	&lt;apex:form&gt;
        
        &lt;apex:pageMessages /&gt;

        &lt;apex:pageBlock&gt;
            
            &lt;apex:pageBlockButtons&gt;
            
                &lt;apex:commandButton action="{!save}" value="Save" /&gt;
                &lt;apex:commandButton action="{!cancel}" value="Cancel" /&gt;
                
            &lt;/apex:pageBlockButtons&gt;
            
            &lt;apex:pageBlockSection columns="2"&gt;
                
                &lt;!-- This will determine that the field is a text field and render an input text box --&gt;
                &lt;apex:inputField value="{!CustomObject.Name}" /&gt;
                
                &lt;apex:inputField value="{!CustomObject.External_Id__c}" /&gt;
                
            &lt;/apex:pageBlockSection&gt;
            
        &lt;/apex:pageBlock&gt;
        
    &lt;/apex:form&gt;

&lt;/apex:page&gt;

public with sharing class CustomObject_Ext
{
	public ApexPages.StandardController StandardController { get; set; }
	public CustomObject__c CustomObject { get; set; }
	
	public CustomObject_Ext(ApexPages.StandardController controller)
	{
		// this is an excellent way of loading extra fields without writing a SOQL query BUT is will fail during a Unit Test, hence the wrapping condition
		if(!Test.isRunning())
		{
			controller.addFields(new List<string> { 'Name', 'External_Id__c' });
		}
	
		StandardController = controller;
		CustomObject = (CustomObject__c)StandardController.getRecord();
	}
}

</pre>

This is all of the code that is required to override the UI for this page becasue of all of the free functionality inherited from the extension.

You can still override methods on the extension

<pre>

public with sharing class CustomObject_Ext
{
	public ApexPages.StandardController StandardController { get; set; }
	public CustomObject__c CustomObject { get; set; }
	
	public CustomObject_Ext(ApexPages.StandardController controller)
	{
		// this is an excellent way of loading extra fields without writing a SOQL query BUT is will fail during a Unit Test, hence the wrapping condition
		if(!Test.isRunning())
		{
			controller.addFields(new List<string> { 'Name', 'External_Id__c' });
		}
	
		StandardController = controller;
		CustomObject = (CustomObject__c)StandardController.getRecord();
	}
	
	public PageReference Save()
	{
		// some additional save logic&hellip;
	
		return StandardController.Save();
	}
	
	public PageReference Cancel()
	{
		// some additional cancel logic&hellip;
	
		return StandardController.Cancel();
	}
}

</pre>

### Visualforce/APEX - Custom Labels

When implementing custom content within Visualforce or APEX (error messages etc.) it is advised to use Custom Labels, and this is because of the Translation Workbench.  The Translation Workbench (if enabled) allows the user of the Org or ISV to translate and label into any supported language meaning there is no need to change code or layouts for different languages.


<pre>

&lt;apex:page standardController="CustomObject__c" extensions="CustomObject_Ext"&gt;

	&lt;apex:form&gt;
        
        &lt;apex:pageMessages /&gt;

        &lt;apex:pageBlock&gt;
            
            &lt;apex:pageBlockButtons&gt;
            
                &lt;apex:commandButton action="{!save}" value="Save" /&gt;
                &lt;apex:commandButton action="{!cancel}" value="Cancel" /&gt;
                
            &lt;/apex:pageBlockButtons&gt;
            
            &lt;apex:pageBlockSection columns="2" title="{!$Label.CustomObject_Information_Title}"&gt;
                
                &lt;!-- This will determine that the field is a text field and render an input text box --&gt;
                &lt;apex:inputField value="{!CustomObject.Name}" /&gt;
                
                &lt;apex:inputField value="{!CustomObject.External_Id__c}" /&gt;
                
            &lt;/apex:pageBlockSection&gt;
            
        &lt;/apex:pageBlock&gt;
        
    &lt;/apex:form&gt;

&lt;/apex:page&gt;

</pre>

Notice the pageBlockSection title attribute '{!$Label.CustomObject_Information_Title}'; this is loading the content from the Custom Label and the platform will determine the language of the logged in user and render the most appropriate translation of that label.  If there is no support for their language then it will load the Org default language version.


### Permission Sets

The Salesforce1 platform is constantly evolving, but when it was first launched the only concept of access control was done through Profiles, which is OK but a profile is 1..1 to a user so the level of control was quite low.

Now, the platform has Permission sets which are 1..* to users so you can assign multiple sets to any user and have granular control of permissions.  

When using permission sets, make sure you are precise and beware of 'View All' and 'Modify All' on Object Settings.

Within Salesforce1 both standard and custom objects are either private or read/write; private means they can only be managed by the owner of the record OR by their management if they are configured within a hierarchy role configuration.

#### View All
View All override that statement and anyone with the View All permission for that object can view every record whether they own it or not.

#### Modify All
Modify All also override that statement and anyone with the Modify All permission for that object can view, edit, delete every record and every field whether they own it or not.


### Managed Packages

The most difficult and time consuming topic to cover is managed packages, however there are a few topics that should be considered when developing a package that is intended to be available in production Orgs.

#### Namespace

When creating a managed package, you must first select and create a namespace, this is what is used to make all metadata unique when multiple managed packages are installed in an Org.  The problem consideration is that when you configure a namespace, the platform appends that namespace to every custom object and every custom field meaning your query that looked like

<pre>

List&lt;CustomObject__c&gt; collection = [SELECT Name, Extenal_Id__c FROM CustomObject__c WHERE Id <> null];

for(CustomObject__c item : collection)
{
	system.debug(item.External_Id__c);
}

</pre>


With namespace 'nsp001'becomes

<pre>

List&lt;nsp001__CustomObject__c&gt; collection = [SELECT Name, nsp001__Extenal_Id__c FROM nsp001__CustomObject__c WHERE Id <> null];

for(nsp001__CustomObject__c item : collection)
{
	system.debug(item.nsp001__External_Id__c);
}

</pre>

General advice is to start developing with a namespace immediately because retrofitting a namespace of 300 APEX classes and 50 Visualforce pages is very time consuming in packages with 50+ custom objects and 500+ custom fields

#### Upgrading Components
There are several components within a managed package that cannot be upgraded once deployed into an Org, and this is because the Salesforce view is that the customer owns the data and configuration of the Org and they can customise everything, including Custom Objects, Custom Fields, Page Layout etc. even within a managed package.

So, to stop the overriding of customisations some components will not upgrade, these include

1. Page Layouts
2. Reports
3. Dashboard

There are some special considerations and one is Global APEX Classes; global classes can be added to i.e. a new property or method but a global property or global method can never be removed once packaged in a managed package, so be very considered when changing the class visibility from public to global.

Also, global classes can be accessed by any package installed in an org, so if you do not want another ISV to call that method within that class, do not make it global.

#### Removing Components

Workflow Rules

Field Updates

Visualforce & APEX Classes





