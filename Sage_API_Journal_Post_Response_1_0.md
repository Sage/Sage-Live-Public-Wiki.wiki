### Overview

The Journal Post Response indicates if a Post/Unpost was successful or not.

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
      <td>Successful</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
List&lt;Sage_API_Journal_Post_Response_1_0&gt; postResponses = Sage_API_Journal_Helper_1_0.PostJournals(references);
for(Sage_API_Journal_Post_Response_1_0 postResponse : postResponses)
{
    if(postResponse.Successful)
    {

    }
}
</pre>