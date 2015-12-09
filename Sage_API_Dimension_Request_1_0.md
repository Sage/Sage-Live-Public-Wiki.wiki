### Overview

The Dimension Request forms the basis of a request to the Dimension API. The request encapsulates the dimension to be created or amended and also the configuration for the request including how to handle errors.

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
      <td><a href="Sage_API_Dimension_Request_Config_1_0">Sage_API_Dimension_Request_Config_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Items</td>
      <td>List&lt;<a href="Sage_API_Dimension_1_0">Sage_API_Dimension_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Dimension_Request_1_0 request = new Sage_API_Dimension_Request_1_0();
request.Config.ErrorHandling = Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
</pre>