* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#enums)  
  * [`Elite.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#static-methods)  
  * [`Elite.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#new)  
  * [`Elite.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#find)  
  * [`Elite.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#find_all)  
  * [`Elite.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#instance-methods)  
  * [`elite:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#print)  
  * [`elite:set_palette`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#set_palette)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Elite.Property = {
    NAMESPACE         = 0  
    IDENTIFIER        = 1  
    TOKEN_NAME        = 2  
    PALETTE           = 3  
    BLEND_COL         = 4  
    HEALTHBAR_ICON    = 5  
    EFFECT_DISPLAY    = 6  
    ON_APPLY          = 7  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The elite ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the elite is in.  
`identifier` | string | The identifier for the elite within the namespace.  
`token_name` | string |  
`palette` | sprite |  
`blend_col` | color |  
`healthbar_icon` | sprite |  
`effect_display` | EffectDisplay |  
`on_apply` | number | The ID of the callback that runs when the elite type is applied to an actor. <br>The callback function should have the argument `actor`.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Elite.new(identifier) -> Elite  
```

Creates a new elite type with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the elite type.

<br><br>

<a name="find"></a>
```lua
Elite.find(identifier, [namespace]) -> Elite or nil  
```

Searches for the specified elite and returns it.  
  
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
Elite.find_all(filter, [property]) -> table  
```

Returns a table of elites matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Elite.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Elite.wrap(id) -> Elite  
```

Returns an Elite wrapper containing the provided elite ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The elite ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
elite:print() -> nil  
```

Prints the elite's properties.  

**Parameters**  
None

<br><br>

<a name="set_palette"></a>
```lua
elite:set_palette(palette) -> nil  
```

Sets the palette sprite of the elite type.  
  
This also calls `GM.elite_generate_palettes()`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`palette` | sprite | The palette sprite to set.