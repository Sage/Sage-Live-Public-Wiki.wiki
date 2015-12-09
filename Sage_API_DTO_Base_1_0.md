### Overview

The DTO Base class contains a list of error messages to be populated from erroneous requests to the APIs.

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
      <td>Messages</td>
      <td>List&lt;string&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>


### Example

<pre>
Sage_API_CRM_Response_1_0 response = Sage_API_Dimension_Helper_1_0.ProcessAccounts(request);
        
for(string message : response.Messages)
{
            
}
</pre>