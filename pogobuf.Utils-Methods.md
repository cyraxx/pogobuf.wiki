## `pogobuf.Utils` methods
### `getCellIDs(lat, lng, [radius], [level])` ⇒ <code>array</code> *(static)*
Provides cell IDs of nearby cells based on the given coords and radius.

| Param | Type | Description |
| --- | --- | --- |
| lat | <code>number</code> | Latitude |
| lng | <code>number</code> | Longitude |
| radius | <code>number</code> | Radius of the square in cells _(optional)_ _(default value is 3)_ |
| level | <code>number</code> | S2 cell level _(optional)_ _(default value is 15)_ |

### `splitInventory(inventory)` ⇒ <code>object</code> *(static)*
Takes a `getInventory()` response and separates it into pokemon, items, candies, player
data, eggs, quests, and pokedex.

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

### `convertLongs(object)` ⇒ <code>object</code> *(static)*
Takes an object and converts all Long.js objects to integers or strings and returns the object with readable longs.

| Param | Type | Description |
| --- | ---| --- |
| object | <code>object</code> | An object |