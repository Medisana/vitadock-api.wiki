-	There are three main use cases which differ slightly in handling:
o	The _Consumer_ is a web service on a secured server and is accessed by the _VitaDock Online User_ using a browser (see Figure 1, Figure 2)
o	The _Consumer_ is a distributed program (e.g. Desktop, iPhone, Android application) and is accessed directly by the _VitaDock Online User_ (see Figure 3, Figure 4).
	In addition, an initial exchange of the _Application Token_ for a _Device Token _is required in order to identify the individual installation and prevent theft of the _Application Secret_ by means of disassembly of the distributed program.
o	The _Consumer_ is a web service on a secured server and is accessed by the _VitaDock Online User_ using a third party application with no browser capability.
	No immediate login redirection is possible so the _VitaDock Online User _has to be informed by email about the redirection link including the _Unauthorized Access Token_. 
-	If a _Consumer_ provides no callback URL (e.g. because of a lack of a web service or security restrictions) the (short) _Verifier Token _is displayed to the _VitaDock Online User_ in his browser and he has to communicate it to the _Consumer_ by other means (telephone, SMS, manual entry etc.)
