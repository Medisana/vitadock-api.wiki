# Server architecture

### General overview

Connection to VitaDock Online is made through three entry points:

* Web Interface **/**
* Authentication Service **/auth**
* Data Service **/data**

### Test server

The test server is the most-up-to-date server with easy debugging capabilities on our sides and easy access for developers. Use this server first for initial testing and then move on to the production server. Please note that (due to regular updates) the server might go down sometimes.

* **https://vitacloud.medisanaspace.com**
* **https://vitacloud.medisanaspace.com/auth**
* **https://vitacloud.medisanaspace.com/data**

_Please note that the data on these servers are potentially unsafe due to frequent untested updates. Do **not** store real data on the test servers._

### Production server

The production server is updated about twice each month and has advanced security measurements in place. Invalid accesses will quickly lead to a temporary ban of the IP address.

* **https://cloud.vitadock.com**
* **https://cloud.vitadock.com/auth**
* **https://cloud.vitadock.com/data**