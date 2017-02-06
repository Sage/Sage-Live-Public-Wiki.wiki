# Journal Dimension Info

When a Sage Live user creates, updates or deletes a Posting Rule, or Posting Rule Dimension, the system records the 'required dimensions' in an objects called 's2cor\_\_Sage\_ACC\_Journal\_Dimension_Info\_\_c'.

This sObject contains two fields:

**s2cor\_\_Metadata\_\_c**

The metadata holds JSON data that explains the required dimensions for the Journal Type.  The structure of the JSON is as follows:

- Journal Type Name
	- Item Dimension **(* if there is no Item Dimension defined on the Journal Type)**
		- Dimension Id
			- Dimension Name
			- Optional

**s2cor\_\_UID\_\_c**

This field holds the unique identifier for the record, and this is 'Header\_X\_X' or Item\_X\_X' where X is the version number of the Journal Dimension Info, as of 25th January 2017 the version will be 2\_0 i.e. **Header\_2\_0** and **Item\_2\_0**

**Retrieving Journal Dimension Info**

This can be queried from the REST API using the following:

/services/data/v37.0/query?q=SELECT s2cor\_\_Metadata\_\_c, s2cor\_\_UID\_\_c FROM s2cor\_\_Sage\_ACC\_Journal\_Dimension\_Info\_\_c WHERE s2cor\_\_UID\_\_c LIKE '%X_X%'

[EXAMPLE] (Install the Template into your Org)

The above example will return the following snippet, in the Item\_1\_0:

<pre>
{
  "Expenses": {
    "*": {
      "a0C0Y000000Wr5TUAS": {
        "name": "Expense Type", 
        "optional": false
      }, 
      "a0C0Y000000Wr5YUAS": {
        "name": "Location", 
        "optional": false
      }, 
      "a0C0Y000000Wr5dUAC": {
        "name": "Host", 
        "optional": false
      }, 
      "a0C0Y000000Wr5iUAC": {
        "name": "Event", 
        "optional": false
      }
    }
  }
}
</pre>

As the above shows, there is no Item Dimension, and there are four required dimensions:

* Expense Type
* Location
* Host
* Event


