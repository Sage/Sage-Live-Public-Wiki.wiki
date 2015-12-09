### Overview

 The dimensions API covers the integration of the Sage Live Dimension and Tag custom objects.  The API also covers the creation of Accounts, Contacts and Products.

### Methods & Examples

<table>
  <thead>
    <tr>
      <th colspan="3">GetDimensions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>The dimensions can be filtered by populating either the ID, Name or UID in the Reference. No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Dimension_1_0">Sage_API_Dimension_1_0</a>&gt;</td>
      <td>The output will return the matching dimensions.</td>
    </tr>
  </tbody>
</table>

The following example will query the dimensions in Sage Live based in the input criteria.

<pre>

List&lt;s2cor.Sage_API_Reference_1_0&gt; references = new List&lt;s2cor.Sage_API_Reference_1_0&gt;();
references.add(new s2cor.Sage_API_Reference_1_0(null, 'Employees', null));
        
List&lt;s2cor.Sage_API_Dimension_1_0&gt; dimensions = s2cor.Sage_API_Dimension_Helper_1_0.GetDimensions(references);
        
for(s2cor.Sage_API_Dimension_1_0 dimension : dimensions)
{
    system.debug('Dimension Name: ' + dimension.Reference.Name);
}

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">GetTags</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>The tags can be filtered by populating either the ID, Name or UID in the Reference. No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <tdThe journals can be filtered by dimensions by populating either the ID, Name or UID in the Reference. No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Tag_1_0">Sage_API_Tag_1_0</a>&gt;</td>
      <td>The output will return the matching tags.</td>
    </tr>
  </tbody>
</table>

The following example will query the tags in Sage Live based in the input criteria for tags or dimensions.

<pre>

List&lt;s2cor.Sage_API_Reference_1_0&gt; references = new List&lt;s2cor.Sage_API_Reference_1_0&gt;();
references.add(new s2cor.Sage_API_Reference_1_0(null, 'Employees', null));
        
List&lt;s2cor.Sage_API_Tag_1_0&gt; tags = s2cor.Sage_API_Dimension_Helper_1_0.GetTags(new List&lt;s2cor.Sage_API_Reference_1_0&gt;(), references);
        
for(s2cor.Sage_API_Tag_1_0 tag : tags)
{
    system.debug('Tag Name: ' + tag.Reference.Name);
}
</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">ProcessDimensions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td><a href="Sage_API_Dimension_Request_1_0">Sage_API_Dimension_Request_1_0</a></td>
      <td>The dimensions passed to the API will be processed and either created or updated depending on if they exist.</td>
    </tr>
    <tr>
      <td>output</td>
      <td><a href="Sage_API_Dimension_Response_1_0">Sage_API_Dimension_Response_1_0</a></td>
      <td>The output will provide the user with the created/updated dimensions and a list of error messages if any occured.</td>
    </tr>
  </tbody>
</table>

The following example will process the supplied dimensions, and either create or update the record depending on its existence. 

<pre>

s2cor.Sage_API_Dimension_Request_1_0 dimensionRequest = new s2cor.Sage_API_Dimension_Request_1_0();
dimensionRequest.Config.ErrorHandling = s2cor.Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
        
s2cor.Sage_API_Dimension_1_0 employeeDimension = new s2cor.Sage_API_Dimension_1_0();
employeeDimension.Reference = new s2cor.Sage_API_Reference_1_0(null, 'Employee', null);
employeeDimension.IsPublic = true;
employeeDimension.IsUniversal = true;
employeeDimension.ShowInLookups = true;
dimensionRequest.Items.add(employeeDimension);
        
s2cor.Sage_API_Dimension_Response_1_0 dimensionResponse = s2cor.Sage_API_Dimension_Helper_1_0.ProcessDimensions(dimensionRequest);
        
for(s2cor.Sage_API_Dimension_1_0 dimension : dimensionResponse.Items)
{
    system.debug('Dimension Name: ' + dimension.Reference.Name);
}

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">ProcessTags</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td><a href="Sage_API_Tag_Request_1_0">Sage_API_Tag_Request_1_0</a></td>
      <td>The tags passed to the API will be processed and either created or updated depending on if they exist.</td>
    </tr>
    <tr>
      <td>output</td>
      <td><a href="Sage_API_Tag_Response_1_0">Sage_API_Tag_Response_1_0</a></td>
      <td>The output will provide the user with the created/updated tags and a list of error messages if any occured.</td>
    </tr>
  </tbody>
</table>

The following example will process the supplied tags, and either create or update the record depending on its existence.

<pre>

s2cor.Sage_API_Tag_Request_1_0 tagRequest = new s2cor.Sage_API_Tag_Request_1_0();
tagRequest.Config.ErrorHandling = s2cor.Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
        
s2cor.Sage_API_Tag_1_0 employeeTag = new s2cor.Sage_API_Tag_1_0();
employeeTag.Reference = new s2cor.Sage_API_Reference_1_0(null, 'Albert Sampietro', null);
employeeTag.Dimension = new s2cor.Sage_API_Reference_1_0(null, 'Employee', null);
employeeTag.Active = true;
tagRequest.Items.add(employeeTag);
        
s2cor.Sage_API_Tag_Response_1_0 tagResponse = s2cor.Sage_API_Dimension_Helper_1_0.ProcessTags(tagRequest);
        
for(s2cor.Sage_API_Tag_1_0 tag : tagResponse.Items)
{
    system.debug('Tag Name: ' + tag.Reference.Name);
}

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">ProcessAccounts</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td><a href="Sage_API_CRM_Request_1_0">Sage_API_CRM_Request_1_0</a></td>
      <td>The accounts passed to the API will be processed and either created or updated depending on if they exist.</td>
    </tr>
    <tr>
      <td>output</td>
      <td><a href="Sage_API_CRM_Response_1_0">Sage_API_CRM_Response_1_0</a></td>
      <td>The output will provide the user with the created/updated accounts and a list of error messages if any occured.</td>
    </tr>
  </tbody>
</table>

The following example will process the supplied accounts, and either create or update the record depending on its existence.

<pre>

string accountNameAndUID = 'Amazon';
        
Sage_API_CRM_Request_1_0 request = new Sage_API_CRM_Request_1_0();
request.Config.ErrorHandling = Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
        
Sage_API_Account_1_0 amazonAccount = new Sage_API_Account_1_0();
amazonAccount.Reference = new Sage_API_Reference_1_0(null, accountNameAndUID, accountNameAndUID);
request.Accounts.add(amazonAccount);
        
Sage_API_CRM_Response_1_0 response = Sage_API_Dimension_Helper_1_0.ProcessAccounts(request);
        
for(Sage_API_Account_1_0 account : response.Accounts)
{
    system.debug('Account Name: ' + account.Reference.Name);
}

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">ProcessContacts</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td><a href="Sage_API_CRM_Request_1_0">Sage_API_CRM_Request_1_0</a></td>
      <td>The contacts passed to the API will be processed and either created or updated depending on if they exist.</td>
    </tr>
    <tr>
      <td>output</td>
      <td><a href="Sage_API_CRM_Response_1_0">Sage_API_CRM_Response_1_0</a></td>
      <td>The output will provide the user with the created/updated contacts and a list of error messages if any occured.</td>
    </tr>
  </tbody>
</table>

The following example will process the supplied contacts, and either create or update the record depending on its existence.

<pre>

string contactName = 'Albert Sampietro';
string contactUID = 'AlbertSampietro';
        
Sage_API_CRM_Request_1_0 request = new Sage_API_CRM_Request_1_0();
request.Config.ErrorHandling = Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
        
Sage_API_Contact_1_0 albertContact = new Sage_API_Contact_1_0();
albertContact.Reference = new Sage_API_Reference_1_0(null, contactName, contactUID);
request.Contacts.add(albertContact);
        
Sage_API_CRM_Response_1_0 response = Sage_API_Dimension_Helper_1_0.ProcessContacts(request);
        
for(Sage_API_Contact_1_0 contact : response.Contacts)
{
    system.debug('Contact Name: ' + contact.Reference.Name);
}

</pre>

<table>
  <thead>
    <tr>
      <th colspan="3">ProcessProducts</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td><a href="Sage_API_CRM_Request_1_0">Sage_API_CRM_Request_1_0</a></td>
      <td>The productspassed to the API will be processed and either created or updated depending on if they exist.</td>
    </tr>
    <tr>
      <td>output</td>
      <td><a href="Sage_API_CRM_Response_1_0">Sage_API_CRM_Response_1_0</a></td>
      <td>The output will provide the user with the created/updated products and a list of error messages if any occured.</td>
    </tr>
  </tbody>
</table>

The following example will process the supplied products, and either create or update the record depending on its existence.

<pre>

string productNameAndUID = 'Monkey Wrench';
        
Sage_API_CRM_Request_1_0 request = new Sage_API_CRM_Request_1_0();
request.Config.ErrorHandling = Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
        
Sage_API_Product_1_0 wrenchProduct = new Sage_API_Product_1_0();
wrenchProduct.Reference = new Sage_API_Reference_1_0(null, null, productNameAndUID);
request.Products.add(wrenchProduct);
        
Sage_API_CRM_Response_1_0 response = Sage_API_Dimension_Helper_1_0.ProcessProducts(request);
        
for(Sage_API_Product_1_0 product : response.Products)
{
    system.debug('Product Name: ' + product.Reference.Name);
}

</pre>