1.1	**Data Storage Service REST Interface**


**
****Action-Token-Resource-Return
**
Data store



POST Request

-_Application/Device Token_
_
__Access Token_


_
__(_signed with_ Application/Device Secret, Access Secret)_-https://cloud.vitadock.com/data/<module name9>?<field of module> =<value>&<other field of module>=<value>&...



(**no** fields are optional except the id field. If the id field is specified then the server looks for an existing entry to update it with the given values)-<id of the generated entry>

Data store (multiple entries)



POST Request-_Application/Device Token_
_
__Access Token_


_
__(_signed with_ Application/Device Secret, Access Secret)_-https://cloud.vitadock.com/data/<module name9>/array



Headers: “Accept=application/json”



(data is stored in a JSON array in the POST data, name of the array is <module name>, e.g. [{"measurementDate":"03/14/12 11:39:22 PM","activityStatus":"0","bodyTemperature":37.2,"bodyTemperatureTargetMax":0.0,"bodyTemperatureTargetMin":0.0,"mood":"0"}] ) 



(**no** fields are optional except the id field. If the id field is specified then the server looks for an existing entry to update it with the given values)-["<id of the generated entry >","<id of the generated entry>", …]



(the sequence of returned IDs is the same as the sequence in the POSTed JSON array that was sent to the server)

Data removal



POST Request-_Application/Device Token_
_
__Access Token_


_
__(_signed with_ Application/Device Secret, Access Secret)_-https://cloud.vitadock.com/data/<module name9>/delete?id=<id returned by a get request>

- -

Data removal

(multiple entries)



POST Request-_Application/Device Token_
_
__Access Token_


_
__(_signed with_ Application/Device Secret, Access Secret)_-https://cloud.vitadock.com/data/<module name9>/delete/array



(data is stored in a JSON array in the POST data, name of the array is <module name>, e.g. ["<id of the entry to be deleted>","<id of the entry to be deleted", …]

- -

Data store (Random value)



POST Request-_Application/Device Token_
_
__Access Token_


_
__(_signed with_ Application/Device Secret, Access Secret)_-https://cloud.vitadock.com/data/<module name9>/generate



(generates a random entry for the specified module – for testing purposes)-<id of the generated entry>

>
**
****> 
**
