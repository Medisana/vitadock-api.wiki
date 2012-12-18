1	**Overview development**
1.1	**Required development steps (Server)**
-	Database:
o	Access Token/Secret per User
o	Unauthorized Access Token/Secret per User
-	Website:
o	Link/Button to VitaDock.com
-	Web Services:
o	Provide REST callback service
-	Logic: (~300 LOC total)
o	Calculate signature (OAuth 1.0a)
	Twitter, Vimeo, Withings, ...
o	Create Authorization Header (OAuth 1.0a)
o	Call REST Services to request Tokens
o	Redirect to Login page
-	Data retrieval: (~300 LOC total)
o	Read JSON data for each module
	~5 general values (measurement date, note, etc.)
	1-3 primary values (systole, glucose, weight etc.)
	up to 8 secondary values (target values, bmi etc.)


_
__Example code for (Java) client will be provided to speed up integration and development._
_
__ 
_
1.2	**Required development steps (Mobile)**
-	Database
o	Access Token/Secret per User
o	Unauthorized Access Token/Secret per User
-	Web Services:
o	Register iPhone URL scheme
o	Provide REST callback service
-	Logic: (~300 LOC total)
o	Calculate signature (OAuth 1.0a)
	Twitter, Vimeo, Withings, ...
o	Create Authorization Header (OAuth 1.0a)
o	Call REST Service to register device
o	Call REST Services to request Tokens
o	Redirect to Login page (system browser!)
-	Data retrieval: (~300 LOC total)
o	Read JSON data for each module
	~5 general values (measurement date, note, etc.)
	1-3 primary values (systole, glucose, weight etc.)
	up to 8 secondary values (target values, bmi etc.)


_
__Example code for (Android, iPhone) client will be provided to speed up integration and development._

 
