## `pogobuf.Client` Constructor
#### `new pogobuf.Client(options)`
| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Client options (see [options page](pogobuf.Client-Options) for description of available options) |

## `pogobuf.Client` Methods

Note that this page only lists the methods that deal with the client itself. The Pokémon Go API methods (which are also methods of `pogobuf.Client`) are on a [separate page](pogobuf.Client-Pokémon-Go-API-Methods).

#### `setOption(option, value)`
Sets the specified client option to the given value.
Note that not all options support changes after client initialization.

See [options page](pogobuf.Client-Options) for description of available options.

| Param | Type | Description |
| --- | --- | --- |
| option | <code>string</code> | Option name |
| value | <code>any</code> | Option value |

#### `setPosition(latitude, longitude, [accuracy], [altitude])`
Sets the player's latitude and longitude.
Note that this does not actually update the player location on the server, it only sets
the location to be used in following API calls. To update the location on the server you
need to make an API call.

| Param | Type | Description |
| --- | --- | --- |
| latitude | <code>number|Object</code> | The player's latitude, or an object with parameters |
| longitude | <code>number</code> | The player's longitude |
| accuracy | <code>number</code> | The location accuracy in m _(optional)_ |
| altitude | <code>number</code> | The player's altitude _(optional)_ |

#### `init()` ⇒ <code>Promise</code>
Performs client initialization and downloads needed settings from the API and hashing server.

#### `batchStart()` ⇒ <code>Client</code>
Sets batch mode. All further API requests will be held and executed in one RPC call when `batchCall` is called.

#### `batchClear()`
Clears the list of batched requests and aborts batch mode.

#### `batchCall()` ⇒ <code>Promise</code>
Executes any batched requests.

#### `getSignatureRateInfo()` ⇒ <code>Object</code>
Gets rate limit infos from the latest signature server request, if applicable.
