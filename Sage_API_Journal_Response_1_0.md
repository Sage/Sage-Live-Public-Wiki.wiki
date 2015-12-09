### Overview

The Journal Response contains the respective items that were sent within the request, but they contain either the populated created/updated object or any error messages that may have occurred.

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
      <td>List&lt;<a href="Sage_API_Journal_1_0">Sage_API_Journal_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
List<Sage_API_Journal_Response_1_0> responses = Sage_API_Journal_Helper_1_0.ProcessJournals(requests);

for(Sage_API_Journal_Response_1_0 item : responses)
{
    for(string message : item.Messages)
    {
                
    }
}
</pre>