## Overview

The Journal Data class defines the data to be supplied to create and post a journal. 

###Sage_WFM_API_PayrollJournalData_1_0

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
      <td>Header</td>
      <td><a href='Sage_WFM_API_PayrollJournalData_1_0#journalheader'>JournalHeader</a></td>
      <td>global</td>
      <td>The Header information for the journal to be created. See below for the class properties.</td>
    </tr>
    <tr>
      <td>Lines</td>
      <td>List&lt;<a href='Sage_WFM_API_PayrollJournalData_1_0#journalitem'>JournalItem</a>&gt;</td>
      <td>global</td>
      <td>The list of item details to be created as lines in the journal. See below for the class properties.</td>
    </tr>
    <tr>
      <td>VerifyOnly</td>
      <td>Boolean</td>
      <td>global</td>
      <td>Verify the data only. If true, the journal will not be created.</td>
    </tr>
    <tr>
      <td>AutoPost</td>
      <td>Boolean</td>
      <td>global</td>
      <td>Post the Journal immediately after creating. If false, the journal will be created, but not posted.</td>
    </tr>
    <tr>
      <td>AutoCreateTags</td>
      <td>Boolean</td>
      <td>global</td>
      <td>Automatically create the tags associated with the line items if they do not exist. If false, and any tag value provided does not exist in Sage Live an error will be returned and the journal not created.</td>
    </tr>
    <tr>
      <td>LineCount</td>
      <td>Integer</td>
      <td>global</td>
      <td>Used to verify the integrity of the data received.</td>
    </tr>
    <tr>
      <td>TotalAmount</td>
      <td>Decimal</td>
      <td>global</td>
      <td>Used to verify the Journal is created successfully.</td>
    </tr>
  </tbody>
</table>

### JournalHeader

The Header information for the Journal to be created. 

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
      <td>PostingDate</td>
      <td>String</td>
      <td>global</td>
      <td>The posting date for the journal. Must be in the format yyyy-MM-dd.</td>
    </tr>
<tr>
      <td>JournalType</td>
      <td><a href ='Sage_API_Reference_1_0'>Sage_API_Reference_1_0</a></td>
      <td>global</td>
      <td>The Journal Type to use to create the Journal. This should correlate to the Journal Type and/or dimension used when retrieving the Payroll Accounts which are constitute the Code's in the Line items for the journal.</td>
    </tr>
<tr>
      <td>JournalCurrency</td>
      <td><a href ='Sage_API_Reference_1_0'>Sage_API_Reference_1_0</a></td>
      <td>global</td>
      <td>The Currency for the journal. Currently this is required, but in future should default to the currency of the company for the journal if not supplied.</td>
    </tr>
    <tr>
      <td>Company</td>
      <td><a href ='Sage_API_Reference_1_0'>Sage_API_Reference_1_0</a></td>
      <td>global</td>
      <td>The Sage Live company to link the Journal to.</td>
    </tr>
    <tr>
      <td>JournalComment</td>
      <td>String</td>
      <td>global</td>
      <td>A comment/description/reference?? for the journal. This will be accessible in Sage Live as the Name of the Journal created.</td>
    </tr>
    <tr>
      <td>JournalUID</td>
      <td>String</td>
      <td>global</td>
      <td>Can be any unique identifier for the Journal. Will be assigned to the UID property of the Journal in Sage Live.</td>
    </tr>
</tbody>
</table>

### JournalLine

The Details of each line item for the Journal to be created. 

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
      <td>Amount</td>
      <td>Decimal</td>
      <td>global</td>
      <td>The amount for the line item</td>
    </tr>
<tr>
      <td>Code</td>
      <td>String</td>
      <td>global</td>
      <td>The 'Account' to use for the line. This corresponds to the Journal Line 'Type' in Sage Live and should be the Mapping dimension Tag obtained from Sage Live in the get PayrollAccounts call.</td>
    </tr>
<tr>
      <td>LineComment</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
    <tr>
      <td>Tags</td>
      <td>List&lt;<a href='Sage_WFM_API_PayrollJournalData_1_0#tagref'>TagRef</a>&gt;</td>
      <td>global</td>
      <td>Details of the tags to link the journal line to.</td>
    </tr>
  </tbody>
</table>

### TagRef 

The Details of each Tag to be associated with a Line item. 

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
      <td>String</td>
      <td>global</td>
      <td>The Name of the dimension to which the tag is associated.</td>
    </tr>
    <tr>
      <td>Value</td>
      <td>String</td>
      <td>global</td>
      <td>The Value of the tag.</td>
    </tr>
  </tbody>
</table>


### Example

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


