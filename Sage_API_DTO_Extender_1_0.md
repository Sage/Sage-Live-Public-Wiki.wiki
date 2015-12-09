### Overview

The DTO Extender class allows additional fields to be added to the DTO object for use when populating an sObject during create/update.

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
      <td>FieldValueMap</td>
      <td>Map&lt;string, object&gt;</td>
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