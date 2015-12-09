### Overview

The Journal Definition Type determines if the configuration is applied to the Header or Item level of the Journal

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
      <td>Header</td>
      <td>The posting rules configuration for Header applies to the Journal instance and can be used for fields such as Total_Amount__c</td>
    </tr>
    <tr>
      <td>Item</td>
      <td>The posting rules configuration for Item applies to the Journal instance's items and can be used for fields such as Debit__c</td>
    </tr>
  </tbody>
</table>

<pre>
if(journalDefinition.Type == Sage_API_Enums_JournalDefinitionType_1_0.Header)
{
}
</pre>