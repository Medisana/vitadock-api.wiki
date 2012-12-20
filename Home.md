Welcome to the description of the VitaDock® Online API. This API allows software developers to connect their desktop or mobile application to VitaDock® Online. 


First please take a look at the [definitions](Definitions).

The connection information are available at our [Servers](Servers) description.

To determine the needed time and effort to implement a connection we have compiled a brief [overview](OVERVIEW-development-steps) of the required development steps.


<div id="wiki-content" class="has_rightbar">
  <div class="markdown-body">
  <ul>
    <li>
      <strong><a href="/Medisana/vitadock-api/wiki/AUTHORIZATION-Flow">AUTHORIZATION Flow</a></strong>
    </li>
    <li>
      <strong><a href="/Medisana/vitadock-api/wiki/AUTHORIZATION-Header">AUTHORIZATION Header</a></strong>
    </li>
    <li>

Access Tokens can become invalid, more about this issue can be found [here](AUTHORIZATION-Validity-of-Access-Tokens).

After you have decided to try out our API, you first need to [create a new application](Creation-of-a-new-application).

Finally, after you have acquired the _Access Token_, you can start communicating data. Please get familiar with our [general data model](DATA-MODEL) and our [CardioDock](DATA-MODEL-CardioDock), [GlucoDock](DATA-MODEL-GlucoDock), [TargetScale](DATA-MODEL-TargetScale), and [ThermoDock](DATA-MODEL-ThermoDock) modules.


    <li>
      <strong><a href="/Medisana/vitadock-api/wiki/HTTP-REST">HTTP REST</a></strong>
    </li>
    <li>
      <strong><a href="/Medisana/vitadock-api/wiki/HTTP-REST-Authentication">HTTP REST Authentication</a></strong>
    </li>
    <li>
      <strong><a href="/Medisana/vitadock-api/wiki/HTTP-REST-Data-retrieval">HTTP REST Data retrieval</a></strong>
    </li>
    <li>
      <strong><a href="/Medisana/vitadock-api/wiki/HTTP-REST-Data-storage">HTTP REST Data storage</a></strong>
    </li>
    <li>
      <strong><a href="/Medisana/vitadock-api/wiki/Mobile-and-Desktop-Applications">Mobile and Desktop Applications</a></strong>
    </li>
    <li>
      <strong><a href="/Medisana/vitadock-api/wiki/Monitoring-interface">Monitoring interface</a></strong>
    </li>
    <li>

    </li>
    <li>

We all make small mistakes, if all fails please check out this [sample output](SAMPLE-OUTPUT-java-client-standalone) of the standalone JAVA client and compare it with the output of your own application.

Security and trust is a big issue if you want to save or receive data from VitaDock Online. We have compiled a brief [security risk assessment](Security-Risk-Assessment) to give you an overview of the issues relating to Open Authentication.

Business processes like subscription based services require closer communication between the systems. Please check out our future plans for an 

      <strong><a href="/Medisana/vitadock-api/wiki/Unsubscription-(business-process)">Unsubscription (business process)</a></strong>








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

