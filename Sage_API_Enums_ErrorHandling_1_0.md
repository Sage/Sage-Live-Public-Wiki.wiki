### Overview

The Error Handling enum determines when to return errors from the API.

### Options

<table>
  <thead>
    <tr>
      <th>Option</th>
      <th>Comments</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FailOnFirstError</td>
      <td>Returns errors from the API upon the first error that is encountered</td>
    </tr>
    <tr>
      <td>FailOnLastError</td>
      <td>Returns all the errors it can possibly collate from the API at the latest point possible</td>
    </tr>
  </tbody>
</table>

<pre>
if(request.Config.ErrorHandling == Sage_API_Enums_ErrorHandling.FailOnFirstError)
{
    return response;
}
</pre>