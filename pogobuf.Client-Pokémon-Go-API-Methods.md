## `pogobuf.Client` Pokémon Go API methods

Each of these methods returns a Promise that will be resolved with the response message object (or `true` if there was no response message) unless you are using [batch mode](Usage#batch-mode).

#### `addFortModifier(modifierItemID, fortID)` ⇒ `Promise`
###### Params
Adds a modifier to a fort.
###### Params
| Param | Type |
| --- | --- |
| modifierItemID | `integer (ItemId)` |
| fortID | `string` |

###### Response

(no response)

###### Fort modifiers
| Item name | Item | Description |
| --- | --- | --- |
| Lure | TROY_DISK | Basic lure|

#### `attackGym(gymID, battleID, attackActions, lastRetrievedAction)` ⇒ `Promise`
###### Params
| Param | Type |
| --- | --- |
| gymID | `string` |
| battleID | `string` |
| attackActions | `repeated BattleAction` |
| lastRetrievedAction | `BattleAction` |

###### Response
| Param | Type | Description |
| --- | --- | --- |
| result | `enum (AttackGymResponse.Result)` | 0 = UNSET<br>1 = SUCCESS (success)<br>2 = ERROR\_INVALID\_ATTACK\_ACTIONS (invalid action)<br>3 = ERROR\_NOT\_IN\_RANGE (gym not in range) |
| battle_log | `BattleLog` | Log of the battle |
| battle_id | `string` | Battle ID |
| active_defender | `BattlePokemonInfo` | Current defender |
| active_attacker | `BattlePokemonInfo` | Current attacker |

#### `catchPokemon(encounterID, pokeballItemID, normalizedReticleSize, spawnPointID, hitPokemon, spinModifier, normalizedHitPosition)` ⇒ `Promise`
###### Params
| Param | Type |
| --- | --- |
| encounterID | `integer (integer (fixed64))` |
| pokeballItemID | `integer (ItemId)` |
| normalizedReticleSize | `double` |
| spawnPointID | `string` |
| hitPokemon | `boolean` |
| spinModifier | `double` |
| normalizedHitPosition | `double` |

###### Response
| Param | Type | Description |
| --- | --- | --- |
| result | `enum (CatchStatus)` | 0 = CATCH\_ERROR<br>1 = CATCH\_SUCCESS (success)<br>2 = CATCH\_ESCAPE (Pokémon escaped)<br>3 = CATCH\_FLEE (Pokémon flew away)<br>4 = CATCH\_MISSED (missed throw) |
| miss_percent | `double` | Miss percent |
| captured\_pokemonID | `integer (integer (fixed64))` | Captured Pokémon ID |
| capture_award | `CaptureAward` | Awards from capture |

#### `checkAwardedBadges()` ⇒ `Promise`
###### Params
(no parameters required)

###### Response
| Param | Type | Description |
| --- | --- | --- |
| success | `boolean` | If boolean is true, the request was successful |
| awarded_badges | `repeated BadgeType` | Badge types |
| awarded\_badge\_levels | `repeated integer (integer (int32))` | Badge levels |

#### `checkCodenameAvailable(codename)` ⇒ `Promise`
###### Params
| Param | Type |
| --- | --- |
| codename | `string` |

###### Response
| Param | Type | Description |
| --- | --- | --- |
| codename | `string` |  |
| user_message | `string` |  |
| is_assignable | `boolean` | If boolean is true, the codename is assignable |
| status | `enum (CheckCodenameAvailableResponse.Status)` | 0 = UNSET<br>1 = SUCCESS<br>2= CODENAME\_NOT\_AVAILABLE<br>3 = CODENAME\_NOT\_VALID<br>4 = CURRENT\_OWNER<br>5 = CODENAME\_CHANGE\_NOT\_ALLOWED |

#### `claimCodename(codename)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| codename | `string` |

#### `collectDailyBonus()` ⇒ `Promise`
###### Params
(no parameters required)

#### `collectDailyDefenderBonus()` ⇒ `Promise`
###### Params
(no parameters required)

#### `diskEncounter(encounterID, fortID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| encounterID | `integer (integer (uint64))` |
| fortID | `string` |

#### `downloadItemTemplates()` ⇒ `Promise`
###### Params
(no parameters required)

#### `downloadRemoteConfigVersion(platform, deviceManufacturer, deviceModel, locale, appVersion)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| platform | `enum (Platform)` |
| deviceManufacturer | `string` |
| deviceModel | `string` |
| locale | `string` |
| appVersion | `integer (uint32)` |

#### `downloadSettings(hash)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| hash | `string` |

#### `echo()` ⇒ `Promise`
###### Params
(no parameters required)

#### `encounter(encounterID, spawnPointID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| encounterID | `integer (fixed64)` |
| spawnPointID | `string` |

#### `encounterTutorialComplete(pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| pokemonID | `enum (PokemonId)` |

#### `equipBadge(badgeType)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| badgeType | `enum (BadgeType)` |

#### `evolvePokemon(pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (fixed64)` |

#### `fortDeployPokemon(fortID, pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| fortID | `string` |
| pokemonID | `integer (fixed64)` |

#### `fortDetails(fortID, fortLatitude, fortLongitude)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| fortID | `string` |
| fortLatitude | `double` |
| fortLongitude | `double` |

#### `fortRecallPokemon(fortID, pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| fortID | `string` |
| pokemonID | `integer (fixed64)` |

#### `fortSearch(fortID, fortLatitude, fortLongitude)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| fortID | `string` |
| fortLatitude | `double` |
| fortLongitude | `double` |

#### `getAssetDigest(platform, deviceManufacturer, deviceModel, locale, appVersion)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| platform | `enum (Platform)` |
| deviceManufacturer | `string` |
| deviceModel | `string` |
| locale | `string` |
| appVersion | `integer (uint32)` |

#### `getDownloadURLs(assetIDs)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| assetIDs | `string` |

#### `getGymDetails(gymID, gymLatitude, gymLongitude)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| gymID | `string` |
| gymLatitude | `double` |
| gymLongitude | `double` |

#### `getHatchedEggs()` ⇒ `Promise`
###### Params
(no parameters required)

#### `getIncensePokemon()` ⇒ `Promise`
###### Params
(no parameters required)

#### `getInventory(lastTimestamp)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| lastTimestamp | `integer (int64)` |

#### `getMapObjects(cellIDs, sinceTimestamps)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| cellIDs | `integer (uint64)` |
| sinceTimestamps | `integer (int64)` |

#### `getPlayer(appVersion)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| appVersion | `string` |

#### `getPlayerProfile(playerName)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| playerName | `string` |

#### `getSuggestedCodenames()` ⇒ `Promise`
###### Params
(no parameters required)

#### `incenseEncounter(encounterID, encounterLocation)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| encounterID | `integer (int64)` |
| encounterLocation | `string` |

#### `levelUpRewards(level)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| level | `integer (int32)` |

#### `markTutorialComplete(tutorialsCompleted, sendMarketingEmails, sendPushNotifications)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| tutorialsCompleted | `enum (TutorialState)` |
| sendMarketingEmails | `boolean` |
| sendPushNotifications | `boolean` |

#### `nicknamePokemon(pokemonID, nickname)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (fixed64)` |
| nickname | `string` |

#### `playerUpdate()` ⇒ `Promise`
###### Params
(no parameters required)

#### `recycleInventoryItem(itemID, count)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| count | `integer (int32)` |

#### `releasePokemon(pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (fixed64)` |

#### `setAvatar(skin, hair, shirt, pants, hat, shoes, gender, eyes, backpack)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| skin | `integer (int32)` |
| hair | `integer (int32)` |
| shirt | `integer (int32)` |
| pants | `integer (int32)` |
| hat | `integer (int32)` |
| shoes | `integer (int32)` |
| gender | `enum (gender)` |
| eyes | `integer (int32)` |
| backpack | `integer (int32)` |

#### `setContactSettings(sendMarketingEmails, sendPushNotifications)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| sendMarketingEmails | `boolean` |
| sendPushNotifications | `boolean` |

#### `setFavoritePokemon(pokemonID, isFavorite)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (uint64)` |
| isFavorite | `boolean` |

#### `setPlayerTeam(teamColor)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| team | `enum (TeamColor)` |

#### `sfidaActionLog()` ⇒ `Promise`
###### Params
(no parameters required)

#### `startGymBattle(gymID, attackingPokemonIDs, defendingPokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| gymID | `string` |
| attackingPokemonIDs | `integer (fixed64)` |
| defendingPokemonID | `integer (fixed64)` |

#### `upgradePokemon(pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (fixed64)` |

#### `useIncense(itemID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |

#### `useItemCapture(itemID, encounterID, spawnPointID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| encounterID | `integer (fixed64)` |
| spawnPointID | `string` |

#### `useItemEggIncubator(itemID, pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `string` |
| pokemonID | `integer (uint64)` |

#### `useItemGym(itemID, gymID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| gymID | `string` |

#### `useItemPotion(itemID, pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| pokemonID | `integer (fixed64)` |

#### `useItemRevive(itemID, pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| pokemonID | `integer (fixed64)` |

#### `useItemXPBoost(itemID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |