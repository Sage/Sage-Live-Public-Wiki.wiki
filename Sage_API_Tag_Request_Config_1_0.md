### Overview

The Tag Request Config allows the configuration of options such as error handling within the API request.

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
      <td>ErrorHandling</td>
      <td><a href="Sage_API_Enums_ErrorHandling_1_0">Sage_API_Enums_ErrorHandling_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>RollBackOnError</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>CreateAccounts</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>CreateProducts</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Tag_Request_1_0 request = new Sage_API_Tag_Request_1_0();
request.Config.ErrorHandling = Sage_API_Enums_ErrorHandling_1_0.FailOnFirstError;
request.Config.CreateAccounts = false;
</pre>