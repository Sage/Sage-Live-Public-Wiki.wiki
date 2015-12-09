s2wfm/api/1.0/PayrollAccounts?d=Payroll Integrations

### Overview

The exception class is thrown when an unhandled exception is encountered during an API request.

### Example

<pre>
try
{
    Sage_API_Tag_Response_1_0 response = Sage_API_Dimension_Helper_1_0.ProcessTags(request);
}
catch (Sage_API_Exception ex)
{
    string message = ex.getMessage();
}
</pre>