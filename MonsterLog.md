* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#enums)  
  * [`MonsterLog.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#static-methods)  
  * [`MonsterLog.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#find)  
  * [`MonsterLog.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#find_all)  
  * [`MonsterLog.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#instance-methods)  
  * [`monsterLog:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#print)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
MonsterLog.Property = {
    NAMESPACE                        = 0  
    IDENTIFIER                       = 1  
    TOKEN_NAME                       = 2  
    TOKEN_STORY                      = 3  
    SPRITE_ID                        = 4  
    PORTRAIT_ID                      = 5  
    PORTRAIT_INDEX                   = 6  
    SPRITE_OFFSET_X                  = 7  
    SPRITE_OFFSET_Y                  = 8  
    SPRITE_FORCE_HORIZONTAL_ALIGN    = 9  
    SPRITE_HEIGHT_OFFSET             = 10  
    STAT_HP                          = 11  
    STAT_DAMAGE                      = 12  
    STAT_SPEED                       = 13  
    LOG_BACKDROP_INDEX               = 14  
    OBJECT_ID                        = 15  
    ENEMY_OBJECT_IDS_KILLS           = 16  
    ENEMY_OBJECT_IDS_DEATHS          = 17  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The monster log ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the monster log is in.  
`identifier` | string | The identifier for the monster log within the namespace.  
`token_name` | string |  
`token_story` | string |  
`sprite_id` | sprite |  
`portrait_id` | |  
`portrait_index` | |  
`sprite_offset_x` | number |  
`sprite_offset_y` | number |  
`sprite_force_horizontal_align` | bool |  
`sprite_height_offset` | number |  
`stat_hp` | number |  
`stat_damage` | number |  
`stat_speed` | number |  
`log_backdrop_index` | |  
`object_id` | number |  
`enemy_object_ids_kills` | |  
`enemy_object_ids_deaths` | |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
MonsterLog.find(identifier, [namespace]) -> MonsterLog or nil  
```

Searches for the specified monster log and returns it.  
  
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
MonsterLog.find_all(filter, [property]) -> table  
```

Returns a table of monster logs matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`MonsterLog.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterLog#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
MonsterLog.wrap(id) -> MonsterLog  
```

Returns an MonsterLog wrapper containing the provided monster log ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The monster log ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
monsterLog:print() -> nil  
```

Prints the monster log's properties.  

**Parameters**  
None