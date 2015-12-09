### Overview

The Dimension Response contains the respective items that were sent within the request, but they contain either the populated created/updated object or any error messages that may have occurred.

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
      <td>Items</td>
      <td>List&lt;<a href="Sage_API_Dimension_1_0">Sage_API_Dimension_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ErrorItems</td>
      <td>List&lt;<a href="Sage_API_Dimension_1_0">Sage_API_Dimension_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Dimension_Response_1_0 response = Sage_API_Dimension_Helper_1_0.ProcessDimensions(request);
for(Sage_API_Dimension_1_0 item : response.Items)
{
}
        
for(Sage_API_Dimension_1_0 item : response.ErrorItems)
{
}
</pre>