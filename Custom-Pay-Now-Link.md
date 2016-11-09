# How to Create a Custom Pay Now Link

Sage Live has a core concept of 'Add-ons' where a developer can implement a set of Global base classes and then register with add-on into the system.  The add-ons are available in the Sage Live app under the Configuration --> Sage Add-ons option.

![Sage Add-ons](https://github.com/Sage/Sage-Live-Public-Wiki/blob/master/Add-ons.png)

* s2cor__Sage_ACC_Feed_Broker__c 
This is the add-on sObject, this stores all of the relevant data about the add-on, one of which is the Status.  Status has two possible values which are 'Installed' (Installed but not setup and ready to use) and 'Ready' (Installed and setup ready to use).
* s2cor__Sage_ACC_Feed__c
This is an instance of an add-on, in this scenario if the user has multiple Merchant accounts, then they would setup a 'Feed' for each account and then the user clicking the 'Pay Now' link will be redirected to separate URLs based on that configuration.

When creating an add-on, you must create an APEX Class that extends 's2cor.Sage_COR_Base_Addon_3_0'; this contains  all of the add-on logic, with abstract and virtual methods to implement or override where necessary.

The Pay Now add-on is relatively simple, as it requires the following:

* An APEX Class that extends 's2cor.Sage_COR_Base_Addon_3_0'
* A Visualforce page that acts to collect configuration from the user for the add-on (s2cor__Sage_ACC_Feed_Broker__c).  Configuration is stored as JSON in a field named s2cor__Configuration__c.
* A Visualforce page that acts to collect configuration from the user for a feed, which is an instance of the add-on itself (s2cor__Sage_ACC_Feed__c). Configuration is stored as JSON in a field named s2cor__Configuration__c.

This article will guide through the creation of the add-on and both configuration pages (there is a download with an example at the bottom)

### Create the APEX Class

From your editor of choice, create a new APEX Class called 'Custom_Payment_Provider_Addon' and once in that class change the definition of the class to the following:

`public with sharing class Custom_Payment_Provider_Addon extends Sage_COR_Base_Addon_3_0 implements Sage_ACC_IPayments`

### Override the Important Methods

Once you have your class defined, there is a requirement to override at least 3 basic methods:

* getType (Available types are: Journals, Payments)
`public override String getType()
    {
        return 'Payments';
    }`
* getName (This is what will appear in the Sage Add-ons list)
`public override String getName()
    {
        return 'Custom Payment Provider';
    }`
* getDescription (This is what will be displayed as the description for the Sage add-on)
`public override String getDescription()
    {
        return 'This is a custom Pay Now link add-on for Sage Live';
    }`
* getPaymentUrl (this is the important method, where you will generate your payment link)
`public string getPaymentUrl(Id feedId, Map<string, object> values)
    {
        return 'http://www.google.com/?id=' + values.get('Id');
    }`

As you can see, the code uses 1 property from the 'values' collection, which is the ID of the Transaction record, but the following properties are available also:

* Id
* Reference
* Amount
* Currency
* Description
* CustomerName
* CustomerEMail
* BillingSurname
* BillingFirstnames
* BillingAddress1
* BillingCity
* BillingPostCode
* BillingCountry
* BillingPhone
* DeliveryFirstnames
* DeliverySurname
* DeliveryAddress1
* DeliveryCity
* DeliveryPostCode
* DeliveryCountry
* DeliveryPhone

And in some cases where applicable:

* TaxAmount

This data should be sufficient to generate the Pay Now Link, however, if this is not then the original record can be queried using the Id to pull any additional data required.  The sObject for the originating record is 's2cor__Sage_INV_Trade_Document__c'

### Sage Add-on Configuration Visualforce page

The Visualforce page for add-on configuration allows the Sage Live user to configure the add-on where necessary.  If there is no configuration required at the add-on level then this step can be skipped.

From your editor of choice, create a new Visualforce page called 'Custom_Payment_Provider_Addon_Config'.

The Visualforce page will use an Extension Controller (a controller that extends an sObject) so that there is no need to write all of the controller logic such as Cancel and benefit from the handling of Ids for loading of data etc.

From your editor of choice, create a new APEX Class called 'Custom_Payment_Provider_Addon_Config_Ext' and once in that class change the definition of the class to the following:

<pre>
public with sharing class Custom_Payment_Provider_Addon_Config_Ext 
{
	public ApexPages.StandardController StandardController { get; set; }
    public Sage_COR_Base_Addon_3_0 Addon { get; set; }
    public Map<string, string> Config { get; set; }

    public Custom_Payment_Provider_Addon_Config_Ext(ApexPages.StandardController controller)
    {
        StandardController = controller;

        Addon = new Custom_Payment_Provider_Addon();
        
        if(!string.isEmpty(Addon.Broker.Configuration__c))
        {
            Config = (Map<string, string>)JSON.deserializeUntyped(Addon.Broker.Configuration__c);
        }
        else
        {
            Config = new Map<string, string>();
        }
    }

    public PageReference Save()
    {
        // get any UI from screen and add to config i.e. Referrral URLs for Payment Link...
        // Config.put('referral', 'UI-data');
        
        Addon.Broker.Configuration__c = JSON.serialize(Config);

        database.upsert(Addon.Broker);
        
        // only needs to be done the first time... 
        Addon.MakeAddonReady();

        return Page.Sage_ACC_Settings_Home_Feeds;
    }
}
</pre>

The code above loads the data from the database where the data already exists, otherwise instantiates the required objects for the page.  

The Save() method Serializes the Map that stores the configuration and upserts the data into the s2cor__Sage_ACC_Feed_Broker__c table and finally, it sets the add-on to be 'Ready'.

Now there is a controller, the Visualforce page can be wired up, change the definition of the 'apex:page' to be the following:

`<apex:page standardController="Sage_ACC_Feed_Broker__c" extensions="Custom_Payment_Provider_Addon_Config_Ext">`

The content of the page is really dependant on the required configuration, the markup below will outline the basic components such as buttons, but input fields will need to be added as appropriate.

<pre>
&lt;apex:page standardController="Sage_ACC_Feed_Broker__c" extensions="Custom_Payment_Provider_Addon_Config_Ext"&gt;
    
    &lt;apex:form &gt;
    	
        &lt;apex:pageBlock &gt;
        
            &lt;apex:pageBlockButtons &gt;
            	&lt;apex:commandButton action="{!save}" value="Save"/&gt;
                &lt;apex:commandButton action="{!cancel}" value="Cancel"/&gt;
            &lt;/apex:pageBlockButtons&gt;
            
            &lt;apex:pageBlockSection &gt;
            
                &lt;!-- UI --&gt;
            
            &lt;/apex:pageBlockSection&gt;
        
        &lt;/apex:pageBlock&gt;
    
    &lt;/apex:form&gt;
    
&lt;/apex:page&gt;
</pre>


### Sage Feed Configuration Visualforce page

The Visualforce page for feed configuration allows the Sage Live user to configure the feed where necessary.

From your editor of choice, create a new Visualforce page called 'Custom_Payment_Provider_Feed_Config'.

The Visualforce page will use an Extension Controller (a controller that extends an sObject) so that there is no need to write all of the controller logic such as Cancel and benefit from the handling of Ids for loading of data etc.

From your editor of choice, create a new APEX Class called 'Custom_Payment_Provider_Feed_Config_Ext' and once in that class change the definition of the class to the following:

<pre>
public with sharing class Custom_Payment_Provider_Feed_Config_Ext 
{
	public ApexPages.StandardController StandardController { get; set; }
    public Sage_COR_Base_Addon_3_0 Addon { get; set; }
    public Sage_ACC_Feed__c Feed { get; set; }
    public Map<string, string> Config { get; set; }

    public Custom_Payment_Provider_Feed_Config_Ext(ApexPages.StandardController controller)
    {
        StandardController = controller;

        Feed = (Sage_ACC_Feed__c)controller.getRecord();
        
        Addon = new Custom_Payment_Provider_Addon();
        
        if(!string.isEmpty(Feed.Configuration__c))
        {
            Config = (Map<string, string>)JSON.deserializeUntyped(Feed.Configuration__c);
        }
        else
        {
            Config = new Map<string, string>();
        }
    }

    public PageReference Save()
    {
        // get any UI from screen and add to config i.e. Merchant ID
        // Config.put('merchant-id', '123456789');
        
        if(!Config.containsKey('PaymentImplementationClassName'))
        {
        	Config.put('PaymentImplementationClassName', Addon.getClassName());
        }
        
        if(Feed.Feed_Broker__c == null)
        {
            Feed.Feed_Broker__c = Addon.Broker.Id;
        }
        
        Feed.Configuration__c = JSON.serialize(Config);
        
        database.upsert(Feed);
        
        return Page.Sage_ACC_Settings_Home_Feeds;
    }
}
</pre>

The code above loads the data from the database where the data already exists, otherwise instantiates the required objects for the page.  

The Save() method Serializes the Map that stores the configuration and upserts the data into the s2cor__Sage_ACC_Feed__c table.

Note: The code sets a config property named 'PaymentImplementationClassName'; this is required as it is used to instantiate an instance of the add-on so the 'getPaymentUrl' method can be invoked.

Now there is a controller, the Visualforce page can be wired up, change the definition of the 'apex:page' to be the following:

`<apex:page standardController="Sage_ACC_Feed__c" extensions="Custom_Payment_Provider_Feed_Config_Ext">`

The content of the page is really dependant on the required configuration, the markup below will outline the basic components such as buttons, but input fields will need to be added as appropriate.

<pre>
&lt;apex:page standardController="Sage_ACC_Feed__c" extensions="Custom_Payment_Provider_Feed_Config_Ext"&gt;
    
    &lt;apex:form &gt;
    	
        &lt;apex:pageBlock &gt;
        
            &lt;apex:pageBlockButtons &gt;
            	&lt;apex:commandButton action="{!save}" value="Save"/&gt;
                &lt;apex:commandButton action="{!cancel}" value="Cancel"/&gt;
            &lt;/apex:pageBlockButtons&gt;
            
            &lt;apex:pageBlockSection &gt;
            
                &lt;!-- UI --&gt;
                &lt;apex:inputText value="{!Feed.Name}" /&gt;
            
            &lt;/apex:pageBlockSection&gt;
        
        &lt;/apex:pageBlock&gt;
    
    &lt;/apex:form&gt;
    
&lt;/apex:page&gt;
</pre>

### Configure the Add-on

Now both configuration page are in place, the add-on must be updated to allow the user to navigate to those pages.

The following overrides are required:

* getConfigurationURL (this sets the URL for the add-on configuration page)
`public override String getConfigurationURL()
    {
        PageReference pr = Page.Custom_Payment_Provider_Addon_Config;
        return pr.getUrl();
    }`
* getFeedConfigurationUrl (this sets the URL for the Feed configuration page, when creating a Feed)
`public override string getFeedConfigurationUrl()
    {
        PageReference pr = Page.Custom_Payment_Provider_Feed_Config;
        return pr.getUrl();
    }`
* getFeedConfigurationURL(s2cor.Sage_ACC_IFeed feed) (this sets the URL for the Feed configuration page, when updating a Feed)
`public override String getFeedConfigurationURL(Sage_ACC_IFeed feed)
    {
        PageReference pr = Page.Custom_Payment_Provider_Feed_Config;
        return pr.getUrl() + '?id=' + feed.getFeedId();
    }`

### Create a Feed

From the Sage Live instance, click on the 'Configuration' tab and select 'Feed Settings'.  Select the add-on that is registered from the filter next to the title and once the page refreshes click 'New Feed'; this will redirect to the configuration page created above.

Set the 'Name' field (**make sure this makes sense as this name will appear on the Sales Invoice PDF**) then click 'Save' and the new Feed will be created.

### Configuring the Transaction Type

From the Sage Live instance, click on the App Launcher and find the tab named 'Transaction Types'; select the type you want to configure i.e. Sales Invoice and then navigate to the section named 'Defaults'.

From here, Edit the 'Pay Now Provider' field and select the newly create Feed then Save.

### Testing

From the Sage Live instance, navigate to 'Sales' and create a new Sales Invoice, once the Sales Invoice is Posted to the General Ledger, the Preview PDF button will generate the PDF that will be sent to the customer and the Pay Now link will be embedded in the PDF.

Note: The exact URL generated from the 'getPaymentURL' code in the add-on will be embedded in this PDF, so make sure it is correct.

### Example Code

[Example Code for Pay Now Sage Add-on](https://github.com/Sage/Sage-Live-Public-Wiki/blob/master/Pay%20Now%20Code.zip)



