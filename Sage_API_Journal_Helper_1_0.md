### Overview

The Journal Helper is the main entry point into the Journal API.  The API retrieves and processes Journal Types, Journal Instances and Journal Items either in bulk or individually.  

### Methods & Examples

<table>
  <thead>
    <tr>
      <th colspan="3">GetJournalTypes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>The journal types can be filtered by populating either the ID, Name or UID in the Reference.  No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Journal_Definition_1_0">Sage_API_Journal_Definition_1_0</a>&gt;</td>
      <td>The output will return the Journal Types and the required dimensions for both the header and the items</td>
    </tr>
  </tbody>
</table>

The following examples will retrieve the journal type definition of the 'Sales' journal type and collates the required dimensions for both the header and the items.

<pre>
List&lt;s2cor.Sage_API_Reference_1_0&gt; references = new List&lt;s2cor.Sage_API_Reference_1_0&gt;();

references.add(new s2cor.Sage_API_Reference_1_0(null, 'Sales', null));

List&lt;s2cor.Sage_API_Journal_Definition_1_0&gt; journalDefinitions = s2cor.Sage_API_Journal_Helper_1_0.GetJournalTypes(references);

List&lt;Sage_API_Dimension_1_0&gt; headerDimensions = new List&lt;Sage_API_Dimension_1_0&gt;();
List&lt;Sage_API_Dimension_1_0&gt; itemDimensions = new List&lt;Sage_API_Dimension_1_0&gt;();

for(Sage_API_Journal_Definition_1_0 journalDefinition : journalDefinitions)
{
    for(Sage_API_Journal_Definition_Item_1_0 journalDefinitionItem : journalDefinition.Items)
    {
        if(journalDefinition.Type == Sage_API_Enums_JournalDefinitionType_1_0.Header)
        {
            headerDimensions = journalDefinitionItem.Dimensions;
        }
        else if(journalDefinition.Type == Sage_API_Enums_JournalDefinitionType_1_0.Item)
        {
            itemDimensions = journalDefinitionItem.Dimensions;
        }
    }   
}

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">GetJournals</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>The journals can be filtered by populating either the ID, Name or UID in the Reference.  No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Journal_1_0">Sage_API_Journal_1_0</a>&gt;</td>
      <td>The output will return the matching journal instances with the journal items.</td>
    </tr>
  </tbody>
</table>

The following examples will retrieve the journal instances where the name matches 'John Smith July Expenses 2015'.

<pre>

List&lt;s2cor.Sage_API_Reference_1_0&gt; references = new List&lt;s2cor.Sage_API_Reference_1_0&gt;();

references.add(new s2cor.Sage_API_Reference_1_0(null, 'John Smith July Expenses 2015', null));

List&lt;s2cor.Sage_API_Journal_1_0&gt; journals = s2cor.Sage_API_Journal_Helper_1_0.GetJournals(references);

for(Sage_API_Journal_1_0 journal : journals)
{
    decimal totalAmount = journal.TotalAmount;
    decimal itemAmount = 0;
    
    for(Sage_API_Journal_Item_1_0 journalItem : journal.Items)
    {
        itemAmount += journalItem.Amount;
    }
    
    system.assertEquals(totalAmount, itemAmount);
}

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">ProcessJournals</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Journal_Request_1_0">Sage_API_Journal_Request_1_0</a>&gt;</td>
      <td>The journals passed to the API will be processed and either created or updated depending on if they exist and if they have already been posted.  Updates to both the journal instances and journal items can be achieved from the ProcessJournals method.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Journal_Response_1_0">Sage_API_Journal_Response_1_0</a>&gt;</td>
      <td>The output will provide the user with the created/updated journal instances and a list of error messages if any occured.</td>
    </tr>
  </tbody>
</table>

<pre>

s2cor.Sage_API_Journal_Request_1_0 request = new s2cor.Sage_API_Journal_Request_1_0();

// If CreateTags is set to True, Tags on dimensions that allow dynamic creation will be created if they do not exist.

request.Config.CreateTags = true;

s2cor.Sage_API_Journal_1_0 journal = new s2cor.Sage_API_Journal_1_0();
journal.Reference = new s2cor.Sage_API_Reference_1_0(null, 'KIMBLEINV-00000001', 'KIMBLEINV-00000001');
journal.JournalType = new s2cor.Sage_API_Reference_1_0(null, 'Sales', null);
journal.JournalDate = System.Today();
journal.JournalCurrency = new s2cor.Sage_API_Reference_1_0(null, 'US Dollar', null);

// If no company is supplied, the logged in user's currently selected company will be used

journal.JournalCompany = new s2cor.Sage_API_Reference_1_0(null, 'Jewel Marketing', null);

// Associating a tag on the 'Customer' Dimension called 'University of Arizona' to the Journal Header

s2cor.Sage_API_Tag_1_0 journalCustomerTag = new s2cor.Sage_API_Tag_1_0();
journalCustomerTag.Dimension = new s2cor.Sage_API_Reference_1_0(null, 'Customer', null);
journalCustomerTag.Reference = new s2cor.Sage_API_Reference_1_0(null, 'University of Arizona', null);
journal.tags.add(journalCustomerTag);

// Associating a tag on the 'Engagement' Dimension called 'Sampietro Associates' to the Journal Header

s2cor.Sage_API_Tag_1_0 journalEngagementTag = new s2cor.Sage_API_Tag_1_0();
journalEngagementTag.Dimension = new s2cor.Sage_API_Reference_1_0(null, 'Engagement', null);
journalEngagementTag.Reference = new s2cor.Sage_API_Reference_1_0(null, 'Sampietro Associates', null);
journal.tags.add(journalEngagementTag);

// Create a Journal Item

s2cor.Sage_API_Journal_Item_1_0 item = new s2cor.Sage_API_Journal_Item_1_0();
item.Reference.UID = journal.Reference.UID + '_I0001';
item.Amount = 200;
item.Type = '';

// Associating a tag on the 'Sales Invoices' Dimension called 'Taxable Goods' to the Journal Item

s2cor.Sage_API_Tag_1_0 journalItemTaxableTag = new s2cor.Sage_API_Tag_1_0();
journalItemTaxableTag.Dimension = new s2cor.Sage_API_Reference_1_0(null, 'Sales Invoices', null);
journalItemTaxableTag.Reference = new s2cor.Sage_API_Reference_1_0(null, 'Taxable Goods', null);
item.tags.add(journalItemTaxableTag);

// Add the journal item to the journal header

journal.items.Add(item);

// Create another Journal Item

s2cor.Sage_API_Journal_Item_1_0 item1 = new s2cor.Sage_API_Journal_Item_1_0();
item1.Reference.UID = journal.Reference.UID + '_I0002';
item1.Amount = 1000;
item1.Type = '';


// Associating a tag on the 'Sales Invoices' Dimension called 'Services' to the Journal Item

s2cor.Sage_API_Tag_1_0 journalItemServicesTag = new s2cor.Sage_API_Tag_1_0();
journalItemServicesTag.Dimension = new s2cor.Sage_API_Reference_1_0(null, 'Sales Invoices', null);
journalItemServicesTag.Reference = new s2cor.Sage_API_Reference_1_0(null, 'Services', null);

item1.tags.add(journalItemServicesTag);

// Add the journal item to the journal header

journal.items.Add(item1);

// Add the journal header to the journal request

request.items.Add(journal);

// Call the API with the newly formed request to create the Journal Instance

List&lt;s2cor.Sage_API_Journal_Response_1_0&gt; responses = s2cor.Sage_API_Journal_Helper_1_0.ProcessJournals(new List&lt;s2cor.Sage_API_Journal_Request_1_0&gt; { request });    

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">ProcessJournalItems</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Journal_Request_1_0">Sage_API_Journal_Request_1_0</a>&gt;</td>
      <td>The journal items passed to the API will be processed and either created or updated depending on if they exist and if they have already been posted.  Updates to both the journal instances and journal items can be achieved from the ProcessJournalItems method.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Journal_Response_1_0">Sage_API_Journal_Response_1_0</a>&gt;</td>
      <td>The output will provide the user with the created/updated journal items and a list of error messages if any occured.</td>
    </tr>
  </tbody>
</table>

<span id="postjournals" />
<table>
  <thead>
    <tr>
      <th colspan="3">PostJournals</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>To post journal instances, a list of references must be provided containing either the ID, Name or UID.</td>
    </tr>
<tr>
      <td>input</td>
      <td>boolean</td>
      <td>If you want to post journals in batch mode, set this flag to true.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Journal_Post_Response_1_0">Sage_API_Journal_Post_Response_1_0</a>&gt;</td>
      <td>The output will return whether each posting was successful or not and can be determined by the Successful boolean.</td>
    </tr>
  </tbody>
</table>

The following example will post the journal instance where the name matches 'John Smith July Expenses 2015'.

<pre>

List&lt;s2cor.Sage_API_Reference_1_0&gt; references = new List&lt;s2cor.Sage_API_Reference_1_0&gt;();

references.add(new s2cor.Sage_API_Reference_1_0(null, 'John Smith July Expenses 2015', null));

List&lt;s2cor.Sage_API_Journal_Post_Response_1_0&gt; responses = s2cor.Sage_API_Journal_Helper_1_0.PostJournals(references);

for(Sage_API_Journal_Post_Response_1_0 response : responses)
{
    if(response.Successful)
    {
        
    }
}

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">UnpostJournals</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>To unpost journal instances, a list of references must be provided containing either the ID, Name or UID.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Journal_Post_Response_1_0">Sage_API_Journal_Post_Response_1_0</a>&gt;</td>
      <td>The output will return whether each unposting was successful or not and can be determined by the Successful boolean.</td>
    </tr>
  </tbody>
</table>

The following example will unpost the journal instance where the name matches 'John Smith July Expenses 2015'.

<pre>

List&lt;s2cor.Sage_API_Reference_1_0&gt; references = new List&lt;s2cor.Sage_API_Reference_1_0&gt;();

references.add(new s2cor.Sage_API_Reference_1_0(null, 'John Smith July Expenses 2015', null));

List&lt;s2cor.Sage_API_Journal_Post_Response_1_0&gt; responses = s2cor.Sage_API_Journal_Helper_1_0.UnpostJournals(references);

for(Sage_API_Journal_Post_Response_1_0 response : responses)
{
    if(response.Successful)
    {
        
    }
}

</pre>