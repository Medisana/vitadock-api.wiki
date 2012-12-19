1.1	**Authentication REST Interface**


**
****Action-Token-Resource-Return
**
Register desktop/mobile application



POST request-_Application Token_


_
__(_signed with_ Application Secret)_-https://cloud.vitadock.com/auth/devices


**
****Additional Header parameter:**

device_id=<internal hardware id> -oauth_token=ab3cd9j4ks73hf7g&oauth_token_secret=xyz4992k83j47x0b

Request unauthorized access token



POST request-_Application/Device Token_


_
__(_signed with_ Application/Device Secret)_-https://cloud.vitadock.com/auth/unauthorizedaccesses-oauth_token=ab3cd9j4ks73hf7g&oauth_token_secret=xyz4992k83j47x0b 

Request authorized access token



POST request-_Application/Device Token_
_
__Unauthorized Access Token_
_
__Verifier Token_
_
__Unauthorized _


_
__(_signed with_ Application/Device Secret,Unauthorized  Access Secret)-_https://cloud.vitadock.com/auth/accesses/verify-oauth_token=ab3cd9j4ks73hf7g&oauth_token_secret=xyz4992k83j47x0b

Invalidate access token



POST  Request-_Application/Device Token_
_
__Access Token _


_
__(signed with Application/Device Secret, Access Secret)-_https://cloud.vitadock.com/auth/accesses/logout--



 
**Authentication WEB Interface
****
****Action-Access Mode-Resource-Return
**
Redirect Browser to Login page



GET Request-_Unauthorized Access Token _


_
__(unsigned)-_https://cloud.vitadock.com/desiredaccessrights/request?oauth_token=<Unauthorized Access Token>--



(After the user has logged in and given permission, the server will do a GET Request on the callback URL of the application that was configured on the web interface)



Redirect Browser to Sign Up page



GET Request-_Unauthorized Access Token _


_
__(unsigned)-_https://cloud.vitadock.com/signup?oauth_token=<Unauthorized Access Token>--



(After the user has registered, activated his email address, logged in and given permission, the server will do a GET Request on the callback URL of the application that was configured on the web interface)


**Authentication Interface on the 3rd party application
****
****Action-Token-Resource-Return
**
Receive verifier token



GET Request-_Unauthorized Access Token_
_
__Verifier Token_


_
__(unsigned, might be signed in future versions)-_<callback URL of application>?oauth_token=<Unauthorized Access Token>&oauth_verifier=<Verifier Token>--

Receive notification about a denied permission request



GET Request-_Unauthorized Access Token_
_
__Verifier Token_


_
__(unsigned, might be signed in future versions)-_<callback URL of application>?oauth_token=<Unauthorized Access Token>&deny=true--

>
1.2	**Optional Subscription (Push) Interface on the 3rd party application **


**
****Action-Token-Resource-Return
**
Receive Push notification



GET Request-_Access Token_


_
__(signed with Application/Device Secret, Access Secret) -_<subscription URL of application>? module_id=<id of the affected module> 

 

(The request contains the authorization header signed by the _VitaDock Online Server_ which can be used by the Consumer to identify the user (oauth_token in the Authorization header) and (optionally) to verify the origin of the request)--
 
