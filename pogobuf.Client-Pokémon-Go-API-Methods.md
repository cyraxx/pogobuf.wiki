## `pogobuf.Client` Pokémon Go API methods

Each of these methods returns a Promise that will be resolved with the response message object (or `true` if there was no response message) unless you are using [batch mode](Usage#batch-mode).

Use <kbd>⌘ (cmd)</kbd> + <kbd>F</kbd> or <kbd>CTRL</kbd> + <kbd>F</kbd> to search methods.

#### `addFortModifier(modifierItemID, fortID)` ⇒ `Promise`
Adds a modifier to a fort.
###### Params
| Name | Type |
| --- | --- |
| modifierItemID | `integer (ItemId)` |
| fortID | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (AddFortModifierResponse.Result)` | 0 = NO\_RESULT\_SET<br>1 = SUCCESS<br>2 = FORT\_ALREADY\_HAS\_MODIFIER<br>3 = TOO\_FAR\_AWAY<br>4 = NO\_ITEM\_IN\_INVENTORY<br> |
| fort\_details | `enum (FortDetailsResponse)` |  |

###### Fort modifiers
| Item name | Item | Description |
| --- | --- | --- |
| Lure | TROY_DISK | Basic lure|

#### `attackGym(gymID, battleID, attackActions, lastRetrievedAction)` ⇒ `Promise`
Attack a gym

###### Params
| Name | Type |
| --- | --- |
| gymID | `string` |
| battleID | `string` |
| attackActions | `repeated BattleAction` |
| lastRetrievedAction | `BattleAction` |

###### Response
| Name | Type | Description |
| --- | --- | --- |
| result | `enum (AttackGymResponse.Result)` | 0 = UNSET<br>1 = SUCCESS (success)<br>2 = ERROR\_INVALID\_ATTACK\_ACTIONS (invalid action)<br>3 = ERROR\_NOT\_IN\_RANGE (gym not in range) |
| battle_log | `BattleLog` | Log of the battle |
| battle_id | `string` | Battle ID |
| active_defender | `BattlePokemonInfo` | Current defender |
| active_attacker | `BattlePokemonInfo` | Current attacker |

#### `catchPokemon(encounterID, pokeballItemID, normalizedReticleSize, spawnPointID, hitPokemon, spinModifier, normalizedHitPosition)` ⇒ `Promise`
Catch a pokemon

###### Params
| Name | Type |
| --- | --- |
| encounterID | `integer (integer (fixed64))` |
| pokeballItemID | `integer (ItemId)` |
| normalizedReticleSize | `double` |
| spawnPointID | `string` |
| hitPokemon | `boolean` |
| spinModifier | `double` |
| normalizedHitPosition | `double` |

###### Response
| Name | Type | Description |
| --- | --- | --- |
| result | `enum (CatchStatus)` | 0 = CATCH\_ERROR<br>1 = CATCH\_SUCCESS (success)<br>2 = CATCH\_ESCAPE (Pokémon escaped)<br>3 = CATCH\_FLEE (Pokémon flew away)<br>4 = CATCH\_MISSED (missed throw) |
| miss_percent | `double` | Miss percent |
| captured\_pokemonID | `integer (integer (fixed64))` | Captured Pokémon ID |
| capture_award | `CaptureAward` | Awards from capture |

#### `checkAwardedBadges()` ⇒ `Promise`
Checks awarded badges

###### Params
(no parameters required)

###### Response
| Name | Type | Description |
| --- | --- | --- |
| success | `boolean` | If boolean is true, the request was successful |
| awarded_badges | `repeated BadgeType` | Badge types |
| awarded\_badge\_levels | `repeated integer (integer (int32))` | Badge levels |
| avatar\_template|_ids | `repeated string` | Avatar Template IDs |

#### `checkChallenge(isDebugRequest)` ⇒ `Promise`
Checks challenge (captcha?)

###### Params
| Name | Type |
|---|---|---|
| debug\_request | `boolean` |

###### Response
| Name | Type | Description |
|---|---|---|
| show\_challenge | `boolean` |  |
| challenge\_url | `string` |  |

#### `claimCodename(codename)` ⇒ `Promise`
Claims a codename (or username).

###### Params
| Name | Type |
|---|---|
| codename | `string` |

#### `collectDailyBonus()` ⇒ `Promise`
Collects daily bonus.

###### Params
(no parameters required)

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (CollectDailyBonusResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = FAILURE<br>3 = TOO\_SOON<br> |

#### `collectDailyDefenderBonus()` ⇒ `Promise`
Collects daily defender bonus.

###### Params
(no parameters required)

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (CollectDailyDefenderBonusResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = FAILURE<br>3 = TOO\_SOON<br>4 = NO\_DEFENDERS<br> |
| currency\_type | `string` |  |
| currency\_awarded | `integer (int32)` |  |
| defenders\_count | `integer (int32)` |  |

#### `diskEncounter(encounterID, fortID)` ⇒ `Promise`
Encounters a pokémon spawned from a lure (or a pokéstop).

###### Params
| Name | Type |
|---|---|
| encounterID | `integer (integer (uint64))` |
| fortID | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `Result` |  |
| pokemon\_data | `enum (PokemonData)` |  |
| capture\_probability | `enum (Capture.CaptureProbability)` |  |
| active\_item | `integer (ItemId)` | |

#### `downloadItemTemplates(paginate, pageOffset, pageTimestamp)` ⇒ `Promise`
Downloads item templates.

###### Params
| Name | Type |
|---|---|
| paginate | `boolean` |
| pageOffset | `integer` |
| pageTimestamp | `integer (uint64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `boolean` | 0 = UNSET<br>1 = SUCCESS<br>2 = PAGE<br>3 = RETRY |
| item\_templates | `enum (DownloadItemTemplatesResponse.ItemTemplate)` |  |
| timestamp\_ms | `integer (uint64)` |  |
| page\_offset | `integer`| |
| template\_id | `string` |  |
| pokemon\_settings | `unknown (Settings.Master.PokemonSettings)` |  |
| item\_settings | `unknown (Settings.Master.ItemSettings)` |  |
| move\_settings | `unknown (Settings.Master.MoveSettings)` |  |
| move\_sequence\_settings | `unknown (Settings.Master.MoveSequenceSettings)` |  |
| type\_effective | `unknown (Settings.Master.TypeEffectiveSettings)` |  |
| badge\_settings | `unknown (Settings.Master.BadgeSettings)` |  |
| camera | `unknown (Settings.Master.CameraSettings)` |  |
| player\_level | `unknown (Settings.Master.PlayerLevelSettings)` |  |
| gym\_level | `unknown (Settings.Master.GymLevelSettings)` |  |
| battle\_settings | `unknown (Settings.Master.GymBattleSettings)` |  |
| encounter\_settings | `unknown (Settings.Master.EncounterSettings)` |  |
| iap\_item\_display | `unknown (Settings.Master.IapItemDisplay)` |  |
| iap\_settings | `unknown (Settings.Master.IapSettings)` |  |
| pokemon\_upgrades | `unknown (Settings.Master.PokemonUpgradeSettings)` |  |
| equipped\_badges | `unknown (Settings.Master.EquippedBadgeSettings)` |  |
| quest\_settings | `unknown (Settings.Master.QuestSettings)` |  |
| avatar\_customization\_settings | `unknown (Settings.Master.AvatarCustomizationSettings)` |  |
| form\_settings | `unknown (Settings.Master.FormSettings)` |  |
| gender\_settings | `unknown (Settings.Master.GenderSettings)` |  |

#### `downloadRemoteConfigVersion(platform, deviceManufacturer, deviceModel, locale, appVersion)` ⇒ `Promise`
Sends information about device and returns with asset and item template information.

###### Params
| Name | Type |
|---|---|
| platform | `enum (Platform)` |
| deviceManufacturer | `string` |
| deviceModel | `string` |
| locale | `string` |
| appVersion | `integer (uint32)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (DownloadRemoteConfigVersionResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br> |
| item\_templates\_timestamp\_ms | `integer (uint64)` |  |
| asset\_digest\_timestamp\_ms | `integer (uint64)` |  |

#### `downloadSettings(hash)` ⇒ `Promise`
Fetches settings.

###### Params
| Name | Type |
|---|---|
| hash | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| error | `string` |  |
| hash | `string` |  |
| settings | `unknown (Settings.GlobalSettings)` |  |

#### `echo()` ⇒ `Promise`
###### Params
(no parameters required)

###### Response
| Name | Type | Description |
|---|---|---|
| context | `string` |  |

#### `encounter(encounterID, spawnPointID)` ⇒ `Promise`
Encounters a wild pokemon.

###### Params
| Name | Type |
|---|---|
| encounterID | `integer (fixed64)` |
| spawnPointID | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| wild\_pokemon | `unknown (Map.Pokemon.WildPokemon)` |  |
| background | `Background` |  |
| status | `Status` |  |
| capture\_probability | `enum (Capture.CaptureProbability)` |  |
| active\_item | `integer (ItemId)` | |

#### `encounterTutorialComplete(pokemonID)` ⇒ `Promise`
Triggered when player catches one of the starter pokémon.

###### Params
| Name | Type |
|---|---|
| pokemonID | `enum (PokemonId)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (EncounterTutorialCompleteResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_INVALID\_POKEMON<br> |
| pokemon\_data | `enum (PokemonData)` |  |
| capture\_award | `enum (Capture.CaptureAward)` |  |

#### `equipBadge(badgeType)` ⇒ `Promise`
Equips a badge.

###### Params
| Name | Type |
|---|---|
| badgeType | `enum (BadgeType)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (EquipBadgeResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = COOLDOWN\_ACTIVE<br>3 = NOT\_QUALIFIED<br> |
| equipped | `enum (Player.EquippedBadge)` |  |

#### `evolvePokemon(pokemonID, evolutionRequirementItemID)` ⇒ `Promise`
Evolves a pokémon. Requirement item is optional.

###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (fixed64)` |
| evolutionRequirementItemID | `integer (ItemId)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (EvolvePokemonResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = FAILED\_POKEMON\_MISSING<br>3 = FAILED\_INSUFFICIENT\_RESOURCES<br>4 = FAILED\_POKEMON\_CANNOT\_EVOLVE<br>5 = FAILED\_POKEMON\_IS\_DEPLOYED<br> |
| evolved\_pokemon\_data | `enum (PokemonData)` |  |
| experience\_awarded | `integer (int32)` |  |
| candy\_awarded | `integer (int32)` |  |

#### `fortDeployPokemon(fortID, pokemonID)` ⇒ `Promise`
Deploys a pokémon to a gym (or fort).

###### Params
| Name | Type |
|---|---|
| fortID | `string` |
| pokemonID | `integer (fixed64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (FortDeployPokemonResponse.Result)` | 0 = NO\_RESULT\_SET<br>1 = SUCCESS<br>2 = ERROR\_ALREADY\_HAS\_POKEMON\_ON\_FORT<br>3 = ERROR\_OPPOSING\_TEAM\_OWNS\_FORT<br>4 = ERROR\_FORT\_IS\_FULL<br>5 = ERROR\_NOT\_IN\_RANGE<br>6 = ERROR\_PLAYER\_HAS\_NO\_TEAM<br>7 = ERROR\_POKEMON\_NOT\_FULL\_HP<br>8 = ERROR\_PLAYER\_BELOW\_MINIMUM\_LEVEL<br>9 = ERROR\_POKEMON\_IS\_BUDDY |
| fort\_details | `enum (FortDetailsResponse)` |  |
| pokemon\_data | `enum (PokemonData)` |  |
| gym\_state | `enum (Gym.GymState)` |  |

#### `fortDetails(fortID, fortLatitude, fortLongitude)` ⇒ `Promise`
Fetches information (team, pokémons, image, description, etc.) about a pokéstop or a gym (fort).

###### Params
| Name | Type |
|---|---|
| fortID | `string` |
| fortLatitude | `double` |
| fortLongitude | `double` |

###### Response
| Name | Type | Description |
|---|---|---|
| fort\_id | `string` |  |
| team\_color | `enum (TeamColor)` |  |
| pokemon\_data | `enum (PokemonData)` |  |
| name | `string` |  |
| image\_urls | `string` |  |
| fp | `integer (int32)` |  |
| stamina | `integer (int32)` |  |
| max\_stamina | `integer (int32)` |  |
| type | `unknown (Map.Fort.FortType)` |  |
| latitude | `double` |  |
| longitude | `double` |  |
| description | `string` |  |
| modifiers | `unknown (Map.Fort.FortModifier)` |  |

#### `fortRecallPokemon(fortID, pokemonID)` ⇒ `Promise`
Recalls a fort pokémon.

###### Params
| Name | Type |
|---|---|
| fortID | `string` |
| pokemonID | `integer (fixed64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (FortRecallPokemonResponse.Result)` | 0 = NO\_RESULT\_SET<br>1 = SUCCESS<br>2 = ERROR\_NOT\_IN\_RANGE<br>3 = ERROR\_POKEMON\_NOT\_ON\_FORT<br>4 = ERROR\_NO\_PLAYER<br> |
| fort\_details | `enum (FortDetailsResponse)` |  |

#### `fortSearch(fortID, fortLatitude, fortLongitude)` ⇒ `Promise`
Searches a fort (collects items from a pokéstop).

###### Params
| Name | Type |
|---|---|
| fortID | `string` |
| fortLatitude | `double` |
| fortLongitude | `double` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (FortSearchResponse.Result)` | 0 = NO\_RESULT\_SET<br>1 = SUCCESS<br>2 = OUT\_OF\_RANGE<br>3 = IN\_COOLDOWN\_PERIOD<br>4 = INVENTORY\_FULL<br>5 = EXCEEDED\_DAILY\_LIMIT |
| items\_awarded | `unknown (Inventory.Item.ItemAward)` |  |
| gems\_awarded | `integer (int32)` |  |
| pokemon\_data\_egg | `enum (PokemonData)` |  |
| experience\_awarded | `integer (int32)` |  |
| cooldown\_complete\_timestamp\_ms | `integer (int64)` |  |
| chain\_hack\_sequence\_number | `integer (int32)` |  |

#### `getAssetDigest(platform, deviceManufacturer, deviceModel, locale, appVersion)` ⇒ `Promise`
Fetches the asset digest.

###### Params
| Name | Type |
|---|---|
| platform | `enum (Platform)` |
| deviceManufacturer | `string` |
| deviceModel | `string` |
| locale | `string` |
| appVersion | `integer (uint32)` |

###### Response
| Name | Type | Description |
|---|---|---|
| digest | `enum (AssetDigestEntry)` |  |
| timestamp\_ms | `integer (uint64)` |  |

#### `getBuddyWalked()` ⇒ `Promise`
###### Params
No parameters for message GetBuddyWalkedMessage

###### Response
| Name | Type | Description |
|---|---|---|
| success | `boolean` |  |
| family\_candy\_id | enum (PokemonFamilyId) |  |
| candy\_earned\_count | integer (int32) |  |

#### `getDownloadURLs(assetIDs)` ⇒ `Promise`
Fetches download URLs.

###### Params
| Name | Type |
|---|---|
| assetIDs | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| download\_urls | `enum (DownloadUrlEntry)` |  |

#### `getGymDetails(gymID, gymLatitude, gymLongitude, clientVersion)` ⇒ `Promise`
Fetches information about a gym.

###### Params
| Name | Type |
|---|---|
| gymID | `string` |
| gymLatitude | `double` |
| gymLongitude | `double` |
| clientVersion | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| gym\_state | `enum (Gym.GymState)` |  |
| name | `string` |  |
| urls | `string` |  |
| result | enum (GetGymDetailsResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_NOT\_IN\_RANGE<br> |
| description | `string` |  |
| secondary\_url | `string` | |

#### `getHatchedEggs()` ⇒ `Promise`
Returns all hatched eggs and information about them.

###### Params
(no parameters required)

###### Response
| Name | Type | Description |
|---|---|---|
| success | `boolean` |  |
| pokemon\_id | `integer (fixed64)` |  |
| experience\_awarded | `integer (int32)` |  |
| candy\_awarded | `integer (int32)` |  |
| stardust\_awarded | `integer (int32)` |  |
| hatched\_pokemon | `enum (PokemonData)` |  |

#### `getIncensePokemon()` ⇒ `Promise`
Fetches pokémons in an incense.

###### Params
(no parameters required)

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (GetIncensePokemonResponse.Result)` | 0 = INCENSE\_ENCOUNTER\_UNKNOWN<br>1 = INCENSE\_ENCOUNTER\_AVAILABLE<br>2 = INCENSE\_ENCOUNTER\_NOT\_AVAILABLE<br> |
| pokemon\_id | `enum (PokemonId)` |  |
| latitude | `double` |  |
| longitude | `double` |  |
| encounter\_location | `string` |  |
| encounter\_id | `integer (fixed64)` |  |
| disappear\_timestamp\_ms | `integer (int64)` |  |
| pokemon\_display | `Data.PokemonDisplay` | |

#### `getInventory(lastTimestamp)` ⇒ `Promise`
Fetches the inventory with a delta (0 = load all).

###### Params
| Name | Type |
|---|---|
| lastTimestamp | `integer (int64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| success | `boolean` |  |
| inventory\_delta | `unknown (Inventory.InventoryDelta)` |  |

#### `getMapObjects(cellIDs, sinceTimestamps)` ⇒ `Promise`
Fetches all objects in the map.

###### Params
| Name | Type |
|---|---|
| cellIDs | `integer (uint64)` |
| sinceTimestamps | `integer (int64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| map\_cells | `unknown (Map.MapCell)` |  |
| status | `unknown (Map.MapObjectsStatus)` |  |
| time\_of\_day | `enum (GetMapObjectsReponse.TimeOfDay)` | 0 = NONE<br>1 = DAY<br>2 = NIGHT |

#### `getPlayer()` ⇒ `Promise`
Fetches player information.

###### Params
| Name | Type |
|---|---|
| country | `string` |
| language | `string` |
| timezone | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (GetPlayerProfileResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br> |
| start\_time | `integer (int64)` |  |
| badges | `enum (PlayerBadge)` |  |

#### `getPlayerProfile(playerName)` ⇒ `Promise`
Fetches player's profile.

###### Params
| Name | Type |
|---|---|
| playerName | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| success | `boolean` |  |
| player\_data | `enum (PlayerData)` |  |

#### `incenseEncounter(encounterID, encounterLocation)` ⇒ `Promise`
Triggered when encountering a pokémon spawned from an incense.

###### Params
| Name | Type |
|---|---|
| encounterID | `integer (int64)` |
| encounterLocation | `string` |
| active\_item | `integer (ItemId)` |  |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (IncenseEncounterResponse.Result)` | 0 = INCENSE\_ENCOUNTER\_UNKNOWN<br>1 = INCENSE\_ENCOUNTER\_SUCCESS<br>2 = INCENSE\_ENCOUNTER\_NOT\_AVAILABLE<br>3 = POKEMON\_INVENTORY\_FULL<br> |
| pokemon\_data | `enum (PokemonData)` |  |
| capture\_probability | `enum (Capture.CaptureProbability)` |  |

#### `levelUpRewards(level)` ⇒ `Promise`
Requests rewards when level upping.

###### Params
| Name | Type |
|---|---|
| level | `integer (int32)` |
| avatar_template_ids | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (LevelUpRewardsResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = AWARDED\_ALREADY<br> |
| items\_awarded | `unknown (Inventory.Item.ItemAward)` |  |
| items\_unlocked | `unknown (Inventory.Item.ItemId)` |  |

#### `listAvatarCustomizations(avatarType, slots, filters, start, limit) ⇒ `Promise`
##### Params
| Name | Type |
|---|---|
| avatarType | `enum (Data.Player.PlayerAvatarType)` |
| slots | `enum (Enums.Slot)[]` |
| filters | `enum (Enums.Fliter)[]` |
| start | `integer` |
| limit | `integer` |

##### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (ListAvatarCustomizationsResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = FAILURE |
| avatar\_customizations | `Data.Avatar.AvatarCustomization` |

#### `markTutorialComplete(tutorialsCompleted, sendMarketingEmails, sendPushNotifications)` ⇒ `Promise`
Completes the tutorial.

###### Params
| Name | Type |
|---|---|
| tutorialsCompleted | `enum (TutorialState)` |
| sendMarketingEmails | `boolean` |
| sendPushNotifications | `boolean` |

###### Response
| Name | Type | Description |
|---|---|---|
| success | `boolean` |  |
| player\_data | `enum (PlayerData)` |  |

#### `nicknamePokemon(pokemonID, nickname)` ⇒ `Promise`
Gives a nickname to a pokémon.

###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (fixed64)` |
| nickname | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (NicknamePokemonResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_INVALID\_NICKNAME<br>3 = ERROR\_POKEMON\_NOT\_FOUND<br>4 = ERROR\_POKEMON\_IS\_EGG<br> |

#### `recycleInventoryItem(itemID, count)` ⇒ `Promise`
Deletes an inventory item.

###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| count | `integer (int32)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (RecycleInventoryItemResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_NOT\_ENOUGH\_COPIES<br>3 = ERROR\_CANNOT\_RECYCLE\_INCUBATORS<br> |
| new\_count | `integer (int32)` |  |

#### `releasePokemon(pokemonIDs)` ⇒ `Promise`
Releases (or transfers) one or multiple pokémon.

###### Params
| Name | Type |
|---|---|
| pokemonIDs | `integer (fixed64)` or `integer[]` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (ReleasePokemonResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = POKEMON\_DEPLOYED<br>3 = FAILED<br>4 = ERROR\_POKEMON\_IS\_EGG<br>5 = ERROR\_POKEMON\_IS\_BUDDY |
| candy\_awarded | `integer (int32)` |  |

#### `setAvatar(skin, hair, shirt, pants, hat, shoes, avatar, eyes, backpack)` ⇒ `Promise`
Changes player's avatar.

###### Params
| Name | Type |
|---|---|
| skin | `integer (int32)` |
| hair | `integer (int32)` |
| shirt | `integer (int32)` |
| pants | `integer (int32)` |
| hat | `integer (int32)` |
| shoes | `integer (int32)` |
| avatar | `integer (int32)` |
| eyes | `integer (int32)` |
| backpack | `integer (int32)` |

###### Response
| Name | Type | Description |
|---|---|---|
| status | `enum (SetAvatarResponse.Status)` | 0 = UNSET<br>1 = SUCCESS<br>2 = AVATAR\_ALREADY\_SET<br>3 = FAILURE<br>4 = SLOT\_NOT\_ALLOWED<br>5 = ITEM\_NOT\_OWNED<br>6 = INVALID\_AVATAR\_TYPE |
| player\_data | `enum (PlayerData)` |  |

#### `setAvatarItemAsViewed(avatarTemplateID)` ⇒ `Promise`
##### Params
| Name | Type |
|---|---|
| avatarTemplateIDs | `string[]` |

##### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (SetAvatarItemAsViewedReponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = FAILURE |

#### `setBuddyPokemon(pokemonID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|---|
| pokemon\_id | `integer (fixed64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| status | `enum (SetBuddyPokemonResponse.Result)` | 0 = UNEST<br>1 = SUCCESS<br>2 = ERROR\_POKEMON\_DEPLOYED<br>3 = ERROR\_POKEMON\_NOT\_OWNED<br>4 = ERROR\_POKEMON\_IS\_EGG |
| updated\_buddy | `enum (Data.BuddyPokemon)` |  |

#### `setContactSettings(sendMarketingEmails, sendPushNotifications)` ⇒ `Promise`
Sets contact settings.

###### Params
| Name | Type |
|---|---|
| sendMarketingEmails | `boolean` |
| sendPushNotifications | `boolean` |

###### Response
| Name | Type | Description |
|---|---|---|
| status | `enum (SetContactSettingsResponse.Status)` | 0 = UNSET<br>1 = SUCCESS<br>2 = FAILURE<br> |
| player\_data | `enum (PlayerData)` |  |

#### `setFavoritePokemon(pokemonID, isFavorite)` ⇒ `Promise`
Sets a pokémon as a favorite.

###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (uint64)` |
| isFavorite | `boolean` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (SetFavoritePokemonResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_POKEMON\_NOT\_FOUND<br>3 = ERROR\_POKEMON\_IS\_EGG<br> |

#### `setPlayerTeam(teamColor)` ⇒ `Promise`
Sets player's team (can be set only once).

###### Params
| Name | Type |
|---|---|
| team | `enum (TeamColor)` |

###### Response
| Name | Type | Description |
|---|---|---|
| status | `enum (SetPlayerTeamResponse.Status)` | 0 = UNSET<br>1 = SUCCESS<br>2 = TEAM\_ALREADY\_SET<br>3 = FAILURE<br> |
| player\_data | `enum (PlayerData)` |  |

#### `sfidaActionLog()` ⇒ `Promise`
###### Params
(no parameters required)

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (SfidaActionLogResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br> |
| log\_entries | `enum (Logs.ActionLogEntry)` |  |

#### `startGymBattle(gymID, attackingPokemonIDs, defendingPokemonID)` ⇒ `Promise`
Starts a gym battle.

###### Params
| Name | Type |
|---|---|
| gymID | `string` |
| attackingPokemonIDs | `integer (fixed64)` |
| defendingPokemonID | `integer (fixed64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (StartGymBattleResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_GYM\_NOT\_FOUND<br>3 = ERROR\_GYM\_NEUTRAL<br>4 = ERROR\_GYM\_WRONG\_TEAM<br>5 = ERROR\_GYM\_EMPTY<br>6 = ERROR\_INVALID\_DEFENDER<br>7 = ERROR\_TRAINING\_INVALID\_ATTACKER\_COUNT<br>8 = ERROR\_ALL\_POKEMON\_FAINTED<br>9 = ERROR\_TOO\_MANY\_BATTLES<br>10 = ERROR\_TOO\_MANY\_PLAYERS<br>11 = ERROR\_GYM\_BATTLE\_LOCKOUT<br>12 = ERROR\_PLAYER\_BELOW\_MINIMUM\_LEVEL<br>13 = ERROR\_NOT\_IN\_RANGE<br> |
| battle\_start\_timestamp\_ms | `integer (int64)` |  |
| battle\_end\_timestamp\_ms | `integer (int64)` |  |
| battle\_id | `string` |  |
| defender | `enum (Battle.BattleParticipant)` |  |
| battle\_log | `enum (Battle.BattleLog)` |  |

#### `upgradePokemon(pokemonID)` ⇒ `Promise`
Upgrades or powers up a pokémon.

###### Params
| Name | Type |
|---|---|
| pokemonID | `integer (fixed64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (UpgradePokemonResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_POKEMON\_NOT\_FOUND<br>3 = ERROR\_INSUFFICIENT\_RESOURCES<br>4 = ERROR\_UPGRADE\_NOT\_AVAILABLE<br>5 = ERROR\_POKEMON\_IS\_DEPLOYED<br> |
| upgraded\_pokemon | `enum (PokemonData)` |  |

#### `useIncense(itemID)` ⇒ `Promise`
Uses an incense.

###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (UseIncenseResponse.Result)` | 0 = UNKNOWN<br>1 = SUCCESS<br>2 = INCENSE\_ALREADY\_ACTIVE<br>3 = NONE\_IN\_INVENTORY<br>4 = LOCATION\_UNSET<br> |
| applied\_incense | `unknown (Inventory.AppliedItem)` |  |

#### `useItemCapture(itemID, encounterID, spawnPointID)` ⇒ `Promise`
Uses a razz berry (legacy).

###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| encounterID | `integer (fixed64)` |
| spawnPointID | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| success | `boolean` |  |
| item\_capture\_mult | `double` |  |
| item\_flee\_mult | `double` |  |
| stop\_movement | `boolean` |  |
| stop\_attack | `boolean` |  |
| target\_max | `boolean` |  |
| target\_slow | `boolean` |  |

#### `useItemEggIncubator(itemID, pokemonID)` ⇒ `Promise`
Adds an egg to an incubator.

###### Params
| Name | Type |
|---|---|
| itemID | `string` |
| pokemonID | `integer (uint64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (UseItemEggIncubatorResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_INCUBATOR\_NOT\_FOUND<br>3 = ERROR\_POKEMON\_EGG\_NOT\_FOUND<br>4 = ERROR\_POKEMON\_ID\_NOT\_EGG<br>5 = ERROR\_INCUBATOR\_ALREADY\_IN\_USE<br>6 = ERROR\_POKEMON\_ALREADY\_INCUBATING<br>7 = ERROR\_INCUBATOR\_NO\_USES\_REMAINING<br> |
| egg\_incubator | `unknown (Inventory.EggIncubator)` |  |

#### `useItemEncounter(itemID, encounterID, spawnPointGUID)` ⇒ `Promise`
Uses a berry.

###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| encounterID | `integer (fixed64)` |
| spawnPointGUID | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| status | `Status` |  |
| capture\_probability | `enum (Capture.CaptureProbability)` |  |
| active\_item | `integer (ItemId)` | |

#### `useItemGym(itemID, gymID)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| gymID | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | enum (UseItemGymResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_CANNOT\_USE<br>3 = ERROR\_NOT\_IN\_RANGE<br> |
| updated\_gp | `integer (int64)` |  |

#### `useItemPotion(itemID, pokemonID)` ⇒ `Promise`
Uses a potion to a pokémon.

###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| pokemonID | `integer (fixed64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (UseItemPotionResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_NO\_POKEMON<br>3 = ERROR\_CANNOT\_USE<br>4 = ERROR\_DEPLOYED\_TO\_FORT<br> |
| stamina | `integer (int32)` |  |

#### `useItemRevive(itemID, pokemonID)` ⇒ `Promise`
Uses a revive to a pokémon.

###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |
| pokemonID | `integer (fixed64)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (UseItemReviveResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_NO\_POKEMON<br>3 = ERROR\_CANNOT\_USE<br>4 = ERROR\_DEPLOYED\_TO\_FORT<br> |

#### `useItemXPBoost(itemID)` ⇒ `Promise`
Uses a lucky egg.

###### Params
| Name | Type |
|---|---|
| itemID | `integer (ItemId)` |

###### Response
| Name | Type | Description |
|---|---|---|
| result | `enum (UseItemXpBoostResponse.Result)` | 0 = UNSET<br>1 = SUCCESS<br>2 = ERROR\_INVALID\_ITEM\_TYPE<br>3 = ERROR\_XP\_BOOST\_ALREADY\_ACTIVE<br>4 = ERROR\_NO\_ITEMS\_REMAINING<br>5 = ERROR\_LOCATION\_UNSET<br> |
| applied\_items | `unknown (Inventory.AppliedItems)` |  |

#### `verifyChallenge(token)` ⇒ `Promise`
###### Params
| Name | Type |
|---|---|
| token | `string` |

###### Response
| Name | Type | Description |
|---|---|---|
| success | `boolean` |  |