## `pogobuf.Client` methods
#### `setAuthInfo(authType, authToken)`
Sets the authentication type and token (required before making API calls).

| Param | Type | Description |
| --- | --- | --- |
| authType | <code>string</code> | Authentication provider type (`ptc` or `google`) |
| authToken | <code>string</code> | Authentication token received from authentication provider |

#### `setPosition(latitude, longitude, [altitude])`
Sets the player's latitude and longitude.
Note that this does not actually update the player location on the server, it only sets
the location to be used in following API calls. To update the location on the server you
probably want to call `updatePlayer`.

| Param | Type | Description |
| --- | --- | --- |
| latitude | <code>number</code> | The player's latitude |
| longitude | <code>number</code> | The player's longitude |
| altitude | <code>number</code> | The player's altitude _(optional)_ |

#### `init()` ⇒ <code>Promise</code>
Performs the initial API call.

#### `batchStart()` ⇒ <code>Client</code>
Sets batch mode. All further API requests will be held and executed in one RPC call when `batchCall` is called.

#### `batchClear()`
Clears the list of batched requests and aborts batch mode.

#### `batchCall()` ⇒ <code>Promise</code>
Executes any batched requests.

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

## `pogobuf.Client` Pokémon Go API methods

#### `addFortModifier(modifierItemID, fortID)` ⇒ <code>Promise</code>
Adds a modifier to a fort.
###### Params
| Param | Type |
| --- | --- |
| modifierItemID | <code>integer (ItemId)</code> |
| fortID | <code>string</code> |

###### Response

(no response)

###### Fort modifiers
| Item name | Item | Description |
| --- | --- | --- |
| Lure | TROY_DISK | Basic lure|

#### `attackGym(gymID, battleID, attackActions, lastRetrievedAction)` ⇒ <code>Promise</code>
###### Params
| Param | Type |
| --- | --- |
| gymID | <code>string</code> |
| battleID | <code>string</code> |
| attackActions | <code>repeated BattleAction</code> |
| lastRetrievedAction | <code>BattleAction</code> |

###### Response
| Param | Type | Description |
| --- | --- | --- |
| result | <code>enum (AttackGymResponse.Result)</code> | 0 = UNSET<br>1 = SUCCESS (success)<br>2 = ERROR\_INVALID\_ATTACK\_ACTIONS (invalid action)<br>3 = ERROR\_NOT\_IN\_RANGE (gym not in range) |
| battle_log | <code>BattleLog</code> | Log of the battle |
| battle_id | <code>string</code> | Battle ID |
| active_defender | <code>BattlePokemonInfo</code> | Current defender |
| active_attacker | <code>BattlePokemonInfo</code> | Current attacker |

#### `catchPokemon(encounterID, pokeballItemID, normalizedReticleSize, spawnPointID, hitPokemon, spinModifier, normalizedHitPosition)` ⇒ <code>Promise</code>
###### Params
| Param | Type |
| --- | --- |
| encounterID | <code>integer (fixed64)</code> |
| pokeballItemID | <code>integer (ItemId)</code> |
| normalizedReticleSize | <code>double</code> |
| spawnPointID | <code>string</code> |
| hitPokemon | <code>bool</code> |
| spinModifier | <code>double</code> |
| normalizedHitPosition | <code>double</code> |

###### Response
| Param | Type | Description |
| --- | --- | --- |
| result | <code>enum (CatchStatus)</code> | 0 = CATCH\_ERROR<br>1 = CATCH\_SUCCESS (success)<br>2 = CATCH\_ESCAPE (Pokémon escaped)<br>3 = CATCH\_FLEE (Pokémon flew away)<br>4 = CATCH\_MISSED (missed throw) |
| miss_percent | <code>double</code> | Miss percent |
| captured\_pokemon\_id | <code>integer (fixed64)</code> | Captured Pokémon ID |
| capture_award | <code>CaptureAward</code> | Awards from capture |

#### `checkAwardedBadges()` ⇒ <code>Promise</code>
###### Params
(no parameters required)

###### Response
| Param | Type | Description |
| --- | --- | --- |
| success | <code>boolean</code> | If boolean is true, the request was successful |
| awarded_badges | <code>repeated BadgeType</code> | Badge types |
| awarded\_badge\_levels | <code>repeated integer (int32)</code> | Badge levels |

#### `checkCodenameAvailable(codename)` ⇒ <code>Promise</code>
###### Params
| Param | Type |
| --- | --- |
| codename | <code>string</code> |

###### Response
| Param | Type | Description |
| --- | --- | --- |
| codename | <code>string</code> |  |
| user_message | <code>string</code> |  |
| is_assignable | <code>boolean</code> | If boolean is true, the codename is assignable |
| status | <code>enum (CheckCodenameAvailableResponse.Status)</code> | 0 = UNSET<br>1 = SUCCESS<br>2= CODENAME\_NOT\_AVAILABLE<br>3 = CODENAME\_NOT\_VALID<br>4 = CURRENT\_OWNER<br>5 = CODENAME\_CHANGE\_NOT\_ALLOWED |

#### `claimCodename(codename)` ⇒ <code>Promise</code>
#### `collectDailyBonus()` ⇒ <code>Promise</code>
#### `collectDailyDefenderBonus()` ⇒ <code>Promise</code>
#### `diskEncounter(encounterID, fortID)` ⇒ <code>Promise</code>
#### `downloadItemTemplates()` ⇒ <code>Promise</code>
#### `downloadRemoteConfigVersion(platform, deviceManufacturer, deviceModel, locale, appVersion)` ⇒ <code>Promise</code>
#### `downloadSettings(hash)` ⇒ <code>Promise</code>
#### `echo()` ⇒ <code>Promise</code>
#### `encounter(encounterID, spawnPointID)` ⇒ <code>Promise</code>
#### `encounterTutorialComplete(pokemonID)` ⇒ <code>Promise</code>
#### `equipBadge(badgeType)` ⇒ <code>Promise</code>
#### `evolvePokemon(pokemonID)` ⇒ <code>Promise</code>
#### `fortDeployPokemon(fortID, pokemonID)` ⇒ <code>Promise</code>
#### `fortDetails(fortID, fortLatitude, fortLongitude)` ⇒ <code>Promise</code>
#### `fortRecallPokemon(fortID, pokemonID)` ⇒ <code>Promise</code>
#### `fortSearch(fortID, fortLatitude, fortLongitude)` ⇒ <code>Promise</code>
#### `getAssetDigest(platform, deviceManufacturer, deviceModel, locale, appVersion)` ⇒ <code>Promise</code>
#### `getDownloadURLs(assetIDs)` ⇒ <code>Promise</code>
#### `getGymDetails(gymID, gymLatitude, gymLongitude)` ⇒ <code>Promise</code>
#### `getHatchedEggs()` ⇒ <code>Promise</code>
#### `getIncensePokemon()` ⇒ <code>Promise</code>
#### `getInventory(lastTimestamp)` ⇒ <code>Promise</code>
#### `getMapObjects(cellIDs, sinceTimestamps)` ⇒ <code>Promise</code>
#### `getPlayer()` ⇒ <code>Promise</code>
#### `getPlayerProfile(playerName)` ⇒ <code>Promise</code>
#### `getSuggestedCodenames()` ⇒ <code>Promise</code>
#### `incenseEncounter(encounterID, encounterLocation)` ⇒ <code>Promise</code>
#### `levelUpRewards(level)` ⇒ <code>Promise</code>
#### `markTutorialComplete(tutorialsCompleted, sendMarketingEmails, sendPushNotifications)` ⇒ <code>Promise</code>
#### `nicknamePokemon(pokemonID, nickname)` ⇒ <code>Promise</code>
#### `playerUpdate()` ⇒ <code>Promise</code>
#### `recycleInventoryItem(itemID, count)` ⇒ <code>Promise</code>
#### `releasePokemon(pokemonID)` ⇒ <code>Promise</code>
#### `setAvatar(skin, hair, shirt, pants, hat, shoes, gender, eyes, backpack)` ⇒ <code>Promise</code>
#### `setContactSettings(sendMarketingEmails, sendPushNotifications)` ⇒ <code>Promise</code>
#### `setFavoritePokemon(pokemonID, isFavorite)` ⇒ <code>Promise</code>
#### `setPlayerTeam(teamColor)` ⇒ <code>Promise</code>
#### `sfidaActionLog()` ⇒ <code>Promise</code>
#### `startGymBattle(gymID, attackingPokemonIDs, defendingPokemonID)` ⇒ <code>Promise</code>
#### `upgradePokemon(pokemonID)` ⇒ <code>Promise</code>
#### `useIncense(itemID)` ⇒ <code>Promise</code>
#### `useItemCapture(itemID, encounterID, spawnPointID)` ⇒ <code>Promise</code>
#### `useItemEggIncubator(itemID, pokemonID)` ⇒ <code>Promise</code>
#### `useItemGym(itemID, gymID)` ⇒ <code>Promise</code>
#### `useItemPotion(itemID, pokemonID)` ⇒ <code>Promise</code>
#### `useItemRevive(itemID, pokemonID)` ⇒ <code>Promise</code>
#### `useItemXPBoost(itemID)` ⇒ <code>Promise</code>

## `pogobuf.GoogleLogin` methods
#### `login(username, password)` ⇒ <code>Promise</code>
Performs the Google login process and returns a Promise that will be resolved with the
auth token.

| Param | Type |
| --- | --- |
| username | <code>string</code> |
| password | <code>string</code> |

#### `loginWithToken(username, token)` ⇒ <code>Promise</code>
Performs the Google login by skipping the password step and starting with the Master Token
instead. Returns a Promise that will be resolved with the auth token.

| Param | Type |
| --- | --- |
| username | <code>string</code> |
| token | <code>string</code> |

## `pogobuf.PTCLogin` methods
#### `login(username, password)` ⇒ <code>Promise</code>
Performs the PTC login process and returns a Promise that will be resolved with the
auth token.

| Param | Type |
| --- | --- |
| username | <code>string</code> |
| password | <code>string</code> |

## `pogobuf.Utils` methods
### `getCellIDs(lat, lng, [radius])` ⇒ <code>array</code> *(static)*
Provides cell IDs of nearby cells based on the given coords and radius.

| Param | Type | Description |
| --- | --- | --- |
| lat | <code>number</code> | Latitude |
| lng | <code>number</code> | Longitude |
| radius | <code>number</code> | Radius of the square in cells _(optional)_ _(default value is 3)_ |

### `splitInventory(inventory)` ⇒ <code>object</code> *(static)*
Takes a `getInventory()` response and separates it into pokemon, items, candies, player
data, eggs, and pokedex.

| Param | Type | Description |
| --- | --- | --- |
| inventory | <code>object</code> | API response message as returned by `getInventory()` |

### `splitItemTemplates(templates)` ⇒ <code>object</code> *(static)*
Takes a `downloadItemTemplates()` response and separates it into the individual settings
objects.
data, eggs, and pokedex.

| Param | Type | Description |
| --- | --- | --- |
| templates | <code>object</code> | API response message as returned by `downloadItemTemplates()` |

### `getEnumKeyByValue(enumObj, val)` ⇒ <code>string</code> *(static)*
Utility method that finds the name of the key for a given enum value and makes it
look a little nicer.

| Param | Type |
| --- | --- |
| enumObj | <code>object</code> |
| val | <code>number</code> |

### `getIVsFromPokemon(pokemon)` ⇒ <code>object</code> *(static)*
Utility method to get the Individual Values from Pokémon

| Param | Type | Description |
| --- | --- | --- |
| pokemon | <code>object</code> | A `pokemon_data` structure |