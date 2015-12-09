### Overview

The Dimension class defines the fields for a Dimension sObject including the appropriate Balance Ledger Account.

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
      <td>BalanceAccount</td>
      <td><a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a></td>
      <td>global</td>
    </tr>
    <tr>
      <td>AllowNewValues</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>AutoNumberFormat</td>
      <td>string</td>
      <td>global</td>
    </tr>
    <tr>
      <td>AutoNumberStart</td>
      <td>decimal</td>
      <td>global</td>
    </tr>
    <tr>
      <td>IsPublic</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>IsUniversal</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>MaintainPeriodValues</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>MaintainUnitValues</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
    <tr>
      <td>ShowInLookups</td>
      <td>boolean</td>
      <td>global</td>
    </tr>
  </tbody>
</table>

### Example

<pre>
Sage_API_Dimension_1_0 customerDimension = new Sage_API_Dimension_1_0();
customerDimension.Reference = new Sage_API_Reference_1_0(null, 'Customers', 'Customers');
customerDimension.IsUniversal = true;
customerDimension.ShowInLookups = true;
</pre>