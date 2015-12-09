### Overview

The Account class represent the Salesforce standard sObject Account.  The class only implements the basic fields as this is a highly customised sObject and the FieldValueMap should be used to populate those additional fields.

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
      <td>Reference</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Tags</td>
      <td>List&lt;<a href="Sage_API_Tag_1_0">Sage_API_Tag_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Account_1_0 account = new Sage_API_Account_1_0();
account.Reference = new Sage_API_Reference_1_0(null, 'Amazon', 'Amazon');
account.FieldValueMap.put('AccountNumber', 'AccountNumberTestValue');
</pre>