# Monitoring

When registering a new _Application_ the owner can specify a _Monitoring URL_. After new data was transmitted to a _VitaDock Online User_ account with an _Access Token_ with an _Access Right_ that allows monitoring for that _VitaDock Online Module_ a monitoring event is executed. There, _VitaDock Online_ checks all _Access Tokens_ of the _VitaDock Online User_ and selects those that 

* have an _Access Right_ for the _VitaDock Online Module_ in question,
* have read access and
* allow monitoring.

If multiple valid and suitable _Access Tokens_ were found for an _Application_ then only the most recent one will be used for this _Application_.

After that, all the _Monitoring URLs_ of the corresponding _Applications_ of the selected _Access Tokens_ are called with a signed GET request (i.e. _VitaDock Online_ attaches a signed _Authorization Header_ just as the _Consumer_ usually does with requests to _VitaDock Online_). This way the _Consumer_ can check the validity of the request and determine which user account on his side needs to be synchronized with _VitaDock Online_. This can be done by the _Consumer_ by searching through his user database for the connected _Access Token_. See [Figure 1](#1) for a diagram of the process.

> Please note that _Access Tokens_ are only for identifying the user on the part of the _Consumer_ and might already be invalid (e.g. it reached its maximum number of read accesses, the user has changed his password or the user has revoked the access rights from your application in the meantime). It is up to your application to check if there is an _401 Not Authorized_ error when accessing _VitaDock Online_ and redirect the user to the login/permission request page.

_Be advised that the push/subscription functionality currently only works in connection with a Consumer providing a web service (i.e. a running server with a real URL). Later versions will support the Apple Push Notification service, email notification and SMS notification._


# Unsubscription (partly under construction, March 2013)

Invalidating an _Access Token_ can be done from two sides. You can invalidate (delete) the _Access Token_ in your database and stop synchronizing with _VitaDock Online_ or the user (or _VitaDock Online_) can invalidate the _Access Token_ on the server side. For the former case you are advised to call _VitaDock Online_ yourself to invalidate the _Access Token_, for the latter case, instead of waiting for a 401 error to occur, you can add a service to your _Monitoring URL_. This service is called whenever the _Access Token_ becomes invalid on the _VitaDock Online_ side.

TODO under construction
See [Figure 2](#2) for a diagram of the process.


***

# Subscription process <a name="1" />

![Subscription business process](images/architecture/subscription.png) 
_Figure 1_ - Subscription process

***

# Unsubscription process <a name="2" />

![Unsubscription business process](images/architecture/unsubscription.png)
_Figure 2_ - Unsubscription process
