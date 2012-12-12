:# '''Purpose'''
* This document is intended to reflect all publicly known web services fields that may or may not be accessible by a requesting instance (''Consumer''). In addition it describes the steps necessary to save or retrieve data from the ''VitaDock<sup>®</sup> Online Server Modules.''
* This document also describes all publicly known fields that may or may not be accessible by a requesting instance. Based on these fields a protocol specification is to be created to describe an interface for a 3rd party to access data. 
* The ''Consumer'' can connect to the ''VitaDock<sup>®</sup> Online Server'' via a HTTP REST interface and query for or save data related to the ''VitaDock<sup>®</sup> Online Server Modules''. 
* Any access to the ''VitaDock<sup>®</sup> Online Server Modules'' requires an explicit agreement by the corresponding ''VitaDock<sup>®</sup> Online User'', i.e. owner of the data.
* Agreements by the ''VitaDock<sup>®</sup> Online User'' are handled by using ''Access Tokens'' whose ''Access Rights'' can be modified or completely revoked at any time by the ''VitaDock<sup>®</sup> Online User.''


:# '''Use Cases'''
* There are three main use cases which differ slightly in handling:
** The ''Consumer'' is a web service on a secured server and is accessed by the ''VitaDock<sup>®</sup> Online User'' using a browser (see Figure 1, Figure 2)
** The ''Consumer'' is a distributed program (e.g. Desktop, iPhone, Android application) and is accessed directly by the ''VitaDock<sup>®</sup> Online User'' (see Figure 3, Figure 4).
*** In addition, an initial exchange of the ''Application Token'' for a ''Device Token ''is required in order to identify the individual installation and prevent theft of the ''Application Secret'' by means of disassembly of the distributed program.
** The ''Consumer'' is a web service on a secured server and is accessed by the ''VitaDock<sup>®</sup> Online User'' using a third party application with no browser capability.
*** No immediate login redirection is possible so the ''VitaDock<sup>®</sup> Online User ''has to be informed by email about the redirection link including the ''Unauthorized Access Token''. 
* If a ''Consumer'' provides no callback URL (e.g. because of a lack of a web service or security restrictions) the (short) ''Verifier Token ''is displayed to the ''VitaDock<sup>®</sup> Online User'' in his browser and he has to communicate it to the ''Consumer'' by other means (telephone, SMS, manual entry etc.)

*# '''Scope'''
This Service Platform data model is applicable for all phases of the Medisana ''VitaDock<sup>®</sup> Online Server'' software development.


:# '''Security Risk Assessment'''

As a third party developer you might be interested in the security measures to protect the data of the ''VitaDock<sup>®</sup> Online User ''and the data transfer between your application and the ''VitaDock<sup>®</sup> Online User''. For the ''VitaDock<sup>®</sup> Online Server'' project a public security risk assessment document (FMEA, ''Failure Mode and Effects Analysis'') is available on request. It mainly discusses the state of the art â€œOpen Authenticationâ€ protocol and its application for the ''VitaDock<sup>®</sup> Online Server.''



Besides a general risk assessment the FMEA also provides a number of recommendations for security on the ''Consumer'' side. When starting development of a ''Consumer'', be advised to follow these guidelines. While we cannot check all client implementations we might revoke your application registration if there are serious failures providing the standards given in that section.



Further security measures are enacted on the side of the ''VitaDock<sup>®</sup> Online Server ''(e.g. hashing of passwords), which are not publicly available. The measures will satisfy standards given by large hosting companies like the German â€œDeutsche Telekomâ€.
