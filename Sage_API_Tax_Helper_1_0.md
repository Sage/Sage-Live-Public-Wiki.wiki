### Overview

The Tax Helper is the main entry point into the Tax API.  The API retrieves and processes Tax Treatments and Tax Codes either in bulk or individually.  

### Methods & Examples

<table>
  <thead>
    <tr>
      <th colspan="3">GetTaxTreatmentsByLegislation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>The tax treatments can be filtered by populating either the ID, Name or UID in the Reference.  No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Tax_Treatment_1_0">Sage_API_Tax_Treatment_1_0</a>&gt;</td>
      <td>The output will return all Tax Treatments filtered by legislation</td>
    </tr>
  </tbody>
</table>

The following examples will retrieve the tax treatments filtered by a legislation.

<pre>

List&lt;Sage_API_Reference_1_0&gt; references = new List&lt;Sage_API_Reference_1_0&gt;();

references.add(new Sage_API_Reference_1_0(null, null, 'legislation-uid'));
        
List&lt;Sage_API_Tax_Treatment_1_0&gt; treatments = Sage_API_Tax_Helper_1_0.GetTaxTreatmentsByLegislation(references);

</pre>


<table>
  <thead>
    <tr>
      <th colspan="3">GetTaxTreatmentsByCompany</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>The tax treatments can be filtered by populating either the ID, Name or UID in the Reference.  No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Tax_Treatment_1_0">Sage_API_Tax_Treatment_1_0</a>&gt;</td>
      <td>The output will return all Tax Treatments filtered by company</td>
    </tr>
  </tbody>
</table>

The following examples will retrieve the tax treatments filtered by a company.

<pre>

List&lt;Sage_API_Reference_1_0&gt; references = new List&lt;Sage_API_Reference_1_0&gt;();

references.add(new Sage_API_Reference_1_0(null, null, 'company-uid'));
        
List&lt;Sage_API_Tax_Treatment_1_0&gt; treatments = Sage_API_Tax_Helper_1_0.GetTaxTreatmentsByCompany(references);
        
</pre>


<table>
  <thead>
    <tr>
      <th colspan="3">GetTaxCodesByLegislation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>The tax codes can be filtered by populating either the ID, Name or UID in the Reference.  No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Tax_Code_1_0">Sage_API_Tax_Code_1_0</a>&gt;</td>
      <td>The output will return all Tax Codes filtered by legislation</td>
    </tr>
  </tbody>
</table>

The following examples will retrieve the tax codes filtered by a legislation.

<pre>

List&lt;Sage_API_Reference_1_0&gt; references = new List&lt;Sage_API_Reference_1_0&gt;();

references.add(new Sage_API_Reference_1_0(null, null, 'legislation-uid'));
        
List&lt;Sage_API_Tax_Code_1_0&gt; codes = Sage_API_Tax_Helper_1_0.GetTaxCodesByLegislation(references);

</pre>


<table>
  <thead>
    <tr>
      <th colspan="3">GetTaxCodesByCompany</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>input</td>
      <td>List&lt;<a href="Sage_API_Reference_1_0">Sage_API_Reference_1_0</a>&gt;</td>
      <td>The tax codes can be filtered by populating either the ID, Name or UID in the Reference.  No results will be returned if not references are passed to prevent hitting governor limits.</td>
    </tr>
    <tr>
      <td>output</td>
      <td>List&lt;<a href="Sage_API_Tax_Code_1_0">Sage_API_Tax_Code_1_0</a>&gt;</td>
      <td>The output will return all Tax Codes filtered by company</td>
    </tr>
  </tbody>
</table>

The following examples will retrieve the tax codes filtered by a company.

<pre>

List&lt;Sage_API_Reference_1_0&gt; references = new List&lt;Sage_API_Reference_1_0&gt;();

references.add(new Sage_API_Reference_1_0(null, null, 'company-uid'));
        
List&lt;Sage_API_Tax_Code_1_0&gt; codes = Sage_API_Tax_Helper_1_0.GetTaxCodesByCompany(references);

</pre>