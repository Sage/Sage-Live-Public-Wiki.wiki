# Journals API

### Retrieve Journal Types (GET)

**Journal Types (by UID)**

/services/apexrest/s2cor/api/1.0/journal/types/uid/Expenses,MB_Invoice_Journal


**Journal Types (by ID)**

/services/apexrest/s2cor/api/1.0/journal/types/id/a0G240000003nlpEAA,a0G24000002vxeBEAQ

### Retrieve Journals (GET)

**Journals (by UID)**

/services/apexrest/s2cor/api/1.0/journal/uid/0140A7FC-682D-463D-BF8F-2C2F5D5303D5

**Journals (by ID)**

/services/apexrest/s2cor/api/1.0/journal/id/a0H24000003w6ze

### Create Journal (POST)

/services/apexrest/s2cor/api/1.0/journal/

<pre>

[
  {
    "Description": null, 
    "FieldValueMap": {}, 
    "Items": [
      {
        "Amount": 100, 
        "FieldValueMap": {}, 
        "IsCredit": true, 
        "ItemDate": null, 
        "ItemTaxCode": {
          "Id": null, 
          "Name": null, 
          "UID": null
        }, 
        "ItemTextualReference": null, 
        "Items": [], 
        "Messages": [], 
        "Reference": {
          "Id": null, 
          "Name": "Item 12345", 
          "UID": "Item12345"
        }, 
        "Tags": [
          {
            "Account": {
              "Id": null, 
              "Name": null, 
              "UID": null
            }, 
            "Active": true, 
            "BaseBudget": null, 
            "BaseCredit": 0, 
            "BaseCreditLimit": null, 
            "BaseDebit": 0, 
            "Company": {
              "Id": null, 
              "Name": null, 
              "UID": null
            }, 
            "Dimension": {
              "Id": null, 
              "Name": "BankFeedItemType", 
              "UID": null
            }, 
            "EndDate": null, 
            "FieldValueMap": {}, 
            "ForeignCredit": 0, 
            "ForeignDebit": 0, 
            "IsPublic": false, 
            "LedgerAccount": {
              "Id": null, 
              "Name": null, 
              "UID": null
            }, 
            "Level1": null, 
            "Level2": null, 
            "Level3": null, 
            "Messages": [], 
            "Product": {
              "Id": null, 
              "Name": null, 
              "UID": null
            }, 
            "Reference": {
              "Id": null, 
              "Name": "Credit", 
              "UID": null
            }, 
            "StartDate": null, 
            "TagCurrency": {
              "Id": null, 
              "Name": null, 
              "UID": null
            }, 
            "Unit": {
              "Id": null, 
              "Name": null, 
              "UID": null
            }, 
            "UnitCredit": 0, 
            "UnitDebit": 0, 
            "UnitValue": 0
          }
        ], 
        "Type": null
      }
    ], 
    "JournalCompany": {
      "Id": "a0X24000000ibtMEAQ", 
      "Name": null, 
      "UID": null
    }, 
    "JournalCurrency": {
      "Id": "a0Z240000003UFpEAM", 
      "Name": null, 
      "UID": null
    }, 
    "JournalDate": "2015-11-19T00:00:00.000Z", 
    "JournalExchangeRate": null, 
    "JournalTaxTreatment": {
      "Id": null, 
      "Name": null, 
      "UID": null
    }, 
    "JournalTextualReference": null, 
    "JournalType": {
      "Id": null, 
      "Name": "Bank Takings", 
      "UID": null
    }, 
    "Messages": [], 
    "Operation": null, 
    "Reference": {
      "Id": null, 
      "Name": "Kevin-Test", 
      "UID": "Kevin-Test-001"
    }, 
    "Tags": [], 
    "TotalAmount": null, 
    "TotalCredit": null, 
    "TotalDebit": null
  }
]

</pre>


### Post Journals (POST)

/services/apexrest/s2cor/api/1.0/journal/post

<pre>

[
	{
		"UID": null,
      	"Name": null,
      	"Id": "a0H24000004LeBYEA0"
    }
]

</pre>

### Unpost Journals (POST)

/services/apexrest/s2cor/api/1.0/journal/unpost

<pre>

[
	{
		"UID": null,
      	"Name": null,
      	"Id": "a0H24000004LeBYEA0"
    }
]

</pre>
