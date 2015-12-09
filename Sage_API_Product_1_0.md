### Overview

The Product class represent the Salesforce standard sObject Product2. The class only implements the basic fields as this is a highly customised sObject and the FieldValueMap should be used to populate those additional fields.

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
Sage_API_Product_1_0 product = new Sage_API_Product_1_0();
product.Reference = new Sage_API_Reference_1_0(null, 'Product X', 'Product X');
product.FieldValueMap.put('ProductCode', '123456');
</pre>