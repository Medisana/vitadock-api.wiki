***
Servers:

### Production server (updated 1-2 times a month)
- https://cloud.vitadock.com
- https://cloud.vitadock.com/webclient (generate sample data for production server)

### Test server (separate accounts, not connected to the production server, updated regularly)
- https://test-cloud.vitadock.online (for testing)
- https://test-cloud.vitadock.online/webclient (generate sample data for test server)

***

Welcome to the description of the VitaDock® Online API. This API allows software developers to connect their desktop or mobile application to VitaDock® Online. Here are the major steps you need to take for your implementation:

![Request permission](https://raw.github.com/wiki/Medisana/vitadock-api/images/oauth/Public_RequestPermission_small.png)

_Figure 1_ - Example for implementation within a website project

- First please take a look at the [definitions](wiki/Definitions).

- To determine the needed time and effort to implement a connection we have compiled a brief overview for the required development steps for [desktop and mobile applications](wiki/OVERVIEW-Desktop-and-mobile-applications-development-steps) as well as for [web applications](wiki/OVERVIEW-Web-Server-development-steps).

- We have also prepared some [sample code](https://github.com/Medisana/vitadock-api) (currently JAVA, we will add PHP, ObjectiveC etc. later) for you to look at.

- Check out our [webclient](https://test-cloud.vitadock.online/webclient/) to test the Open Authentication handshaking and to generate random data (currently only available for the https://test-cloud.vitadock.online test server).

- Check out this [sample output](wiki/SAMPLE-OUTPUT-java-client-standalone) of the standalone JAVA client and compare it with the output of your own application.

- After you have decided to try out our API, you first need to [create a new application](wiki/Creation-of-a-new-application).

- At its heart, VitaDock Online uses Open Authentication. You will need to get familiar with the [authorization flow](wiki/AUTHORIZATION-Flow) as well as the generation of the [authorization header](wiki/AUTHORIZATION-Header).

- The connection information is available at our [server description](wiki/Servers). You can communicate with the server using HTTP REST, please see the [general HTTP REST information](wiki/HTTP-REST) and the description of the [authentication interfaces](wiki/HTTP-REST-Authentication).

- Finally, after you have acquired the _Access Token_, you can start communicating data. Please get familiar with our [general data model](wiki/DATA-MODEL) and our [CardioDock](wiki/DATA-MODEL-CardioDock), [GlucoDock](wiki/DATA-MODEL-GlucoDock), [TargetScale](wiki/DATA-MODEL-TargetScale), and [ThermoDock](wiki/DATA-MODEL-ThermoDock) modules. For data transfer you can use the HTTP REST interface for [data retrieval](wiki/HTTP-REST-Data-retrieval) and [data storage](wiki/HTTP-REST-Data-storage).

- Security and trust are a big issue if you want to save or receive data from VitaDock Online. We have compiled a brief [security risk assessment](wiki/Security-Risk-Assessment) to give you an overview of the issues relating to Open Authentication.

- Besides simply transferring data to or polling for new data from VitaDock Online, you can also use the monitoring URL.

- Access Tokens can become invalid, more about this issue can be found [here](wiki/AUTHORIZATION-Validity-of-Access-Tokens). 

- More advanced business processes like subscription-based services require closer communication between the systems. Please check out our information about our [monitoring interface](wiki/Monitoring-interface).

[Here](http://hueniverse.com/2008/10/beginners-guide-to-oauth-part-iv-signing-requests/) is a little helper tool to calculate the OAuth Authorization header on your own.


For current status and API updates, please subscribe to our google groups:
https://groups.google.com/d/forum/vitadock-online
https://groups.google.com/d/forum/vitadock-online-api

There, we will announce current open issues, planned downtimes and planned API changes. Feel free to use these new groups to post your general or API questions.

In case you have any questions, feel free to contact us at [developer@medisanaspace.com](mailto:developer@medisanaspace.com)!

Best regards,

Jan Krause
Senior Software Developer VitaDock® Online