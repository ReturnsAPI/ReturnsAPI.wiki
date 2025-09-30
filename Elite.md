* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#enums)  
  * [`Elite.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#static-methods)  
  * [`Elite.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#find)  
  * [`Elite.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#find_all)  
  * [`Elite.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#instance-methods)  
  * [`elite:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Elite#print_properties)  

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
`palette` | |  
`blend_col` | color |  
`healthbar_icon` | |  
`effect_display` | EffectDisplay |  
`on_apply` | number |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
Elite.find(identifier, [namespace]) -> Elite or nil  
```

Searches for the specified elite and returns it.  
If no namespace is provided, searches in your mod's namespace first, and "ror" second.  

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

<a name="print_properties"></a>
```lua
elite:print_properties() -> nil  
```

Prints the elite's properties.  

**Parameters**  
None