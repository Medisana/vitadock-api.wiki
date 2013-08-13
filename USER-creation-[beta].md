An application can create new users automatically. Instead of redirecting to a login page you simply do a POST against `desiredaccessrights/request` with an _Unauthorized Access Token_ and the user details in the header. You will then receive your verifier token on your callback URL and can proceed as usual _[or directly in the response if you haven't set up a callback URL for the application]_.<br />


<table>
<tr>
<td><b>Action</b></td><td><b>Token</b></td><td><b>Resource</b></td><td><b>Return</b></td></tr>
<tr>
<td><b>Create User</b><br /><br />
POST Request</td>
<td><i>Unauthorized Access Token</i><br /><br />
(unsigned)</td>
<td>https://cloud.vitadock.com/desiredaccessrights/request?oauth_token=[<i>Unauthorized Access Token</i>]<br /><br />
<b>Additional Header parameter:</b><br />
email=[email of user]<br />
password=[password of user]<br />
locale=[locale of user]
</td>
<td>-<br /><br />
(The server will do a GET Request on the callback URL of the application that was configured on the web interface.)
</td>
</tr>
</table>