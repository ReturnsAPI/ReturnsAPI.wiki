* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#enums)  
  * [`Difficulty.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#static-methods)  
  * [`Difficulty.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#find)  
  * [`Difficulty.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#find_all)  
  * [`Difficulty.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#instance-methods)  
  * [`difficulty:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Difficulty#print_properties)  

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
`token_name` | string |  
`token_description` | string |  
`sprite_id` | sprite |  
`sprite_loadout_id` | sprite |  
`primary_color` | color |  
`sound_id` | sound |  
`diff_scale` | number |  
`general_scale` | number |  
`point_scale` | number |  
`is_monsoon_or_higher` | bool |  
`allow_blight_spawns` | bool |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
Difficulty.find(identifier, [namespace]) -> Difficulty or nil  
```

Searches for the specified difficulty and returns it.  
If no namespace is provided, searches in your mod's namespace first, and "ror" second.  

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

Returns a table of difficultys matching the specified filter and property.  
  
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

<a name="print_properties"></a>
```lua
difficulty:print_properties() -> nil  
```

Prints the difficulty's properties.  

**Parameters**  
None