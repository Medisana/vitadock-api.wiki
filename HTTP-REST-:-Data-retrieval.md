
1.1	**Data Retrieval Service REST Interface**


**
****Action-Token-Resource-Return
**
Data retrieval



GET Request-_Application/Device Token_
_
__Access Token_


_
__(_signed with_ Application/Device Secret, Access Secret)_-https://cloud.vitadock.com/data/<module name >?start=<first entry number>&max=<max number of returned elements> &date_since=<return entries younger than this date >



(default values for max is 100 and for date_since is 0, i.e. both fields are optional but they still have to be included in the signature. “start” is also optional but will not be included in the calculation of the signature when not defined.)



Headers: “Accept=application/json”-[{"@<general value field of module> ":"<value>", ..., <other field of module>":"<value>", ...}]



(the entries are ordered by measurement_date, newest first [if start parameter is given: oldest first]



Data synchronization



GET request-_Application/Device Token_
_
__Access Token_


_
__(_signed with_ Application/Device Secret, Access Secret)-_https://cloud.vitadock.com/data/<module name9>/sync?start=<first entry number>&max=<max number of returned elements>&date_since=<return entries younger than this date >



(default values for max is 100 and for date_since is 0, i.e. all fields are optional but they still have to be included in the signature. “start” is also optional but will not be included in the calculation of the signature when not defined.)





Headers: “Accept=application/json”-[{"@<general value field of module>":"<value>", ..., <other field of module12>":"<value>", ...}]



(the entries are ordered by updated_date, newest first [if start parameter is given: oldest first])







Data count



GET request-_Application/Device Token_
_
__Access Token_


_
__(_signed with_ Application/Device Secret, Access Secret)-_https://cloud.vitadock.com/data/<module name9>/count?date_since=<return entries younger than this date >



(default value for date_since is 0, i.e. the field is optional but it still has to be included in the signature!)



-<integer>, e.g. 3

