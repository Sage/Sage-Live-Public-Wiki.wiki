### Overview

The CRM Response contains the respective items that were sent within the request, but they contain either the populated created/updated object or any error messages that may have occurred.

### Properties

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th>Accessibility</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Accounts</td>
      <td>List&lt;<a href="Sage_API_Account_1_0">Sage_API_Account_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ErrorAccounts</td>
      <td>List&lt;<a href="Sage_API_Account_1_0">Sage_API_Account_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Products</td>
      <td>List&lt;<a href="Sage_API_Product_1_0">Sage_API_Product_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ErrorProducts</td>
      <td>List&lt;<a href="Sage_API_Product_1_0">Sage_API_Product_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Contacts</td>
      <td>List&lt;<a href="Sage_API_Contact_1_0">Sage_API_Contact_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ErrorContacts</td>
      <td>List&lt;<a href="Sage_API_Contact_1_0">Sage_API_Contact_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_CRM_Request_1_0 request = new Sage_API_CRM_Request_1_0();
request.Config.ErrorHandling = Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
        
Sage_API_Account_1_0 account = new Sage_API_Account_1_0();
account.Reference = new Sage_API_Reference_1_0(null, 'Amazon', 'Amazon');
request.Accounts.add(account);
        
Sage_API_CRM_Response_1_0 response = Sage_API_Dimension_Helper_1_0.ProcessAccounts(request);
for(Sage_API_Account_1_0 accountItem : response.Accounts)
{
}

for(Sage_API_Account_1_0 accountItem : response.ErrorAccounts)
{
}
</pre>