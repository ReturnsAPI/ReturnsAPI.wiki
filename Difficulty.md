* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#enums)  
  * [`Difficulty.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#static-methods)  
  * [`Difficulty.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#new)  
  * [`Difficulty.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#find)  
  * [`Difficulty.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#find_all)  
  * [`Difficulty.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#instance-methods)  
  * [`difficulty:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#print)  
  * [`difficulty:is_active`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#is_active)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Difficulty.Property = {
    NAMESPACE               = 0  
    IDENTIFIER              = 1  
    TOKEN_NAME              = 2  
    TOKEN_DESCRIPTION       = 3  
    SPRITE_ID               = 4  
    SPRITE_LOADOUT_ID       = 5  
    PRIMARY_COLOR           = 6  
    SOUND_ID                = 7  
    DIFF_SCALE              = 8  
    GENERAL_SCALE           = 9  
    POINT_SCALE             = 10  
    IS_MONSOON_OR_HIGHER    = 11  
    ALLOW_BLIGHT_SPAWNS     = 12  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The difficulty ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the difficulty is in.  
`identifier` | string | The identifier for the difficulty within the namespace.  
`token_name` | string | The localization token for the difficulty's name.  
`token_description` | string | The localization token for the difficulty's description.  
`sprite_id` | sprite | The sprite ID for the small difficulty icon while in a run.  
`sprite_loadout_id` | sprite | The sprite ID for the difficulty icon in the character select screen.  
`primary_color` | color | The text color for the difficulty.  
`sound_id` | sound | The sound ID for when the difficulty is selected.  
`diff_scale` | number | Affects enemy stat scaling. <br>Drizzle - `0.06` <br>Rainstorm - `0.12` <br>Monsoon - `0.16`  
`general_scale` | number | Affects multiple values (timer, costs, stats, etc.) <br>Drizzle - `1` <br>Rainstorm - `2` <br>Monsoon - `3`  
`point_scale` | number | Affects director credit scaling. <br>Drizzle - `1` <br>Rainstorm - `1` <br>Monsoon - `1.7`  
`is_monsoon_or_higher` | bool | If `true`, the difficulty will be classified as being at least as hard as Monsoon.  
`allow_blight_spawns` | bool | If `true`, blighted elites are allowed to spawn.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Difficulty.new(identifier) -> Difficulty  
```

Creates a new difficulty with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the difficulty.

<br><br>

<a name="find"></a>
```lua
Difficulty.find(identifier, [namespace]) -> Difficulty or nil  
```

Searches for the specified difficulty and returns it.  
  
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
Difficulty.find_all(filter, [property]) -> table  
```

Returns a table of difficulties matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Difficulty.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Difficulty.wrap(id) -> Difficulty  
```

Returns an Difficulty wrapper containing the provided difficulty ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The difficulty ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
difficulty:print() -> nil  
```

Prints the difficulty's properties.  

**Parameters**  
None

<br><br>

<a name="is_active"></a>
```lua
difficulty:is_active() -> bool  
```

Returns `true` if the difficulty is currently active.  
Can only be `true` while in a run.  

**Parameters**  
None