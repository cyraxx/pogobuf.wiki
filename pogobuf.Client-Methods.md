## `pogobuf.Client` Methods

Note that this page only lists the methods that deal with the client itself. The Pokémon Go API methods (which are also methods of `pogobuf.Client`) are on a [separate page](pogobuf.Client-Pokémon-Go-API-Methods).

#### `setAuthInfo(authType, authToken)`
Sets the authentication type and token (required before making API calls).

| Param | Type | Description |
| --- | --- | --- |
| authType | <code>string</code> | Authentication provider type (`ptc` or `google`) |
| authToken | <code>string</code> | Authentication token received from authentication provider |

#### `setPosition(latitude, longitude, [accuracy])`
Sets the player's latitude and longitude.
Note that this does not actually update the player location on the server, it only sets
the location to be used in following API calls. To update the location on the server you
probably want to call `playerUpdate`.

| Param | Type | Description |
| --- | --- | --- |
| latitude | <code>number</code> | The player's latitude |
| longitude | <code>number</code> | The player's longitude |
| accuracy | <code>number</code> | The location accuracy in m _(optional)_ |

#### `init()` ⇒ <code>Promise</code>
Performs client initialization and downloads needed settings from the API.
| Param | Type | Description |
| --- | --- | --- |
| downloadSettings | <code>boolean</code> | Set to false to disable API calls _(optional)_ _(default value is true)_ |

#### `batchStart()` ⇒ <code>Client</code>
Sets batch mode. All further API requests will be held and executed in one RPC call when `batchCall` is called.

#### `batchClear()`
Clears the list of batched requests and aborts batch mode.

#### `batchCall()` ⇒ <code>Promise</code>
Executes any batched requests.

#### `setAutomaticLongConversionEnabled(enable)`
Enables or disables automatic conversion of Long.js objects to readable format (integer or string) with `Utils.convertLongs`. Enabled by default.

| Param | Type |
| --- | ---|
| enable | <code>boolean</code> |

#### `setMapObjectsThrottlingEnabled(enable)`
Enables or disables the built-in throttling of getMapObjects() calls based on the
minimum refresh setting received from the server. Enabled by default, disable if you
want to manage your own throttling.

| Param | Type |
| --- | --- |
| enable | <code>boolean</code> |

#### `setMaxTries(maxTries)`
Sets the maximum times to try RPC calls until they succeed (default is 5 tries). Set to 1 to disable retry logic.

| Param | Type |
| --- | --- |
| maxTries | <code>integer</code> |

#### `setProxy(proxy)`
Sets a proxy address to use for the HTTPS RPC requests.

| Param | Type |
| --- | --- |
| proxy | <code>string</code> |

#### `setSignatureInfo(info)`
Sets additional fields for the envelope signature, such as device_info.
Accepts an object of fields that go into POGOProtos.Networking.Envelopes.Signature, or a callback function that will be called for every envelope with the envelope as its single parameter and should return such an object.

| Param | Type |
| --- | --- |
| info | <code>object\|function</code> |
