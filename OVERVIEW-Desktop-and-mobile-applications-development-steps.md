***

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

### Permission request mobile / desktop application
![Request mobile permission](images/oauth/Public_RequestMobilePermission.png) <a name="1"/>
_Figure 1_ - Data access with a mobile / desktop application

### Data transfer mobile / desktop application
![Request mobile data](images/oauth/Public_RequestMobileData.png) <a name="2"/>
_Figure 2_ - Request permission with a mobile / desktop application

Example code for a various implementations is available at [Medisana GitHub](https://github.com/Medisana/).
