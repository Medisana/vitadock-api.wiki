### Purpose
* This document is intended to reflect all publicly known web services fields that may or may not be accessible by a requesting instance, i.e. the _Consumer_. In addition it describes the steps necessary to save or retrieve data from the _VitaDock Online Server Modules._
* This document also describes all publicly known fields that may or may not be accessible by a requesting instance. Based on these fields a protocol specification is to be created to describe an interface for a 3rd party to access data. 
* The _Consumer_ can connect to the _VitaDock Online Server_ via a HTTP REST interface and query for or save data related to the _VitaDock Online Server Modules_. 
* Any access to the _VitaDock Online Server Modules_ requires an explicit agreement by the corresponding _VitaDock Online User_, i.e. owner of the data.
* Agreements by the _VitaDock Online User_ are handled by using _Access Tokens_ whose _Access Rights_ can be modified or completely revoked at any time by the _VitaDock Online User._

>
1.3	**Use Cases**
-	There are three main use cases which differ slightly in handling:
o	The _Consumer_ is a web service on a secured server and is accessed by the _VitaDock Online User_ using a browser (see Figure 1, Figure 2)
o	The _Consumer_ is a distributed program (e.g. Desktop, iPhone, Android application) and is accessed directly by the _VitaDock Online User_ (see Figure 3, Figure 4).
	In addition, an initial exchange of the _Application Token_ for a _Device Token _is required in order to identify the individual installation and prevent theft of the _Application Secret_ by means of disassembly of the distributed program.
o	The _Consumer_ is a web service on a secured server and is accessed by the _VitaDock Online User_ using a third party application with no browser capability.
	No immediate login redirection is possible so the _VitaDock Online User _has to be informed by email about the redirection link including the _Unauthorized Access Token_. 
-	If a _Consumer_ provides no callback URL (e.g. because of a lack of a web service or security restrictions) the (short) _Verifier Token _is displayed to the _VitaDock Online User_ in his browser and he has to communicate it to the _Consumer_ by other means (telephone, SMS, manual entry etc.)

[[../api-images/oauth/Public_3rd_party_website_subscription_customer_to_3rd_party.png]]