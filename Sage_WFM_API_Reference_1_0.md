### Overview

The Reference class is essentially a clone of [Sage_API_Reference_1_0](Sage_API_Reference_1_0). It is necessary because the core class does not serialise into JSON etc (this is Salesforce restriction)

It has a constructor which accepts a Sage_API_Reference_1_0 instance as well as a getCoreReference method which will return a Sage_API_Reference_1_0 clone of the object's details.