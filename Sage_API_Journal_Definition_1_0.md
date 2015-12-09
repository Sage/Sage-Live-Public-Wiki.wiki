### Overview

The Journal Definition class is a container for how a Journal Type sObject is setup with posting rules etc.  The definition specified which dimensions are required when creating a journal of that particular type.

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
      <td>Type</td>
      <td><a href="Sage_API_Enums_JournalDefinitionType_1_0">Sage_API_Enums_JournalDefinitionType_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Items</td>
      <td>List&lt;<a href="Sage_API_Journal_Definition_Item_1_0">Sage_API_Journal_Definition_Item_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
List&lt;Sage_API_Journal_Definition_1_0&gt; types = Sage_API_Journal_Helper_1_0.GetJournalTypes(references);
        
for(Sage_API_Journal_Definition_1_0 definitionType : types)
{
    Sage_API_Enums_JournalDefinitionType_1_0 definitionTypeEnum = definitionType.Type;
}

</pre>