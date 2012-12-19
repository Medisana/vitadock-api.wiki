
1	**Getting Authorization for a Consumer**
-	To access the data on the _VitaDock Online Server_ the _Consumer_ has to acquire a so-called _Access Token_ and an _Access Secret_. This is accomplished by requesting an _Unauthorized Access_, redirecting the user to the _VitaDock Online Server _login page (within a safe browser environment) and waiting for a callback (identified by the _Unauthorized Access Token_) by the _VitaDock Online Server _when the _VitaDock Online User_ was authenticated.

>
1.1	**Overview**


-	After the application was registered the _Consumer_ can request an _Access Token/Secret._
-	Figure 6 shows an abstract view of the general architecture of the _VitaDock Online Server _and its three main components (user credentials, token management and _VitaDock_ data).
-	Figure 7 shows the steps necessary to acquire an _Access Token/Secret. _Mobile/Desktop applications need a separate step because their instance has to be registered separately 

>

>


> 
**
****Figure 7 - Steps to acquire an access token and secret**




1.1.1	**Mobile/Desktop applications**
-	_Consumers_ running on Smart Phones or as Desktop applications are potentially insecure as their _Application Token_ and _Application Secret_ can be retrieved by an _Attacker_ by disassembling the application.
-	In addition, the _VitaDock Online User_ might want to give individual _Access Rights_ for different instances of the application (e.g. allowing reading and writing with the _VitaDock_ _Application_ on his iPhone while restricting a certain _Consumer_ on his iPad to read only the last 30 entries).
-	To accomplish this, the _Consumer_ has to exchange its _Application Token_ and _Application Secret _for an individual _Device Token_ and _Device Secret_ which will then be used instead (see Figure 9 and section 9.3).
o	An _Attacker_ that has obtained the _Application Secret_ can still generate an own _Device Token_ and _Device Secret _and pose as the _Consumer_ but it will have to be separately authenticated by the _VitaDock Online User _(i.e. the _VitaDock Online User_ can only authenticate individual instances but never the corresponding application in general) and it will have no access to existing _Access Tokens._ 
o	The _Attacker _is also unable to decipher encrypted data flows or launch successful man-in-the-middle attacks somewhere along the flow.





 
**
****Figure 9 - Registration of a new device**




1.1.2	**Unauthorized Access Token**


-	Using the _Application/Device Token/Secret _the _Consumer_ can now access the _Unauthorized Access Token/Secret._
-	Figure 10 shows this request (starting with the 3rd party application/website)

>



> 
**
****Figure 10 - Request of an Unauthorized Access Token/Secret**

> 
1.1.3	**Redirect to Login **


-	After acquiring the _Unauthorized Access Token_/_Secret_ the _Consumer_ has to redirect the system browser to the login page (https://cloud.vitadock.com, see Figure 11 - Login screen)
-	The _Consumer_ MUST NOT use an insecure embedded browser which does not support a possibility for the _VitaDock Online User_ to check the validity of the page.
-	The _Consumer_ MUST NOT use an own Login screen or acquire the _VitaDock Online User_ credentials in any other way.

>

 
**
****Figure 11 - Login screen**




1.1.4	**Give device name**



When logging in using a mobile device or desktop application the first time the user has to assign a device name to the device token. Ideally the user should recognize that device name (same principle as for example with facebook when you log into your account from a new computer: The user is asked to give the device a name in order to recognize it and be able to notice break-ins by a 3rd party from a different device) when administering his access tokens. Currently this feature is disabled and the device of the user is automatically determined by the user agent.

 
1.1.5	**Access Rights**
-	After the _VitaDock Online User_ has logged in successfully, he is transferred to an access mask. In this access mask the _VitaDock Online User_ all access information about the application demanding permission to access the user’s data will be shown.
-	The _VitaDock Online User _will have the possibility to adapt the access limits/rights of the request or deny the access to the data (see Figure 12 [initial draft design is subject to change]), currently it is only possible to either allow or deny the access.
-	After the access is granted a _Verifier Token_ (together with the _Unauthorized Access Token_)_ _will be sent to the _Consumer’s _callback URL (this will be done via a redirect from the browser back to the _Application_ or the web site of the _Consumer _(see chapter 9.5)
o	If no callback URL was set up for the application then the _Verifier Token_ is displayed to the _VitaDock Online User_ on the screen.
-	If the _VitaDock Online User_ denied the request for permission the string “denied=true” (together with the _Unauthorized Access Token_) will be sent to the _Consumer’s _callback URL (this will be done via a redirect from the browser back to the _Application_ or the web site of the _Consumer_
o	If no callback URL was set up for the application then a message is displayed to the _VitaDock Online User._

>

>

> 
**
****Figure 12 - Website dialog after authentication**







1.1.6	**Acquiring the Access Token**
-	With the Verifier Token the Consumer can now request the corresponding Access Token/Secret from the _VitaDock Online Server_.
-	**This step is necessary in order to prevent the possibility for a so-called “Session Fixation Attack” where an _Attacker_ has acquired a valid _Unauthorized Access Token/Secret_.**
-	Figure 13 shows both steps (starting with the _VitaDock Online Server_)

>



 
**
****Figure 13 - Acquiring the Access Token**

>

 
