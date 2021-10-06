## Account

### Test server

* Register new account on the [test server](https://test-cloud.vitadock.online/signup).
* [Contact us](mailto:developer@medisana.zendesk.com?subject=Developer access) using your email address you have used for registration, to give your account the developer access.

### Production server

* Register new account (or login to existing account) on the [production server](https://cloud.vitadock.com/signup).
* [Contact us](mailto:developer@medisana.zendesk.com?subject=Developer access) using your email address you have used for registration. 
  - Please provide us with a short description and/or URL of your project. 
  - We are offering a chat with our software architect to discuss the implementation, feel free to ask if you are interested (usually this speeds up initial implementation).

## Administration

* Once cleared your account will have new options in the [settings / applications](https://test-cloud.vitadock.online/rights) ([production server](https://cloud.vitadock.com/rights)) view
* Here you can create a new application or manage your existing applications:
  - The _Application Name_ is mandatory.
  - _Company_, _Version Number_, _Description_, _Website URL_, _Callback URL_ and _Monitoring URL_ will be displayed to the _VitaDock Online User_ when you ask him for permission to access his data.
  - _Callback URL_ and _Monitoring URL_ will be the two main interfaces to communicate with _VitaDock Online_.
  - If no _Callback URL_ is provided then the user is displayed the _Verifier Token_ in the browser and he has to communicate it to your application by other means (telephone, SMS, manual entry etc.).
  - If no _Monitoring URL_ is provided then your application will not be notified when new data has arrived for a connected _VitaDock Online User_. Please note that you also need to setup proper _Access Rights_ to allow monitoring.
  - Check _Mobile_ if you are developing a distributed application (for PC, MAC, iPhone etc.).
  - Read and agree to the terms of use.

Confirm and ** write down _Application Token_ and _Application Secret_.** Currently it is only displayed once.

## Access rights

Finally you can setup new _Access Rights_ and assign them to your application. Please note that you have to create one _Access Right_ for each module you want to access. The defaults for _Valid_, _Amount_, _History_, _Read_, _Write_ and _Monitor_ are set for maximal access. Feel free to use lower values if needed, this increases the trust of the _VitaDock Online User_ in your system.

- **Valid**: Number of accesses until this token becomes invalid, e.g. 1 for tokens that can be used only once (use -1 if you want unlimited accesses).
- **Amount**: Number of data entries to retrieve with each access (currently limited to 100).
- **History**: Number of days to access, e.g. 30 for having access to the last 30 days (use -1 if you want to access all data).
- **Read**: Check if your application should be able to read data from the user account.
- **Write**: Check if your application should be able to execute write operations on the user account.
- **Monitor**: Check if your application should be notified using your subscription URL if there is new data on the user account.

_When all is set up you are ready to use the _Application Token_ and _Application Secret_ in your application to request permission to access a _VitaDock Online User_'s data.