# Game Object Model Definitions

## Objects

### World Map
- geohashes : Object - A JavaScript object where geohash strings are keys and `Geohash` objects are values.
- worldEncounters : Object - A JavaScript object where World Encounter IDs are keys and `World Encounter` objects are values.
- players : Object - A JavaScript object where `Player` IDs are keys and `Player` objects are values.
- items : Object - A JavaScript object where `Item` IDs are keys and `Item` objects are values.

### Geohash
- idGeohash : String - We can probably use the value from `geohashString` for this but adding this to keep consistency between object models.
- geohashString : String
- boundingBox : Object
  - topLeft : Number
  - topRight : Number
  - bottomLeft : Number
  - bottomRight : Number
- worldEncounterCollection : Array - List of `World Encounter` IDs.
- playerCollection : Array - List of `Player` IDs representing all players that are currently in this Geohash.

### World Encounter
 - idGeohash : String - The ID of the `Geohash` that this `World Encounter` belongs to.
 - latitude : Number
 - longitude : Number
 - itemCollection : Array - List of `Item` IDs representing all items associated with this `World Encounter`.
 - actions : Array - List of actions that can be performed on this item.

### Item
- idItem : String
- idOwner : String - ID of the game object that owns this `Item`.  Will most commonly refer to a `World Encounter` or `Player` object.
- tags : Array - List of categories that describe this `Item`.  This is meant to inform clients about how an Item can be user or applied.

### Player
- idPlayer : String
- inventory : Array - List of `Item` IDs that represent things that the `Player` instance owns.
- latitude : Number
- longitude : Number