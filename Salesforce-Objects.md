# Salesforce Objects

Sage Live takes profit of the Salesforce CRM objects that are part of the OEM User Licence, which includes, but not limited to:

* Account
* Contact
* Product2
* Pricebook2

[Full Description of Salesforce OEM User Licence](http://sforce.co/2j2KUuv)

Sage Live has custom fields on some CRM objects, listed below:
[Swagger Definition](https://)

* Account
	* s2cor\_\_Sage\_UID\_\_c
	* s2cor\_\_Country\_Code\_\_c
	* s2cor\_\_Email\_address\_\_c
	* s2cor\_\_EU\_Country\_Code\_\_c
	* s2cor\_\_Gift\_Aid\_\_c
	* s2cor\_\_Record\_1099\_\_c
	* s2cor\_\_Record\_T4A\_\_c
	* s2cor\_\_Record\_T5018\_\_c
	* s2cor\_\_VAT\_Registration\_Number\_\_c
	* s2cor\_\_Registration\_Number\_Type\_\_c
	* s2cor\_\_Show\_in\_Client\_List\_\_c
* Contact
	* s2cor\_\_UID\_\_c
* Product
	* s2cor\_\_UID\_\_c
	* s2cor\_\_Job\_Template\_\_c
	* s2cor\_\_Template\_\_c
	* s2cor\_\_Job\_Template\_\_c

**Note: UID\_\_c fields are External Ids**

Sage Live objects, such as 'Transaction' are related to Account and 'Transaction Item' is related to Product; but once these Transaction are posted to the GL (General Ledger), Sage Live creates Tags to represent that Account/Product and related the Tag back to the original Account/Product.

The 'Tag' object has relationships to several Sage Live and Salesforce objects, for direct lookups. and therefore when creating CRM data it might be prudent to create it's Tag at the same time, or allow Sage Live to do it automatically at the point of posting.