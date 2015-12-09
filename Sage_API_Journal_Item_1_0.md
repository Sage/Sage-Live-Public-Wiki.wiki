### Overview

The Journal Item class defines the entry for the Journal Item sObject.  The item also contains all of the required Tags for this Journal instance.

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
      <td>Reference</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Tags</td>
      <td>List&lt;<a href="Sage_API_Tag_1_0">Sage_API_Tag_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Items</td>
      <td>List&lt;<a href="Sage_API_Journal_Item_1_0">Sage_API_Journal_Item_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Type</td>
      <td>string</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Amount</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ItemDate</td>
      <td>DateTime</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ItemTextualReference</td>
      <td>String</td>
      <td>global</td>
    </tr>
    <tr>
      <td>IsCredit</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Journal_Request_1_0 request = new Sage_API_Journal_Request_1_0();
Sage_API_Journal_1_0 journal = new Sage_API_Journal_1_0();
journal.Reference.UID = 'JulyExpenses20150001';
journal.Reference.Name = 'July Expenses 2015';
journal.JournalType.Name = 'Expenses';
journal.JournalDate = System.Today();
integer itemNumber = 1;
for (decimal amount : amounts)
{
    Sage_API_Journal_Item_1_0 item = new Sage_API_Journal_Item_1_0();
    item.Reference.UID = journal.Reference.UID + '_I' + itemNumber;
    item.Amount = amount;
    journal.items.Add(item);
    ++itemNumber;
}
</pre>