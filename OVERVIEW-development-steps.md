# Use case: Web server (with own user management)

- Database:
  - _Access Token/Secret_ pair per User
  - _Unauthorized Access Token/Secret_ pair per User
- Website:
  - Link/Button to cloud.vitadock.com/signin (and maybe cloud.vitadock.com/signup)
- Web Services:
  - Provide HTTP REST callback service
- Logic OAuth: (~300 LOC total, OAuth 1.0, standard libraries can be used if slightly modified)
  - Calculate signature 
  - Create Authorization Header
  - Call REST Services to request _Unauthorized Token/Secret_ pair
  - Redirect to Login page
- Data retrieval: (~300 LOC total)
  - Read JSON data for each module
  - ~5 general values (measurement date, note, etc.)
  - 1-3 primary values (systole, glucose, weight etc.)
  - up to 8 secondary values (target values, bmi, activity etc. etc.)

# Use case: Desktop / Mobile applications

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


Example code for a various implementations is available at [Medisana GitHub](https://github.com/Medisana/).
