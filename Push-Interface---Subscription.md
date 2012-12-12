When registering a new _Application_ the owner can specify a subscription callback URL. After new data was transmitted to a _VitaDock Online User_ account _VitaDock Online_ checks all of his _Access Tokens_ if he
* has an _Access Right_ for the _VitaDock Online Module_ in question,
* has read access and 
* allows subscriptions. 

If multiple valid and suitable _Access Tokens_ were found then the most recent one will be returned.

After that, all the subscription callback URLs of the corresponding _Applications_ of the selected _Access Tokens_ are called with a signed GET request (i.e. _VitaDock Online_ attaches a signed _Authorization Header_ just as the _Consumer_ usually does with requests to _VitaDock Online_). This way the _Consumer_ can check the validity of the request and determine which user account on his side needs to be synchronized with _VitaDock Online_. This can be done by the _Consumer_ by searching through his user database for the connected _Access Token_.

> Please note that _Access Tokens_ are only for identifying the user on the part of the _Consumer_ and might already be invalid (e.g. it reached its maximum number of read accesses, the user has changed his password or the user has revoked the access rights from your application in the meantime). It is up to your application to check if there is an 401 Not Authorized error when accessing _VitaDock Online_ and redirect the user to the login/permission request page.

_Be advised that the push/subscription functionality currently only works in connection with a _Consumer_ providing a web service (i.e. a running server with a real URL). Later versions will support the Apple Push Notification service, email notification and SMS notification._
