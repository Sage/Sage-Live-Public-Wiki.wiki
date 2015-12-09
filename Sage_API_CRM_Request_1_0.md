### Overview

The CRM Request class defines the CRM objects that are currently supported by the API which are:
* Account
* Product2
* Contact

The Request contains a list of each type of sObject, and the API must be called separately to process each particular object i.e. ProcessAccounts() and ProcessProducts() separately.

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
      <td>Config</td>
      <td><a href="Sage_API_CRM_Request_Config_1_0">Sage_API_CRM_Request_Config_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Accounts</td>
      <td>List&lt;<a href="Sage_API_Account_1_0">Sage_API_Account_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Contacts</td>
      <td>List&lt;<a href="Sage_API_Contact_1_0">Sage_API_Contact_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Products</td>
      <td>List&lt;<a href="Sage_API_Product_1_0">Sage_API_Product_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_CRM_Request_1_0 request = new Sage_API_CRM_Request_1_0();
request.Config.ErrorHandling = Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
</pre>