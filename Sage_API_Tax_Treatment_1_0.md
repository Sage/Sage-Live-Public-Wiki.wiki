### Overview

The Tax Treatment DTO is used to return relevant data to the API end-user.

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
      <td>Legislation</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
List&lt;Sage_API_Tax_Treatment_1_0&gt; treatments = Sage_API_Tax_Helper_1_0.GetTaxTreatments();
</pre>