# Using a hashing server
<img src="https://octodex.github.com/images/electrocat.png" width="200" align="right">

If you want to use version 0.51 or higher of Pokémon GO API, you need to use a hashing server provided by Bossland GmbH. This service costs money. They offer different plans with different costs for different sized projects; see their plans [here](https://talk.pogodev.org/d/51-api-hashing-service-by-pokefarmer). Questions about paying, getting the API key and/or limits of the different plans should be directed to Bossland GmbH/PokeFarmer (start with their [FAQ](https://talk.pogodev.org/d/55-api-hashing-service-f-a-q)). Their prices range from approximately 4€ to 370€.

### Using the key in pogobuf
Pogobuf allows using hashing server with an API key. To use the API key, give it in the options when initialising pogobuf (see [options](https://github.com/cyraxx/pogobuf/wiki/pogobuf.Client-Options#usehashingserver)). To use a hashing server the version must be 0.51 (5100) or higher (recommended to use highest _available_ version).

##### Example
```js
new pogobuf.Client({
    version: 5100, // Use API version 0.51 (minimum version for hashing server)
    useHashingServer: true,
    hashingKey: 'your-hashing-key'
});
```
<sup><sub>**Note:** You must give options `authType` and `authToken` too, but because they aren't relevant to this example they were excluded</sup></sub>


### Using SSL/HTTPS version of hashing server
As of 2017-01-05 (ISO 8601) the community-provided domain (hashing.pogodev.io) does not allow SSL/HTTPS _yet_. This is why pogobuf uses the non-SSL/HTTP version. If you want to use SSL, you can change the hashing server base URL/domain to Bossland GmbH's domain (pokehash.buddyauth.com) which allows SSL.

##### Example
```js
new pogobuf.Client({
    version: 5100, // Use API version 0.51 (minimum version for hashing server)
    useHashingServer: true,
    hashingKey: 'your-hashing-key',
    hashingServer: 'https://pokehash.buddyauth.com/' // SSL
});
```
<sup><sub>**Note:** You must give options `authType` and `authToken` too, but because they aren't relevant to this example they were excluded</sup></sub>

### Examples
Catchable Pokémon-example has implemented hashing server usage. See the example [here](https://github.com/cyraxx/pogobuf/blob/master/examples/list-catchable-pokemon.js).