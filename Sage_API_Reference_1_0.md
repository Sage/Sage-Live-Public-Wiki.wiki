### Overview

The Reference class is used to identify an sObject by either the Salesforce Id, Name or UID (Sage External ID).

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
      <td>Id</td>
      <td>Id</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Name</td>
      <td>string</td>
      <td>global</td>
    </tr>
    <tr>
      <td>UID</td>
      <td>string</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Methods

<table>
  <thead>
    <tr>
      <th colspan="3">Constructor Overload</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>p_Id</td>
      <td>Id</td>
      <td>input</td>
    </tr>
    <tr>
      <td>p_Name</td>
      <td>string</td>
      <td>input</td>
    </tr>
    <tr>
      <td>p_UID</td>
      <td>string</td>
      <td>input</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Tag_1_0 customerTag = new Sage_API_Tag_1_0();
customerTag.Reference = new Sage_API_Reference_1_0(null, 'Customer X', null);
</pre>