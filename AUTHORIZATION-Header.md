## Introduction

Many requests demand an authorization header consisting of several parameters. The following sections describe how to build and sign the header with a secret.

-	All HTTP requests with an Authorization Header need to be
o	single-part
o	Content-Type: application/x-www-form-urlencoded
o	Content-Type: application/json;charset=utf-8 (for JSON array calls)
-	The Authorization header has to start with “OAuth”

## Parameter encoding

-	Parameter names and values are **case sensitive**
-	Parameters **must not appear more than once** per request
-       All parameters are required unless otherwise noted
-	Hexadecimal characters in encodings must be upper case 
-	Text names and values must be encoded as UTF-8 octets before percent-encoding them per RFC3629 
-	All characters except ([A-Z,a-z,0-9,’-‘,’.’,’_’,’~’]) must be encoded
-	There are libraries that implement parameter encoding (e.g. URLEncode)
o	**Please note** that existing implementations/libraries might differ, for example some libraries do not encode apostrophe (‘) into %27. E.g. “I’m sick” needs to be encoded into “I%27m+sick”.

## Signing

-	Most of the requests have to be signed with a signature. 
-	The signature becomes part of the OAuth Authorization header.
-	The signature is constructed from a number of parameters of the HTTP Request (the _Signature Base String_) and encrypted using strings only known to the _Consumer_ and _VitaDock Online_. 
o	The parameters include a timestamp (`oauth_timestamp`) and a random string (`oauth_nonce`) to ensure the uniqueness of the call. This way _VitaDock Online_ can establish that the request comes from a trusted source by preventing a _Man-in-the-Middle Attack_ where the _Attacker_ simply repeats the call he has intercepted.

## Nonce and Timestamp
-	The nonce in combination with the timestamp allows _VitaDock Online_ to verify that a request has never been made before and helps prevent replay attacks. 
-	The timestamp is expressed in the number of milliseconds since January 1, 1970 00:00:00 UTC. 
-	The timestamp value MUST be a positive integer and MUST be equal or greater than the timestamp used in previous requests.
-	For each request the _Consumer_ must generate a nonce value that is unique in combination with that timestamp.
-	A nonce is a random string (36 characters, e.g. a UUID), uniquely generated for each request. 
-	A timestamp in the request reduces the possibility that old requests are reused and repeated. This way an _Attacker_ has only little time to act.

## Construct Request URL
-	The _Signature Base String_ includes the request absolute URL, tying the signature to a specific endpoint. The URL used in the Signature Base String MUST include the scheme, authority, and path, and MUST exclude the query and fragment as defined by [RFC3986] section 3. 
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



# Example (data storage) with encoding


### Example data

-	`oauth_consumer_key`: wqR6Tu245t1VVPViJTJGvcf2AkW3G06niYsn655AG3umZS3s6E6fAXvSkiEhrYTm
-	**Application secret**: WSc3hplyunPa4SgLncJFKthZWZTdsJy4uZFXEgJ308GCnZq3eY1xGeJVJWUePGhp
-	`oauth_token`: K8evlEFc0W3PntZfuF23Jx9tB8qc0u5q6yztX0Xq4n5irDsxbwAvdyv0TxjZ0A3S
-	`oauth_token_secret`: V7yPZ3JLLGqsTsBBGrxkSwpbMkZ1pnKP0rmzxkEhkZ3d4n0Pkvofux9XDqFE5V8J
-	`oauth_nonce`: k4VdSylUXSZs4OCsOGlaazDTte89Jkwg3Mzw
-	`oauth_timestamp`: 1355927338155
-	**JSON data**: [{"activityStatus":1,"bodyTemperature":36.8,"bodyTemperatureTargetMax":37.8,"bodyTemperatureTargetMin":35.9,"id":null,"measurementDate":1355840936967,"moduleSerialId":"[Autogenerated Item]","mood":0,"note":""},{"activityStatus":1,"bodyTemperature":36.91555,"bodyTemperatureTargetMax":37.8,"bodyTemperatureTargetMin":35.9,"id":null,"measurementDate":1355927336968,"moduleSerialId":"[Autogenerated Item]","mood":1,"note":""}]



### Base Parameter String (before encoding)

    oauth_consumer_key=wqR6Tu245t1VVPViJTJGvcf2AkW3G06niYsn655AG3umZS3s6E6fAXvSkiEhrYTm&oauth_nonce=k4VdSylUXSZs4OCsOGlaazDTte89Jkwg3Mzw&oauth_signature_method=HMAC-SHA256&oauth_timestamp=1355927338155&oauth_token=K8evlEFc0W3PntZfuF23Jx9tB8qc0u5q6yztX0Xq4n5irDsxbwAvdyv0TxjZ0A3S&oauth_version=1.0&[{"activityStatus":1,"bodyTemperature":36.8,"bodyTemperatureTargetMax":37.8,"bodyTemperatureTargetMin":35.9,"id":null,"measurementDate":1355840936967,"moduleSerialId":"[Autogenerated Item]","mood":0,"note":""},{"activityStatus":1,"bodyTemperature":36.91555,"bodyTemperatureTargetMax":37.8,"bodyTemperatureTargetMin":35.9,"id":null,"measurementDate":1355927336968,"moduleSerialId":"[Autogenerated Item]","mood":1,"note":""}]


### Base Signature String

    POST&https%3A%2F%2Fcloud.vitadock.com%2Fdata%2Fthermodocks%2Farray&oauth_consumer_key%3DwqR6Tu245t1VVPViJTJGvcf2AkW3G06niYsn655AG3umZS3s6E6fAXvSkiEhrYTm%26oauth_nonce%3Dk4VdSylUXSZs4OCsOGlaazDTte89Jkwg3Mzw%26oauth_signature_method%3DHMAC-SHA256%26oauth_timestamp%3D1355927338155%26oauth_token%3DK8evlEFc0W3PntZfuF23Jx9tB8qc0u5q6yztX0Xq4n5irDsxbwAvdyv0TxjZ0A3S%26oauth_version%3D1.0%26%5B%7B%22activityStatus%22%3A1%2C%22bodyTemperature%22%3A36.8%2C%22bodyTemperatureTargetMax%22%3A37.8%2C%22bodyTemperatureTargetMin%22%3A35.9%2C%22id%22%3Anull%2C%22measurementDate%22%3A1355840936967%2C%22moduleSerialId%22%3A%22%5BAutogenerated+Item%5D%22%2C%22mood%22%3A0%2C%22note%22%3A%22%22%7D%2C%7B%22activityStatus%22%3A1%2C%22bodyTemperature%22%3A36.91555%2C%22bodyTemperatureTargetMax%22%3A37.8%2C%22bodyTemperatureTargetMin%22%3A35.9%2C%22id%22%3Anull%2C%22measurementDate%22%3A1355927336968%2C%22moduleSerialId%22%3A%22%5BAutogenerated+Item%5D%22%2C%22mood%22%3A1%2C%22note%22%3A%22%22%7D%5D


### HTTP Request

**Request POST URL**: https://cloud.vitadock.com/data/thermodocks/array

    Authorization : OAuth oauth_consumer_key="wqR6Tu245t1VVPViJTJGvcf2AkW3G06niYsn655AG3umZS3s6E6fAXvSkiEhrYTm",oauth_signature_method="HMAC-SHA256",oauth_timestamp="1355927338155",oauth_nonce="k4VdSylUXSZs4OCsOGlaazDTte89Jkwg3Mzw",oauth_token="K8evlEFc0W3PntZfuF23Jx9tB8qc0u5q6yztX0Xq4n5irDsxbwAvdyv0TxjZ0A3S",oauth_version="1.0",oauth_signature="z0OnBosGbIa0pnO2cCFw2%2BgZF2bIhkCWEmggnazDzQU%3D"
    Content-Type : application/json;charset=utf-8

    Response: ["487d252e-d60c-4e3f-ac49-e350ed175160","15fab1f9-4c78-444d-953f-23c33dee7838"]
