# Tags

Sage Live has a concept of called Tags, which represents any record of data, originating from any system; this is so because the data that the Tag represents, could reside in Sage Live, or in the Salesforce Org alongside Sage Live, or from an external integration.

The Sage Live GL (General Ledger) consists of transactions that are tagged, and these tags contain a balance of it's Debits and Credits and this is how the Sage Live user will have the ability to ask such questions as 'How much have I spent on Taxi fares, in New York at the Salesforce World Tour?'.

In this example, the following are tags:

* Taxi Fare - Expense Type
* New York - Location
* Salesforce - Host
* World Tour - Event

Sage Live can understand this request, determine which transactions have all of the above tags and then provide that data to produce a report.  This is referred to as Multi-Dimensional Analysis.

[EXAMPLE] (Install the Template into your Org)

To create a new Journal, navigate to the Journal Type 'Expenses' and select 'New' under the Journal related item heading.  Once all of the data, including required Tags have been provided, Post the journal and see how the Tag balances are re-calculated based on the Debits and Credits in the Journal.