## Overview

The Payroll Account Data class defines the data returned for the Payroll Accounts query. 


###Sage_WFM_API_PayrollAccountData_1_0

**Properties**

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th>Accessibility</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Dimension</td>
      <td><a href="Sage_WFM_API_Reference_1_0">Sage_WFM_API_Reference_1_0</a></td>
      <td>global</td>
      <td>The dimension from which the Payroll Accounts (tags) were retrieved.</td>
    </tr>
    <tr>
      <td>IsSuccessful</td>
      <td>Boolean</td>
      <td>global</td>
      <td>True if the data was queried successfully, false if anything went wrong. See the Messages for details.</td>
    </tr>
    <tr>
      <td>Messages</td>
      <td>List&lt;String&gt;</td>
      <td>global</td>
      <td>A list of any messages generated while processing.</td>
    </tr>
    <tr>
      <td>Items</td>
      <td>List&lt;<a href="Sage_WFM_API_PayrollAccountData_1_0#accountitem">AccountItem</a>&gt;</td>
      <td>global</td>
      <td>The list of Accounts. See below for the class properties.</td>
    </tr>
  </tbody>
</table>

### AccountItem

The Account Item is an individual item in the accounts list. It corresponds to a Tag linked to a mapping dimension in Sage Live.

**Properties**

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th>Accessibility</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UID</td>
      <td>String</td>
      <td>global</td>
      <td>A unique identifier for this account. This is the Tag's UID in Sage Live.</td>
    </tr>
<tr>
      <td>Code</td>
      <td>String</td>
      <td>global</td>
      <td>The account name/code to be used in the Payroll system. This is the Tag's Name in Sage Live.</td>
    </tr>
<tr>
      <td>Description</td>
      <td>String</td>
      <td>global</td>
      <td>A description of the code. Currently this is also the Tag's Name in Sage Live.</td>
    </tr>
</tbody>
</table>



### Example

<pre>
s2cor.Sage_API_Reference_1_0 dimension = 
    new Sage_API_Reference_1_0(null, 'Payroll Integration', null);
Sage_WFM_API_PayrollAccountData_1_0 accountInfo = 
    Sage_WFM_API_JournalHelper_1_0.GetPayrollAccounts(null, dimension);
system.debug('IsSuccessful : ' + accountInfo.isSuccessful);
for (Sage_WFM_API_PayrollAccountData_1_0.AccountItem acc : accountInfo.Items) {
    system.debug('Account code : ' + acc.Code);
}
</pre>


