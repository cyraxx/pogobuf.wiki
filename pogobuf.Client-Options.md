## `pogobuf.Client` options

This page lists the available client options and their default value.

| Option | Type | Description | Default |
| --- | --- | --- | --- |
| authToken | <code>string</code> | Auth token as returned from one of the login classes |
| authType | <code>string</code> | Auth type (`ptc` or `google`) |
| downloadSettings | <code>boolean</code> | Whether or not to download and process settings from the Pokémon Go API during a call to `pogobuf.Client.init()` | <code>true</code> |
| mapObjectsThrottling | <code>boolean</code> | Enables automatic throttling/delaying of calls to `pogobuf.Client.getMapObjects()` to prevent API errors, disable if you prefer to implement your own rate limiting | <code>true</code> |
| mapObjectsMinDelay | <code>number</code> | Minimum time in milliseconds to enforce between calls to `pogobuf.Client.getMapObjects()` if mapObjectsThrottling is enabled (gets overwritten by the API settings value if downloadSettings is enabled) | <code>5000</code> |
| proxy | <code>string</code> | Proxy server to use for API requests |
| maxTries | <code>number</code> | Maximum number of times each API request is tried (in case of rate limiting or temporary errors), set to 1 to disable retry logic | <code>5</code> |
| automaticLongConversion | <code>boolean</code> | Enables automatic conversion of long.js objects to primitive types (<code>number</code> or <code>string</code> depending on size) in all responses returned from protobuf.js | <code>true</code> |
| version | <code>number</code> | API version to use for the encrypted signature generation, in pogodev hashing server format (i.e. `4500` corresponds to version 0.45) | <code>4500</code> |
| signatureInfo | <code>Object</code> or <code>function</code> | Additional fields for the envelope signature (such as `device_info`), accepts an object of fields that go into `POGOProtos.Networking.Envelopes.Signature` or a callback function that will be called for every envelope with the envelope as its single parameter and should return such an object |
| useHashingServer | <code>boolean</code> | Enables pogodev (or compatible) hashing service for encrypted signature generation (requires minimum version setting of `5100`) | <code>false</code> |
| hashingServer | <code>string</code> | URL of hashing server | <code>http://hashing.pogodev.io/</code> |
| hashingKey | <code>string</code> or <code>string[]</code> | Access key to send to the hashing server, or an array of keys to cycle through for each request (round-robin) |