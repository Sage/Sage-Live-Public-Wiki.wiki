## Overview

The Journal Response class defines the data to be supplied to create and post a journal. 

###Sage_WFM_API_JournalResponse_1_0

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
      <td><a href='Sage_WFM_API_PayrollJournalData_1_0'>SourceData</a></td>
      <td>global</td>
      <td>The Source data provided to the journal call. Only populated when VerifyOnly is true.</td>
    </tr>
    <tr>
      <td>Lines</td>
      <td>List&lt;<a href='Sage_WFM_API_JournalResponse_1_0#journalresponse'>Journal</a>&gt;</td>
      <td>global</td>
      <td>The (minimal) details of the Journal created as a result of the API call.</td>
    </tr>
    <tr>
      <td>Messgaes</td>
      <td>List&lt;String&gt;</td>
      <td>global</td>
      <td>Verify the data only. If true, the journal will not be created.</td>
    </tr>
    <tr>
      <td>IsSuccessful</td>
      <td>Boolean</td>
      <td>global</td>
      <td>True if the journal was created successfully. False if any errors occurred. See the Messages for details.</td>
    </tr>
  </tbody>
</table>

### JournalResponse

The Journal that was created. 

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
      <td>Id</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
<tr>
      <td>Name</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
<tr>
      <td>UID</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
    <tr>
      <td>TotalAmount</td>
      <td>Deimal</td>
      <td>global</td>
      <td></td>
    </tr>
    <tr>
      <td>Items</td>
      <td>List&lt;<a href='Sage_WFM_API_JournalResponse_1_0#journalitemresponse'>JournalItemResponse</a>&gt;</td>
      <td>global</td>
      <td></td>
    </tr>
</tbody>
</table>

### JournalItemResponse

The Details of each line item of the Journal. 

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
      <td>Id</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
<tr>
      <td>Name</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
<tr>
      <td>UID</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
    <tr>
      <td>Amount</td>
      <td>Decimal</td>
      <td>global</td>
      <td>The amount of the line item</td>
    </tr>
<tr>
    <tr>
      <td>Tags</td>
      <td>List&lt;<a href='Sage_WFM_API_JournalResponse_1_0#journaltagresponse'>JournalTagResponse</a>&gt;</td>
      <td>global</td>
      <td>The tags linked to the journal line.</td>
    </tr>
  </tbody>
</table>

### JournalTagResponse 

The Details of each Tag linked to a Line item. 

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
      <td>Id</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
<tr>
      <td>Name</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
<tr>
      <td>UID</td>
      <td>String</td>
      <td>global</td>
      <td></td>
    </tr>
    <tr>
      <td>Dimension</td>
      <td>String</td>
      <td>global</td>
      <td>The Name of the dimension to which the tag is associated.</td>
    </tr>
  </tbody>
</table>


### Example

<pre>
Sage_WFM_API_JournalResponse_1_0 response = 
  Sage_WFM_API_JournalHelper_1_0.CreateJournal(data, false);
</pre>


