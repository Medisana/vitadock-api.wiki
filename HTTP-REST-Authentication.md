<table>
<tr>
<td><b>Action</b></td><td><b>Token</b></td><td><b>Resource</b></td><td><b>Return</b></td></tr>
<tr>
<td><b>Register desktop/mobile application</b><br /><br />
POST request</td><td><i>Application Token</i><br /><br /> 
(signed with <i>Application Secret</i>)</td>

<td>
https://cloud.vitadock.com/auth/devices<br /><br />
<b>Additional Header parameter:</b><br />
device_id=[internal hardware id]
</td>

<td>
oauth_token=[token]&oauth_token_secret=[secret]
</td>

</tr>

<tr>
<td><b>Generate a unique device id (not necessary for the server, only if needed on the client side)</b><br /><br />
GET request</td><td></td>

<td>
https://cloud.vitadock.com/auth/devices/generate<br /><br />
<b>Additional Header parameter:</b><br />
<i>type=[internally configured device type]</i></td>
<td>
[unique device id]
</td>

</tr>



<tr>
<td><b>Check if device id is already taken</b><br /><br />
GET request</td><td></td>

<td>
https://cloud.vitadock.com/auth/devices/check<br /><br />
<b>Additional URL parameter:</b><br />
device_id=[internal hardware id]
</td>

<td>
[id] (or null + 400 error if device id is already taken)
</td>

</tr>

<tr>
<td><b>Generate a unique device id (not necessary for the server, only if needed on the client side)</b><br /><br />
GET request</td><td></td>

<td>
https://cloud.vitadock.com/auth/devices/generate<br /><br />
<b>Additional URL parameter:</b><br />
<i>type=[internally configured device type]</i></td>
<td>
[unique device id]
</td>

</tr>








<tr>
<td><b>Request unauthorized access token</b><br /><br />
POST request
</td>
<td><i>Application/Device Token</i><br /><br />
(signed with <i>Application/Device Secret</i>)
</td>
<td>https://cloud.vitadock.com/auth/unauthorizedaccesses</td>

<td>oauth_token=[token]&oauth_token_secret=[secret]
</td>
</tr>

<tr>
<td><b>Request authorized access token</b><br /><br />
POST request
</td>

<td><i>Application/Device Token<br />
Unauthorized Access Token<br />
Verifier Token</i><br /><br />
(signed with <i>Application/Device Secret, Unauthorized Access Secret</i>)
</td>

<td>https://cloud.vitadock.com/auth/accesses/verify</td>

<td>oauth_token=[token]&oauth_token_secret=[secret]
</td>

</tr>

<tr>
<td><b>Invalidate access token</b><br /><br />
POST  Request
</td>
<td>
<i>Application/Device Token<br />
Access Token</i><br /><br />
(signed with <i>Application/Device Secret, Access Secret</i>)</td>
<td>https://cloud.vitadock.com/auth/accesses/logout</td>
<td></td>
</tr>

<tr>
<td><b>Redirect browser to login page</b><br /><br />
GET Request</td>
<td><i>Unauthorized Access Token</i><br /><br />
(unsigned)</td>
<td>https://cloud.vitadock.com/desiredaccessrights/request?oauth_token=[<i>Unauthorized Access Token</i>]</td>
<td>-<br /><br />
(After the user has logged in and given permission, the server will do a GET Request on the callback URL of the application that was configured on the web interface)
</td>
</tr>

<tr>
<td><b>Redirect browser to signup page</b><br /><br />
GET Request</td>
<td><i>Unauthorized Access Token</i><br /><br />
(unsigned)</td>
<td>https://cloud.vitadock.com/signup?oauth_token=[<i>Unauthorized Access Token</i>]</td>
<td>-<br /><br />
(After the user has registered, activated his email address, logged in and given permission, the server will do a GET Request on the callback URL of the application that was configured on the web interface)
</td>
</tr>

<tr>
<td><b>Receive verifier token</b><br /><br />
GET Request</td>
<td><i>Unauthorized Access Token</i><br /><i>Verifier Token</i><br /><br />
(unsigned, might be signed in future versions)</td><td>[callback URL of your application]?oauth_token=[<i>Unauthorized Access Token</i>]&oauth_verifier=[<i>Verifier Token</i>]</td>
<td>-</td>
</tr>

<tr><td><b>Receive notification about a denied permission request</b><br /><br />
GET Request</td>
<td><i>Unauthorized Access Token</i><br />
<i>Verifier Token</i><br /><br />
(unsigned, might be signed in future versions)</td>
<td>[callback URL of your application]?oauth_token=[<i>Unauthorized Access Token</i>]&deny=true</td>
<td>-</td>
</tr>

<tr><td><b>Receive push notification</b><br /><br />
GET Request</td>
<td><i>Access Token</i><br /><br />
(signed with <i>Application/Device Secret, Access Secret</i>)</td>
<td>[subscription URL of your application]?module_id=[id of the affected module]<br /><br /> 

(The request contains the authorization header signed by the _VitaDock Online Server_ which can be used by the Consumer to identify the user (oauth_token in the Authorization header) and (optionally) to verify the origin of the request)</td>
<td>-</td>
</tr>
 

</table>

Please note:

- For module fields please see wiki pages about the DATA MODEL 
- module name is one of the following: "cardiodocks", "glucodockglucoses", "glucodockinsulins", "glucodockmeals", "targetscales" or "thermodocks"
- Your application should check incoming requests on your callback and subscription URL for proper Authorization Headers. This way you can ensure that the data comes from an authorized source and no third party abuses your service.
- *module_id* refers to one of the following: 0:Cardiodock,  1:Glucodock (glucose), 2: Glucodock (insulin), 3: Glucodock (meal), 4: Targetscale, 5: Thermodock