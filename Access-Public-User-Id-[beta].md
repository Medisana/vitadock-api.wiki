The server can return a unique public user id that remains constant and unique for each user / application combination. The following interface can be used to retrieve it:

<table>
<tr>
<td><b>Action</b></td><td><b>Token</b></td><td><b>Resource</b></td><td><b>Return</b></td></tr>
<tr>
<td><b>Retrieve public user id</b><br /><br />
GET request</td><td><i>Application/Device Token<br />
Access Token</i><br /><br />
(signed with <i>Application/Device Secret, Access Secret</i>)</td>

<td>
https://cloud.vitadock.com/auth/publicuser
</td>

<td>
[id]
</td>

</tr>

</table>


Optionally, multiple applications can share a common user id. This allows easy identification and inter-application communication. The connection between applications have to be configured by our support team, please contact cloud@vitadock.com for assistance.