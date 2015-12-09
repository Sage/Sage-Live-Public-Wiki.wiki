### Overview

The Journal Definition Item defines the required dimension for that Journal Type definition.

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
      <td>Dimensions</td>
      <td>List&lt;<a href="Sage_API_Dimension_1_0">Sage_API_Dimension_1_0</a>&gt;</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
List&lt;Sage_API_Journal_Definition_1_0&gt; types = Sage_API_Journal_Helper_1_0.GetJournalTypes(refs);
        
for(Sage_API_Journal_Definition_1_0 definitionType : types)
{
    for(Sage_API_Journal_Definition_Item_1_0 definitionTypeItem : definitionType.Items)
    {
        List&lt;Sage_API_Dimension_1_0&gt; dimensions = definitionTypeItem.Dimensions;
    }
}
</pre>