* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#enums)  
  * [`SurvivorLog.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#static-methods)  
  * [`SurvivorLog.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#new)  
  * [`SurvivorLog.new_from_survivor`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#new_from_survivor)  
  * [`SurvivorLog.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#find)  
  * [`SurvivorLog.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#find_all)  
  * [`SurvivorLog.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#instance-methods)  
  * [`survivorLog:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#print)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
SurvivorLog.Property = {
    NAMESPACE            = 0  
    IDENTIFIER           = 1  
    TOKEN_NAME           = 2  
    TOKEN_STORY          = 3  
    TOKEN_ID             = 4  
    TOKEN_DEPARTED       = 5  
    TOKEN_ARRIVAL        = 6  
    SPRITE_ICON_ID       = 7  
    SPRITE_ID            = 8  
    PORTRAIT_ID          = 9  
    PORTRAIT_INDEX       = 10  
    STAT_HP_BASE         = 11  
    STAT_HP_LEVEL        = 12  
    STAT_DAMAGE_BASE     = 13  
    STAT_DAMAGE_LEVEL    = 14  
    STAT_REGEN_BASE      = 15  
    STAT_REGEN_LEVEL     = 16  
    STAT_ARMOR_BASE      = 17  
    STAT_ARMOR_LEVEL     = 18  
    SURVIVOR_ID          = 19  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The survivor log ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the survivor log is in.  
`identifier` | string | The identifier for the survivor log within the namespace.  
`token_name` | string | The localization token for the log's name.  
`token_story` | string | The localization token for the log's story.  
`token_id` | string | The localization token for the log's travel ID.  
`token_departed` | string | The localization token for the log's departure location.  
`token_arrival` | string | The localization token for the log's destination.  
`sprite_icon_id` | sprite | The grid character icon in the Logbook.  
`sprite_id` | sprite | The walk animation displayed beside the character name in the Logbook.  
`portrait_id` | sprite | The big portrait in the Logbook.  
`portrait_index` | number | The subimage of `portrait_id` to use in the Logbook.  
`stat_hp_base` | number | The base health to display.  
`stat_hp_level` | number | The health gained per level up to display.  
`stat_damage_base` | number | The base damage to display.  
`stat_damage_level` | number | The damage gained per level up to display.  
`stat_regen_base` | number | The base health regeneration to display.  
`stat_regen_level` | number | The health regeneration gained per level up to display.  
`stat_armor_base` | number | The base armor to display.  
`stat_armor_level` | number | The armor gained per level up to display.  
`survivor_id` | number | The ID of the survivor this log is linked to.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
SurvivorLog.new(identifier) -> SurvivorLog  
```

Creates a new survivor log with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the survivor log.

<br><br>

<a name="new_from_survivor"></a>
```lua
SurvivorLog.new_from_survivor(survivor) -> SurvivorLog  
```

Creates a new survivor log using an survivor as a base,  
automatically populating the log's properties and  
setting the survivor's `log_id` property.  
  
This should be called *after* setting the survivor's base and level stats.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`survivor` | Survivor | The survivor to use as a base.

<br><br>

<a name="find"></a>
```lua
SurvivorLog.find(identifier, [namespace]) -> SurvivorLog or nil  
```

Searches for the specified survivor log and returns it.  
  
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
SurvivorLog.find_all(filter, [property]) -> table  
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
`[property]` | number | *Optional.* The property to check. <br>[`SurvivorLog.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
SurvivorLog.wrap(id) -> SurvivorLog  
```

Returns an SurvivorLog wrapper containing the provided survivor log ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The survivor log ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
survivorLog:print() -> nil  
```

Prints the survivor log's properties.  

**Parameters**  
None