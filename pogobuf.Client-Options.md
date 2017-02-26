## `pogobuf.Client` options
<img src="https://octodex.github.com/images/doctocat-brown.jpg" width="200" align="right">
This page lists the available client options and their default value.

# authToken
Auth token as returned from one of the login classes

**Type:** <code>string</code>  
**Required:** true
# authType
Auth type (`ptc` or `google`)

**Type:** <code>string</code>  
**Required:** true
# downloadSettings
Whether or not to download and process settings from the Pokémon Go API during a call to `pogobuf.Client.init()`

**Type:** <code>boolean</code>  
**Required:** false  
**Default value:** `true`
# mapObjectsThrottling
Enables automatic throttling/delaying of calls to `pogobuf.Client.getMapObjects()` to prevent API errors, disable if you prefer to implement your own rate limiting

**Type:** <code>boolean</code>  
**Required:** false  
**Default value:** `true`
# mapObjectsMinDelay
Minimum time in milliseconds to enforce between calls to `pogobuf.Client.getMapObjects()` if mapObjectsThrottling is enabled (gets overwritten by the API settings value if downloadSettings is enabled)

**Type:** <code>number</code>  
**Required:** false  
**Default value:** `5000`
# proxy
Proxy server to use for API requests

**Type:** <code>string</code>  
**Required:** false
# maxTries
Maximum number of times each API request is tried (in case of rate limiting or temporary errors), set to 1 to disable retry logic

**Type:** <code>number</code>  
**Required:** false  
**Default value:** `5`
# automaticLongConversion
Enables automatic conversion of long.js objects to primitive types (<code>number</code> or <code>string</code> depending on size) in all responses returned from protobuf.js

**Type:** <code>boolean</code>  
**Required:** false  
**Default value:** `true`
# includeRequestTypeInResponse
If enabled, response objects include a `_requestType` attribute that contains the request type (like `POGOProtos.Networking.Requests.RequestType.GET_INVENTORY`). Useful to parse response objects.

**Type:** <code>boolean</code>  
**Required:** false  
**Default value:** `false`
# version
API version to use for the encrypted signature generation, in pogo api format, like the one you pass to `downloadRemoteConfigVersion` (i.e. `4500` corresponds to version 0.45).  
As of February 26th 2017, only two values are working:
  - 5702 (latest version, need hash server) 
  - 4500 (old version, does not need hash server).

**Type:** <code>number</code>  
**Required:** false  
**Default value:** `4500`
# signatureInfo
Additional fields for the envelope signature (such as `device_info`), accepts an object of fields that go into `POGOProtos.Networking.Envelopes.Signature` or a callback function that will be called for every envelope with the envelope as its single parameter and should return such an object

**Type:** <code>Object</code> or <code>function</code>  
**Required:** false
# useHashingServer
Enables pogodev (or compatible) hashing service for encrypted signature generation (requires minimum version setting of `5100`)

**Type:** <code>boolean</code>  
**Required:** false  
**Default value:** `false`
# hashingServer
URL of hashing server

**Type:** <code>string</code>  
**Required:** false  
**Default value:** `http://hashing.pogodev.io/`
# hashingKey
Access key to send to the hashing server, or an array of keys to cycle through for each request (round-robin)

**Type:** <code>string</code> or <code>string[]</code>  
**Required:** false