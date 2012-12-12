As a third party developer you might be interested in the security measures to protect the data of the _VitaDock Online User_ and the data transfer between your application and the _VitaDock Online User_. For _VitaDock Online_ a public security risk assessment document (FMEA, _Failure Mode and Effects Analysis_) is available on request. It mainly discusses the state of the art “Open Authentication” protocol and its application for the _VitaDock Online_.

Besides a general risk assessment the FMEA also provides a number of recommendations for security on the _Consumer_ side. When starting development of a _Consumer_, be advised to follow these guidelines. While we cannot check all client implementations we might revoke your application registration if there are serious failures providing the standards given in that section. _We will provide you with an overview of best practices here shortly._

Further security measures are enacted on the side of _VitaDock Online_ (e.g. hashing of passwords), which are not publicly available. The measures satisfy standards given by large hosting companies like the German “Deutsche Telekom”.

The figures below show an overview of the security assessment of different parts of _VitaDock Online_ and its connected components. [Figure 1](#1) examines the possible threats to the server/client communication. [Figure 2](#2) examines possible problems of the user interface where the login data is entered. [Figure 3](#3) examines security threats directed at the mobile phone (or the desktop application) itself. Finally, [Figure 4](#4) examines threats to _VitaDock Online_ itself. 

* The round blue shape describe the type of attack
* The red rectangles describe the possible consequences
* The green rectangles list the implemented countermeasures that are used by _VitaDock Online_ and its components
* The diamond shape describes the level of sophistication of an attacker:

> **Amateur**: Anyone who can use a computer and might have read in a forum about a possible way to attack the system

> **Professional**: A well versed individual who put significant effort into studying the server structure and/or protocol

> **Organization**: A number of professionals with large computer power

> **Government**: Some attacks are only possible with significant resources and number of experts


***


### Security threats client / server <a name='1'/>
![Security threats client / server](images/oauth/security_threats_clientserver.png)
_Figure 1_ - Security assessment (communication)

### Security threats user interface <a name='2'/>
![Security threats user interface](images/oauth/security_threats_userinterface.png)
_Figure 2_ - Security assessment (web interface)

### Security threats mobile devices <a name='3'/>
![Security threats mobile](images/oauth/security_threats_mobile.png)
_Figure 3_ - Security assessment (distributed applications)

### Security threats server side <a name='4'/>
![Security threats server](images/oauth/security_threats_serverside.png)
_Figure 4_ - Security assessment (_VitaDock Online_)
