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
  * [`survivorLog:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#print_properties)  
  * [`survivorLog:set_stats_base`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#set_stats_base)  
  * [`survivorLog:set_stats_level`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/SurvivorLog#set_stats_level)  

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
`token_name` | string |  
`token_story` | string |  
`token_id` | string |  
`token_departed` | string |  
`token_arrival` | string |  
`sprite_icon_id` | sprite | The grid character icon in the Logbook.  
`sprite_id` | sprite | The walk animation displayed beside the character name in the Logbook.  
`portrait_id` | sprite | The big portrait in the Logbook.  
`portrait_index` | number | The subimage of `portrait_id` to use in the Logbook.  
`stat_hp_base` | number |  
`stat_hp_level` | number |  
`stat_damage_base` | number |  
`stat_damage_level` | number |  
`stat_regen_base` | number |  
`stat_regen_level` | number |  
`stat_armor_base` | number |  
`stat_armor_level` | number |  
`survivor_id` | number |  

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
If no namespace is provided, searches in your mod's namespace first, and "ror" second.  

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

<a name="print_properties"></a>
```lua
survivorLog:print_properties() -> nil  
```

Prints the survivor log's properties.  

**Parameters**  
None

<br><br>

<a name="set_stats_base"></a>
```lua
survivorLog:set_stats_base(health, damage, regen, armor) -> nil  
```

Sets the base stats.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`health` | number | 
`damage` | number | 
`regen` | number | 
`armor` | number | 

<br><br>

<a name="set_stats_level"></a>
```lua
survivorLog:set_stats_level(health, damage, regen, armor) -> nil  
```

Sets the stats gained per level up.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`health` | number | 
`damage` | number | 
`regen` | number | 
`armor` | number | 