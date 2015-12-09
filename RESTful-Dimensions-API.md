# Dimensions API

### Retrieve Dimensions (GET)


**Dimensions (by UID)**

/services/apexrest/s2cor/api/1.0/dimension/uid/00D24000000ceNEEAYa0324000001pCfKAAU,00D24000000ceNEEAYa0324000002FmLHAA0


**Dimensions (by ID)**

/services/apexrest/s2cor/api/1.0/dimension/id/a0324000001pCfKAAU,a0324000002FmLHAA0


### Create Dimension (POST)

/services/apexrest/s2cor/api/1.0/dimension/

<pre>

[
  {
    "AllowNewValues": false, 
    "AutoNumberFormat": "{0000}", 
    "AutoNumberStart": 1, 
    "BalanceAccount": {
      "Id": null, 
      "Name": null, 
      "UID": null
    }, 
    "FieldValueMap": {}, 
    "IsPublic": false, 
    "IsUniversal": false, 
    "MaintainPeriodValues": false, 
    "MaintainUnitValues": false, 
    "Messages": [], 
    "Reference": {
      "Id": null, 
      "Name": "Kimble Supplier", 
      "UID": "Kimble_Supplier"
    }, 
    "ShowInLookups": false
  }
]

</pre>

### Retrieve Tags (GET)

**Retrieve All Tags by Dimension (by UID)**

/services/apexrest/s2cor/api/1.0/dimension/uid/00D24000000ceNEEAYa0324000002FmLHAA0/tag/

**Retrieve All Tags by Dimension (by ID)**

/services/apexrest/s2cor/api/1.0/dimension/id/a0324000005F4WN/tag/

**Tags (by UID)**

/services/apexrest/s2cor/api/1.0/dimension/id/a0324000005F4WN/tag/uid/00D24000000ceNEa0V240000023Kz0,00D24000000ceNEa0V240000023Kz5


**Tags (by ID)**

/services/apexrest/s2cor/api/1.0/dimension/id/a0324000005F4WN/tag/id/a0V240000023Kz5EAE,a0V240000023Kz0EAE



### Create Tag (POST)

/services/apexrest/s2cor/api/1.0/dimension/uid/00D24000000ceNEEAYa0324000001pCfKAAU/tag/

<pre>

[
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
      "Name": "Customer", 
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
      "Name": "Chelsea Football Club", 
      "UID": "ChealseaFootballClub"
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
]

</pre>
