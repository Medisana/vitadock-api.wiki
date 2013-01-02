<table>
<tr><td><b>Action</td><td>Token</td><td>Resource</td><td>Return</td></tr>
<tr><td><b>Data retrieval</b><br /><br />



GET Request</td><td><i>Application/Device Token<br />
Access Token</i><br />
(signed with <i>Application/Device Secret, Access Secret</i>)</td>
<td>https://cloud.vitadock.com/data/[module name]?start=[first entry number]&max=[max number of returned elements]&date_since=[return entries younger than this date]<br /><br />
(default values for max is 100 and for date_since is 0, i.e. both fields are optional but they still have to be included in the signature. "start" is also optional but will not be included in the calculation of the signature when not defined.)<br /><br />
Headers: "Accept=application/json"</td>
<td>[{"@<general value field of module> ":"<value>", ..., <other field of module>":"<value>", ...}]<br /><br />
(the entries are ordered by measurement_date, newest first [if start parameter is given: oldest first]</td>
</tr>

<tr><td><b>Data synchronization</b><br /><br />
GET request</td><td><i>Application/Device Token<br />
Access Token</i><br /><br />
(signed with <i>Application/Device Secret, Access Secret</i>)</td>
<td>https://cloud.vitadock.com/data/[module name]/sync?start=[first entry number]&max=[max number of returned elements]&date_since=[return entries younger than this date]<br /><br />
(default values for max is 100 and for date_since is 0, i.e. all fields are optional but they still have to be included in the signature. "start" is also optional but will not be included in the calculation of the signature when not defined.)<br /><br />
Headers: "Accept=application/json"</td>
<td>[{"@<general value field of module>":"<value>", ..., <other field of module12>":"<value>", ...}]<br /><br />
(the entries are ordered by updated_date, newest first [if start parameter is given: oldest first])</td></tr>
<tr><td><b>Data count</b><br /><br />
GET request</td><td><i>Application/Device Token<br />
Access Token</i><br /><br />
(signed with <i>Application/Device Secret, Access Secret</i>)</td>
<td>https://cloud.vitadock.com/data/[module name]/count?date_since=[return entries younger than this date]<br /><br />
(default value for date_since is 0, i.e. the field is optional but it still has to be included in the signature!)</td>
<td>[integer], e.g. "3"</td>
</tr>
</table>

Please note:

- For module fields please see wiki pages about the DATA MODEL 
- module name is one of the following: "cardiodocks", "glucodockglucoses", "glucodockinsulins", "glucodockmeals", "targetscales" or "thermodocks"
- Your application should check incoming requests on your callback and subscription URL for proper Authorization Headers. This way you can ensure that the data comes from an authorized source and no third party abuses your service.
- *module_id* refers to one of the following: 0:Cardiodock,  1:Glucodock (glucose), 2: Glucodock (insulin), 3: Glucodock (meal), 4: Targetscale, 5: Thermodock


