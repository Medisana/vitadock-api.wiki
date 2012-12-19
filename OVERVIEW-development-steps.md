***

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

- Database
  - _Access Token/Secret_ pair per User
  - _Unauthorized Access Token/Secret_ pair per User
- Web Services:
  - Register URL scheme (e.g. myapp://) and provide REST callback service OR
  - Leave _callback URL_ blank and ask the User for the _Verification Token_

- Logic OAuth: (~300 LOC total, OAuth 1.0, standard libraries can be used if slightly modified)
  - Calculate signature 
  - Create Authorization Header
  - Call REST Service to register device
  - Call REST Services to request _Unauthorized Token/Secret_ pair
  - Redirect to Login page (system browser!)
- Data retrieval: (~300 LOC total)
  - Read JSON data for each module
  - ~5 general values (measurement date, note, etc.)
  - 1-3 primary values (systole, glucose, weight etc.)
  - up to 8 secondary values (target values, bmi, activity etc. etc.)


Example code for a various implementations is available at [Medisana GitHub](https://github.com/Medisana/).
