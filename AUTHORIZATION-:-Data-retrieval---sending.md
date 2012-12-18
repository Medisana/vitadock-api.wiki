1.1.1	**Data Access**


-	With the _Access Token/Secret _the _Consumer_ can now access the data connected to the _VitaDock Online User _from the _VitaDock Online Server_.
-	Figure 14 shows a possible implementation of the _Consumer _where it checks whether the _Access Token_ is still valid and asks the _VitaDock Online User_ for a new authentication if necessary.
-	Please note that _Access Tokens _can become invalid for a number of reasons:
o	The_ VitaDock Online User _has revoked the permission by logging into the _VitaDock Online Server_ and unmarked the corresponding entry of your _Application._
o	The _Access Token_ was set only to a limited number of accesses.
o	The _VitaDock Online User_ has changed his password.
o	Other security reasons (e.g. no use for many months, major security update etc.)

>

> 

 
**
****Figure 14 - Data access by a _Consumer_**


