### Overview

The Contact class represent the Salesforce standard sObject Contact.  The class only implements the basic fields as this is a highly customised sObject and the FieldValueMap should be used to populate those additional fields.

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
      <td>Sage_API_Reference_1_0</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Account</td>
      <td>Sage_API_Reference_1_0</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Contact_1_0 contact = new Sage_API_Contact_1_0();
contact.Reference = new Sage_API_Reference_1_0(null, 'Contact X', 'Contact X');
contact.Account = new Sage_API_Reference_1_0(null, null, 'Amazon');
contact.FieldValueMap.put('AssistantPhone', '01910000000');
</pre>