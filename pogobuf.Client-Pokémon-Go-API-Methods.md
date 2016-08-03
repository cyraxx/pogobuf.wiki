## `pogobuf.Client` Pokémon Go API methods

Each of these methods returns a Promise that will be resolved with the response message object (or `true` if there was no response message) unless you are using [batch mode](Usage#batch-mode).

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