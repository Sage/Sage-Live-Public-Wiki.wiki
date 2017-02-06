# Posting Rules

Posting Rules are rules that define the posting behaviour of the Sage Live Core Accounting Engine; where a traditional system might 'hard code' where to make GL (General Ledger) postings, Sage Live allows the user to define where and how to make postings, based on their business and reporting requirements.

Posting Rules have the ability to reference Standard and Custom fields on the associated sObjects via APEX reflection, this is used throughout the definition of the Posting Rule.

By default, there are three fields used to determine if a Posting Rules is applied to a transaction when posting, and these are:

* Source Application
	* Sage Live identifies itself as 'Sage Financials' in the Source Application; if the Posting Rules are associated with an external package or integration, this would be the name of that application to separate the posting rules.
* Source Document
	* Source Document is usually the name of the Journal Type, or Transaction Type associated with the rule.
* Rule Type
	* Posting Rules can be applied to the 'Header' i.e. the Journal or Transaction, or the 'Item' i.e. the Journal Item or Transaction Item.

There is another two mechanisms to separate Posting Rules, which are:

* Item Type, which directly relates to 'Item Dimension' on [Journal Types](https://) 
* Is Applicable, which is a basic formulae evaluation.  See below for full details.

**Note: Item rules can access properties from the 'Header' i.e. Journal or Transaction by referencing 'Header.' i.e. Header.Currency__c**

[EXAMPLE] (Install the Template into your Org)

The example has two posting rules, one for each the Header and Item, and the definition of the rule is as follows:

* Ledger Account
	* This is the Account from the Chart of Accounts that the transaction will be posted to, in the Header rule's case it is Accrued Expenses.  If the definition contains [] i.e. [Expense Type], this indicates that Sage Live will look at the associated Ledger Account from the provided Tag on the 'Expense Type' dimension, and determine which account to make the Posting.
* Item Type
	* Item Type is the UID of the tag provided if 'Item Dimension' is configured on the Journal Type.  In the example, the 'Item Dimension' is 'Expense Type', therefore Sage Live is expecting a tag on each item on that dimension, in this case there is only 'Taxi Fare' available.  This allows the user to drive posting behaviour on a more granular level and post to different accounts based on each item in the Journal or Transaction.
* Layer
	* Sage Live supports multiple layers in the GL, such as Actual, Forecast, Budget etc.
* Is Applicable
	* Sage Live can support Formulae to determine whether to apply a rule to a particular transactions, this can be in the form of 'FALSE==Header.Is\_Recognition\_\_c' 
* Currency
	* This field is looking for the currency of the transaction, this is identified in Sage Live as 'Currency\_\_c' or 'Header.Currency\_\_c'
* Exchange Rate
	* This field is looking for the exchange rate of the transaction, this is really for transactions where the Currency is not the same as the company base currency.  This is identified in Sage Live as 'Exchange\_Rate\_\_c' or 'Header.Exchange\_Rate\_\_c'
* Debit
	* This field is to identify where to find the value of the Debit in the transaction
* Credit
	* This field is to identify where to find the value of the Credit in the transaction

**Note: When creating GL Postings, the Debits and Credits of the Posting Rules MUST balance i.e. must equate to the same value, otherwise the posting request will fail**

### Posting Rule Dimensions

Posting Rule Dimensions define the required tags for the posting request, in the example 'Item' rule, the required tags are on the following dimensions:

* Host
* Expense Type
* Event
* Location

The 'RuleValue' field uses the square bracket notation i.e. [Host] to indicate that the value will be found on the Host dimension.  There are however, other values for this field such as (for a Customer):

* Header.[Customer]
	* This will lookup the 'Customer' tag from the Header's collection of tags
* [Bill Number]
	* This will look at the related tags of the 'Bill Number' tag and attempt to resolve the 'Customer' tag

Posting Rule Dimensions were always mandatory, but recently they became optional if the 'Optional' field was set, meaning the Posting would tag the ledger item with the tag if it was available, but not fail the posting request if it was not.

