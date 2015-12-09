### Overview

The Journal Request forms the basis of a request to the Journal API.  The request encapsulates the journals and journal items to be created or amended and also the configuration for the request including how to handle errors.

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
      <td>Config</td>
      <td><a href="Sage_API_Journal_Request_Config_1_0">Sage_API_Journal_Request_Config_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Items</td>
      <td>List&lt;<a href="Sage_API_Journal_1_0">Sage_API_Journal_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
List&lt;Sage_API_Journal_Request_1_0&gt; requests = new List&lt;Sage_API_Journal_Request_1_0&gt;();
List&lt;Sage_API_Journal_Response_1_0&gt; responses = Sage_API_Journal_Helper_1_0.ProcessJournals(requests);
</pre>