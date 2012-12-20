Welcome to the description of the VitaDock® Online API. This API allows software developers to connect their desktop or mobile application to VitaDock® Online. 


-	There are three main use cases which differ slightly in handling:
o	The _Consumer_ is a web service on a secured server and is accessed by the _VitaDock Online User_ using a browser (see Figure 1, Figure 2)
o	The _Consumer_ is a distributed program (e.g. Desktop, iPhone, Android application) and is accessed directly by the _VitaDock Online User_ (see Figure 3, Figure 4).
	In addition, an initial exchange of the _Application Token_ for a _Device Token _is required in order to identify the individual installation and prevent theft of the _Application Secret_ by means of disassembly of the distributed program.
o	The _Consumer_ is a web service on a secured server and is accessed by the _VitaDock Online User_ using a third party application with no browser capability.
	No immediate login redirection is possible so the _VitaDock Online User _has to be informed by email about the redirection link including the _Unauthorized Access Token_. 
-	If a _Consumer_ provides no callback URL (e.g. because of a lack of a web service or security restrictions) the (short) _Verifier Token _is displayed to the _VitaDock Online User_ in his browser and he has to communicate it to the _Consumer_ by other means (telephone, SMS, manual entry etc.)


**Purpose**
-	This wiki is intended to reflect all publicly known web services fields that may or may not be accessible by a requesting instance (_Consumer_). In addition it describes the steps necessary to save or retrieve data from _VitaDock Online_.
-	This document also describes all publicly known fields that may or may not be accessible by a requesting instance. Based on these fields a protocol specification is to be created to describe an interface for a 3rd party to access data. 
-	The _Consumer_ can connect to _VitaDock Online_ via a HTTP REST interface and query for or save data related to the _VitaDock Online Modules_. 
-	Any access to the _VitaDock Online Modules_ requires an explicit agreement by the corresponding _VitaDock Online User_, i.e. owner of the data.
-	Agreements by the _VitaDock Online User_ are handled by using _Access Tokens_ whose _Access Rights_ can be modified or completely revoked at any time by the _VitaDock Online User._



First please take a look at the [definitions](Definitions).

To determine the needed time and effort to implement a connection we have compiled a brief overview for the required development steps for [desktop and mobile applications](OVERVIEW-Desktop-and-mobile-applications-development-steps) as well as for [web applications](OVERVIEW-Web-Server-development-steps).

We have also prepared some [sample code](https://github.com/Medisana/vitadock-api) (currently JAVA, we will add PHP, ObjectiveC etc. later) for you to look at.

After you have decided to try out our API, you first need to [create a new application](Creation-of-a-new-application).

At its heart VitaDock Online uses Open Authentication. You will need to get familiar with the [authorization flow](AUTHORIZATION-Flow) as well as the generation of the [authorization header](AUTHORIZATION-Header).

The connection information are available at our [server description](Servers). You can communicate with the server using HTTP REST, please see the [general HTTP REST information](HTTP-REST) and the description of the [authentication interfaces](HTTP-REST-Authentication).

Finally, after you have acquired the _Access Token_, you can start communicating data. Please get familiar with our [general data model](DATA-MODEL) and our [CardioDock](DATA-MODEL-CardioDock), [GlucoDock](DATA-MODEL-GlucoDock), [TargetScale](DATA-MODEL-TargetScale), and [ThermoDock](DATA-MODEL-ThermoDock) modules. For data transfer you can use the HTTP REST interface for [data retrieval](HTTP-REST-Data-retrieval) and [data storage](HTTP-REST-Data-storage).

We all make small mistakes, if all fails please check out this [sample output](SAMPLE-OUTPUT-java-client-standalone) of the standalone JAVA client and compare it with the output of your own application.

Security and trust is a big issue if you want to save or receive data from VitaDock Online. We have compiled a brief [security risk assessment](Security-Risk-Assessment) to give you an overview of the issues relating to Open Authentication.

Besides simply transferring data to or polling for new data from VitaDock Online you can also use the monitoring URL.

Access Tokens can become invalid, more about this issue can be found [here](AUTHORIZATION-Validity-of-Access-Tokens). 

More advanced business processes like subscription based services require closer communication between the systems. Please check out our information about our (monitoring interface)[Monitoring-interface].






