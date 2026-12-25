* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#enums)  
  * [`MonsterCard.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#Property)  
  * [`MonsterCard.SpawnType`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#SpawnType)  
  * [`MonsterCard.DissonanceType`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#DissonanceType)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#static-methods)  
  * [`MonsterCard.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#new)  
  * [`MonsterCard.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#find)  
  * [`MonsterCard.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#find_all)  
  * [`MonsterCard.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#instance-methods)  
  * [`monsterCard:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#print)  
  * [`monsterCard:set_object`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#set_object)  
  * [`monsterCard:set_dissonance_type`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#set_dissonance_type)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
MonsterCard.Property = {
    NAMESPACE          = 0  
    IDENTIFIER         = 1  
    SPAWN_TYPE         = 2  
    SPAWN_COST         = 3  
    OBJECT_ID          = 4  
    IS_BOSS            = 5  
    IS_NEW_ENEMY       = 6  
    ELITE_LIST         = 7  
    CAN_BE_BLIGHTED    = 8  
}
```

<a name="SpawnType"></a>
```lua
MonsterCard.SpawnType = {
    CLASSIC      = 0  
    NEARBY       = 1  
    OFFSCREEN    = 2  
    ORIGIN       = 3  
}
```

<a name="DissonanceType"></a>
```lua
MonsterCard.DissonanceType = {
    BASIC     = 1  
    STRONG    = 2  
    BOSS      = 3  
    NONE      = 4  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The monster card ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the monster card is in.  
`identifier` | string | The identifier for the monster card within the namespace.  
`spawn_type` | number |  
`spawn_cost` | number |  
`object_id` | number |  
`is_boss` | bool |  
`is_new_enemy` | bool |  
`elite_list` | |  
`can_be_blighted` | bool |  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
MonsterCard.new(identifier) -> MonsterCard  
```

Creates a new card with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the card.

<br><br>

<a name="find"></a>
```lua
MonsterCard.find(identifier, [namespace]) -> MonsterCard or nil  
```

Searches for the specified monster card and returns it.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier to search for.
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="find_all"></a>
```lua
MonsterCard.find_all(filter, [property]) -> table  
```

Returns a table of monster cards matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`MonsterCard.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
MonsterCard.wrap(id) -> MonsterCard  
```

Returns an MonsterCard wrapper containing the provided monster card ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The monster card ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
monsterCard:print() -> nil  
```

Prints the monster card's properties.  

**Parameters**  
None

<br><br>

<a name="set_object"></a>
```lua
monsterCard:set_object(object) -> Instance  
```

Assigns a monster to the card, accounting for boss monsters.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`object` | Object | The object to set.

<br><br>

<a name="set_dissonance_type"></a>
```lua
monsterCard:set_dissonance_type(dissonance_type) -> nil  
```

Adds the monster card to the corresponding dissonance list.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`dissonance_type` | number | The [`MonsterCard.DissonanceType`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard#DissonanceType) to set the card to.