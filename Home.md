Welcome to the description of the VitaDock® Online API. This API allows software developers to connect their desktop or mobile application to VitaDock® Online. Here are the major steps you need to take:

- First please take a look at the [definitions](Definitions).

- To determine the needed time and effort to implement a connection we have compiled a brief overview for the required development steps for [desktop and mobile applications](OVERVIEW-Desktop-and-mobile-applications-development-steps) as well as for [web applications](OVERVIEW-Web-Server-development-steps).

- We have also prepared some [sample code](https://github.com/Medisana/vitadock-api) (currently JAVA, we will add PHP, ObjectiveC etc. later) for you to look at.

- After you have decided to try out our API, you first need to [create a new application](Creation-of-a-new-application).

- At its heart VitaDock Online uses Open Authentication. You will need to get familiar with the [authorization flow](AUTHORIZATION-Flow) as well as the generation of the [authorization header](AUTHORIZATION-Header).

- The connection information are available at our [server description](Servers). You can communicate with the server using HTTP REST, please see the [general HTTP REST information](HTTP-REST) and the description of the [authentication interfaces](HTTP-REST-Authentication).

- Finally, after you have acquired the _Access Token_, you can start communicating data. Please get familiar with our [general data model](DATA-MODEL) and our [CardioDock](DATA-MODEL-CardioDock), [GlucoDock](DATA-MODEL-GlucoDock), [TargetScale](DATA-MODEL-TargetScale), and [ThermoDock](DATA-MODEL-ThermoDock) modules. For data transfer you can use the HTTP REST interface for [data retrieval](HTTP-REST-Data-retrieval) and [data storage](HTTP-REST-Data-storage).

- We all make small mistakes, if all fails please check out this [sample output](SAMPLE-OUTPUT-java-client-standalone) of the standalone JAVA client and compare it with the output of your own application.

- Security and trust is a big issue if you want to save or receive data from VitaDock Online. We have compiled a brief [security risk assessment](Security-Risk-Assessment) to give you an overview of the issues relating to Open Authentication.

- Besides simply transferring data to or polling for new data from VitaDock Online you can also use the monitoring URL.

- Access Tokens can become invalid, more about this issue can be found [here](AUTHORIZATION-Validity-of-Access-Tokens). 

- More advanced business processes like subscription based services require closer communication between the systems. Please check out our information about our [monitoring interface](Monitoring-interface).

In case you have any questions, feel free to contact us at [cloud@vitadock.com](mailto:cloud@vitadock.com?subject=API) :)



