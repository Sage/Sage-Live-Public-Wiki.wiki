### Overview

The Tag class defines the fields for a Dimension Tag sObject including the related objects.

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
      <td>Dimension</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Company</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>TagCurrency</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>LedgerAccount</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Product</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Account</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Unit</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>Active</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>BaseBudget</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>BaseCredit</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>BaseCreditLimit</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>BaseDebit</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>EndDate</td>
      <td>Date</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ForeignCredit</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ForeignDebit</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>IsPublic</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Level1</td>
      <td>string</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Level2</td>
      <td>string</td>
      <td>global</td>
    </tr>
    <tr>
      <td>Level3</td>
      <td>string</td>
      <td>global</td>
    </tr>
    <tr>
      <td>StartDate</td>
      <td>Date</td>
      <td>global</td>
    </tr>
    <tr>
      <td>UnitCredit</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>UnitDebit</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>UnitValue</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Tag_1_0 customerTag = new Sage_API_Tag_1_0();
customerTag.Reference = new Sage_API_Reference_1_0(null, 'Amazon', 'Amazon');
customerTag.Dimension = new Sage_API_Reference_1_0(null, null, 'Customers');
customerTag.Company = new Sage_API_Reference_1_0(null, 'Kitchens Delite', null);
customerTag.TagCurrency = new Sage_API_Reference_1_0(null, null, 'GBP');
customerTag.Active = true;
</pre>