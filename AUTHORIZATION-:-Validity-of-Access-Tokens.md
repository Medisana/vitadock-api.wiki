With the _Access Token/Secret_ pair the _Consumer_ can access the data connected to the _VitaDock Online User_. Please note that this _Access Token_ can become invalid due to various reasons:

  - The _VitaDock Online User_ has revoked the permission by logging into _VitaDock Online_ and unmarked the corresponding entry of your _Application._
  - The _Access Token_ was set only to a limited number of accesses.
  - The _VitaDock Online User_ has changed his password.
  - Other security reasons (e.g. no use for many months, major security update etc.)

[Figure 1][#1] shows a possible implementation of the _Consumer _where it checks whether the _Access Token_ is still valid and asks the _VitaDock Online User_ for a new authentication if necessary. Alternatively (currently under construction), when using the monitoring URL, your application can be notified whenever an _Access Token_ becomes invalid (see [Figure 2][#2]).

![Data access by a Consumer](images/oauth/Public_3rd_party_data_retrieval.png) <a name="1"/>
_Figure 1_ - Data access by a _Consumer_

![Subscription business process](images/architecture/subscription.png) <a name="2"/>
_Figure 2_ - Notification process when token becomes invalid
