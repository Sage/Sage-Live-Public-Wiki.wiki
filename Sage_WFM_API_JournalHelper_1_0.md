### Overview

This helper class provides two methods for working with the Payroll journal api. One to retrieve the Accounts (Sage Live Tags on a Mapping Dimension) for mapping in the Payroll system, and one to send/post journal data from the payroll system to be created as a journal in Sage Live.

### Methods & Examples

<table>
  <thead>
    <tr>
      <th colspan="3">GetPayrollAccounts</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td><a href="Sage_WFM_API_Reference_1_0">Sage_WFM_API_Reference_1_0</a></td>
      <td>**Dimension** Alternatively, a reference to the dimension containing the mapping tags can be supplied. The tags linked to the dimension will be returned. Dimensions can be obtained using the <a href="Sage_API_Dimension_Helper_1_0">Sage_API_Dimension_Helper_1_0</a>.
    </td>
    </tr>
    <tr>
      <td>output</td>
      <td><a href="Sage_WFM_API_PayrollAccountData_1_0">Sage_WFM_API_PayrollAccountData_1_0</a></td>
      <td>The output will return the tags to be used as accounts for mapping in the Payroll system.</td>
    </tr>
  </tbody>
</table>

The following example will retrieve the Accounts for the 'Payroll Integration' dimension.

<pre>
s2cor.Sage_API_Reference_1_0 dimension = 
    new s2cor.Sage_API_Reference_1_0(null, 'Payroll Integration', null);
Sage_WFM_API_PayrollAccountData_1_0 accountData = 
    Sage_WFM_API_JournalHelper_1_0.GetPayrollAccounts(null, dimension);
for(Sage_WFM_API_PayrollAccountData_1_0.AccountItem acc : accountData.Items)
{
    system.debug(acc.Code);
}
</pre>


<table>
  <thead>
    <tr>
      <th colspan="3">**CreateJournal**</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td><a href="Sage_WFM_API_PayrollJournalData_1_0">Sage_WFM_API_PayrollJournalData_1_0</a></td>
      <td>**Data** The data to be used to create the journal.</a>.    
    </td>
    </tr>
    <tr>
      <td>input</td>
      <td>Boolean</td>
      <td>**VerifyOnly** If true, the input data will be verified, but the journal will NOT be created.</a>.
    </td>
    </tr>
    <tr>
      <td>output</td>
      <td><a href="Sage_WFM_API_JournalResponse_1_0">Sage_WFM_API_JournalResponse_1_0</a></td>
      <td>The output will return the details of the journal created.</td>
    </tr>
  </tbody>
</table>

The following example will create a simple journal.

<pre>
Sage_WFM_API_PayrollJournalData_1_0 data = 
    new Sage_WFM_API_PayrollJournalData_1_0();
data.Header.PostingDate = '2015-10-10';
data.Header.Company = 
    new s2cor.Sage_API_Reference_1_0(null, 'My Company Name', null);

Sage_WFM_API_PayrollJournalData_1_0.JournalLine line = 
    new Sage_WFM_API_PayrollJournalData_1_0.JournalLine();
line.Amount = 100;
line.Code = 'Earnings';
Sage_WFM_API_PayrollJournalData_1_0.TagRef tag = 
    new Sage_WFM_API_PayrollJournalData_1_0.TagRef();
tag.Dimension = 'Department';
tag.Value = 'R&D';
line.tags.Add(tag);
data.Lines.Add(line);

Sage_WFM_API_JournalResponse_1_0 response = 
  Sage_WFM_API_JournalHelper_1_0.CreateJournal(data, false);
</pre>
