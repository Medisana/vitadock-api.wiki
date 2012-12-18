1	**Authorization Header**
1.1	**Introduction**
-	Many requests demand an authorization header consisting of several parameters. The following sections describe how to build and sign the header with a secret.
-	All HTTP requests with an Authorization Header need to be
o	single-part
o	Content-Type: application/x-www-form-urlencoded
o	Content-Type: application/json;charset=utf-8
	(For JSON array calls)
-	The Authorization header has to start with “OAuth”

>
1.2	**Parameter encoding**
-	parameter names and values are case sensitive
-	parameters must not appear more than once per request, and are required unless otherwise noted
-	hexadecimal characters in encodings must be upper case 
-	text names and values must be encoded as UTF-8 octets before percent-encoding them per RFC3629 
-	all characters except ([A-Z,a-z,0-9,’-‘,’.’,’_’,’~’]) must be encoded
-	There are libraries that implement parameter encoding (e.g. URLEncode)
o	**Please note** that existing implementations/libraries might differ, for example some libraries do not encode apostrophe (‘) into %27
-	**Example**: “I’m sick”
o	“I%27m+sick”

>
1.3	**Signing**
-	Some of the requests have to be signed with a secret. 
-	The signature becomes part of the OAuth Authorization header (see section 5.4).
-	The signature is constructed from a number of parameters of the HTTP Request (the signature base string, see section 5.3.4) and encrypted using a secret string only known to the _Consumer_ and _VitaDock Online Server _(see section 5.3.5). 
o	The parameters include a timestamp and a random string (see section 5.3.1) to ensure the uniqueness of the call.
	This way the _VitaDock Online Server_ can establish that the request comes from a trusted source by preventing a _Man-in-the-Middle Attack _where the _Attacker_ simply repeats the call he has intercepted.

>
1.3.1	**  Nonce and Timestamp**
-	Unless otherwise specified by the _VitaDock Online Server_, the timestamp is expressed in the number of seconds since January 1, 1970 00:00:00 GMT. 
-	The timestamp value MUST be a positive integer and MUST be equal or greater than the timestamp used in previous requests.  
-	A timestamp in the request reduces the possibility that old requests reused and repeated. This way an _Attacker_ has only little time to act. 
-	The _Consumer_ MUST then generate a Nonce value that is unique for all requests with that timestamp.
-	A nonce is a random string (UUID), uniquely generated for each request. 
-	The nonce allows the _VitaDock Online Server_ to verify that a request has never been made before and helps prevent replay attacks when requests are made over a non-secure channel (such as HTTP). 
1.3.2	**Construct Request URL**
-	The Signature Base String includes the request absolute URL, tying the signature to a specific endpoint. The URL used in the Signature Base String MUST include the scheme, authority, and path, and MUST exclude the query and fragment as defined by [RFC3986] section 3. 
-	The URL scheme and authority MUST be lowercase and include the port number; http default port 80 and https default port 443 MUST be excluded. 
-	Finally the string is encoded according to section 5.2
-	**Example:** 
o	The  request 
	HTTP://Example.com:80/resource?id=123
o	Is included in the Signature Base String as: 
	http%3A%2F%2Fexample.com%2Fresource
1.3.3	**Base Parameter String**
-	The parameters are normalized into a single string as follows: 
o	HTTP parameters are sorted by name, using lexicographical byte value ordering. If two or more parameters share the same name, they are sorted by their value. For example: a=1, c=hi%20there, f=25, f=50, f=a, z=p, z=t
o	All parameters are concatenated in their sorted order into a single string. For each parameter, the name is separated from the corresponding value by an ‘=’ character (ASCII code 61), even if the value is empty. Each name-value pair is separated by an ‘&’ character (ASCII code 38).
o	The following parameters are used (**ordered alphabetically!**):
	date_since
•	(optional for loading/syncing entries)
	id
•	(for deleting entries)
	max
•	(optional for loading/syncing entries)
	oauth_consumer_key
•	_Application Token_ or
•	_Device Token_ respectively
	oauth_nonce
	oauth_signature_method
	oauth_timestamp
	oauth_token
•	_Unauthorized Access Token_ – for Request Access POSTs
•	_Access Token – for _Request Data GETs/POSTs
	oauth_verifier
•	_Verifier Token _– for Request Access POSTs
	oauth_version
•	optional, can be omitted for current version (1.0a)
	start
•	(optional for loading/syncing entries)
	Additional parameters in the HTTP POST request body (i.e. parameters from the URL)
o	JSON encoded POST data is put at the very end 
-	**Finally the string is encoded according to section 5.2**
1.3.4	**Base Signature String**
-	The following items MUST be concatenated **in order **into a single string. Each item is separated by an ‘&’ character (ASCII code 38), even if empty:
o	The HTTP request method used to send the request. The value MUST be uppercase, i.e. “GET” or “POST”. 
o	The request URL from section 5.3.2
o	The base parameter string from section 5.3.3
1.3.5	**HMAC-SHA256**
-	The HMAC-SHA256 signature method uses the HMAC-SHA256 signature algorithm as defined in [RFC2104] .
o	_text: _Base Signature String (section 5.3.4)
o	_key:_ Concatenated values (each first encoded per parameter encoding, see section 5.2) of the _Application Secret _(or the _Device Secret_ respectively) and the _(Unauthorized) Access Token/Secret_, separated by an ‘&’ character (ASCII code 38)
o	For _Unauthorized Access Token _request calls (i.e. for calls where there is no (unauthorized) access token available) the secret-string consists of the _Application Secret _(or the _Device Secret_ respectively) followed by a ‘&’ character (ASCII code 38)
-	oauth_signature is set to the calculated digest octet string, first base64-encoded per [RFC2045]  , then URL-encoded per parameter encoding (see section 5.2). 
1.4	**Authorization Header**
-	Finally all values need to be put into the OAuth Authorization header. 
-	**The Signature String must be Base64 Encoded.**
-	For each parameter, the name is immediately followed by an ‘=’ character (ASCII code 61), a ‘”’ character (ASCII code 34), the parameter value (MAY be empty), and another ‘”’ character (ASCII code 34). 
-	Parameters are separated by a comma character (ASCII code 44) and OPTIONAL linear whitespace per [RFC2617].  
-	Other (e.g. _VitaDock_ related) parameters MUST NOT be used the HTTP Authorization header (they are calculated within the signature, though)

> 
1.5	**Example**
1.5.1.1	**Example (data storage) with encoding:**


**
****Example data:**
-	**Application token: **wqR6Tu245t1VVPViJTJGvcf2AkW3G06niYsn655AG3umZS3s6E6fAXvSkiEhrYTm
-	**Application secret: **WSc3hplyunPa4SgLncJFKthZWZTdsJy4uZFXEgJ308GCnZq3eY1xGeJVJWUePGhp
-	**Access token: **lhk9JJzgtTDgid0Ap907mwePhCDBLl77n0oAub1vK4UGxUWmeyzv6CMu8qXVzgPm
-	**Access secret: **NGoX2eGMs3JR2LLZ9uegtZJk6K7pZFppX0D85gaxDw3pyA07ppp8Wd7UsN4SyXta
-	**Nonce: **BaVklb7k6XI1bfAztAAg2XRTZ4C0Ayjo96BM
-	**Timestamp: **1354797247429
-	**JSON data: **[{"activityStatus":0,"arrhythmic":1,"diastole":67,"diastoleTargetMax":90,"diastoleTargetMin":60,"measurementDate":1354710847398,"moduleSerialId":"[Autogenerated Item]","mood":0,"note":"","pulse":105,"pulseTargetMax":200,"pulseTargetMin":60,"systole":161,"systoleTargetMax":140,"systoleTargetMin":90,"type":0},{"activityStatus":3,"arrhythmic":0,"diastole":65,"diastoleTargetMax":90,"diastoleTargetMin":60,"measurementDate":1354538047398,"moduleSerialId":"[Autogenerated Item]","mood":1,"note":"","pulse":86,"pulseTargetMax":200,"pulseTargetMin":60,"systole":170,"systoleTargetMax":140,"systoleTargetMin":90,"type":0}]
**
****Base Parameter String (before encoding):**

oauth_consumer_key=wqR6Tu245t1VVPViJTJGvcf2AkW3G06niYsn655AG3umZS3s6E6fAXvSkiEhrYTm&oauth_nonce=BaVklb7k6XI1bfAztAAg2XRTZ4C0Ayjo96BM&oauth_signature_method=HMAC-SHA256&oauth_timestamp=1354797247429&oauth_token=lhk9JJzgtTDgid0Ap907mwePhCDBLl77n0oAub1vK4UGxUWmeyzv6CMu8qXVzgPm&oauth_version=1.0a&[{"activityStatus":0,"arrhythmic":1,"diastole":67,"diastoleTargetMax":90,"diastoleTargetMin":60,"measurementDate":1354710847398,"moduleSerialId":"[Autogenerated Item]","mood":0,"note":"","pulse":105,"pulseTargetMax":200,"pulseTargetMin":60,"systole":161,"systoleTargetMax":140,"systoleTargetMin":90,"type":0},{"activityStatus":3,"arrhythmic":0,"diastole":65,"diastoleTargetMax":90,"diastoleTargetMin":60,"measurementDate":1354538047398,"moduleSerialId":"[Autogenerated Item]","mood":1,"note":"","pulse":86,"pulseTargetMax":200,"pulseTargetMin":60,"systole":170,"systoleTargetMax":140,"systoleTargetMin":90,"type":0}] 
**
****Base Signature String:**

POST&https%3A%2F%2Fcloud.vitadock.com%2Fdata%2Fcardiodocks%2Farray&oauth_consumer_key%3DwqR6Tu245t1VVPViJTJGvcf2AkW3G06niYsn655AG3umZS3s6E6fAXvSkiEhrYTm%26oauth_nonce%3DBaVklb7k6XI1bfAztAAg2XRTZ4C0Ayjo96BM%26oauth_signature_method%3DHMAC-SHA256%26oauth_timestamp%3D1354797247429%26oauth_token%3Dlhk9JJzgtTDgid0Ap907mwePhCDBLl77n0oAub1vK4UGxUWmeyzv6CMu8qXVzgPm%26oauth_version%3D1.0a%26%5B%7B%22activityStatus%22%3A0%2C%22arrhythmic%22%3A1%2C%22diastole%22%3A67%2C%22diastoleTargetMax%22%3A90%2C%22diastoleTargetMin%22%3A60%2C%22measurementDate%22%3A1354710847398%2C%22moduleSerialId%22%3A%22%5BAutogenerated+Item%5D%22%2C%22mood%22%3A0%2C%22note%22%3A%22%22%2C%22pulse%22%3A105%2C%22pulseTargetMax%22%3A200%2C%22pulseTargetMin%22%3A60%2C%22systole%22%3A161%2C%22systoleTargetMax%22%3A140%2C%22systoleTargetMin%22%3A90%2C%22type%22%3A0%7D%2C%7B%22activityStatus%22%3A3%2C%22arrhythmic%22%3A0%2C%22diastole%22%3A65%2C%22diastoleTargetMax%22%3A90%2C%22diastoleTargetMin%22%3A60%2C%22measurementDate%22%3A1354538047398%2C%22moduleSerialId%22%3A%22%5BAutogenerated+Item%5D%22%2C%22mood%22%3A1%2C%22note%22%3A%22%22%2C%22pulse%22%3A86%2C%22pulseTargetMax%22%3A200%2C%22pulseTargetMin%22%3A60%2C%22systole%22%3A170%2C%22systoleTargetMax%22%3A140%2C%22systoleTargetMin%22%3A90%2C%22type%22%3A0%7D%5D
**
****Authorization Header:**



Authorization : OAuth oauth_consumer_key="wqR6Tu245t1VVPViJTJGvcf2AkW3G06niYsn655AG3umZS3s6E6fAXvSkiEhrYTm",oauth_signature_method="HMAC-SHA256",oauth_timestamp="1354797247429",oauth_nonce="BaVklb7k6XI1bfAztAAg2XRTZ4C0Ayjo96BM",oauth_token="lhk9JJzgtTDgid0Ap907mwePhCDBLl77n0oAub1vK4UGxUWmeyzv6CMu8qXVzgPm",oauth_version="1.0a",oauth_signature="MjI3Nzc0MDZkNDQ5Y2MwNzFlNWIzMWUzMjBkN2IzNjM5MzdlNzQyZTEyOGRiMDljZTNiNzhlNGUyNGNhYjliMA%3D%3D"**  
