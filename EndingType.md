* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#enums)  
  * [`EndingType.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#static-methods)  
  * [`EndingType.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#find)  
  * [`EndingType.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#find_all)  
  * [`EndingType.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#instance-methods)  
  * [`endingType:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#print)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
EndingType.Property = {
    NAMESPACE        = 0  
    IDENTIFIER       = 1  
    PRIMARY_COLOR    = 2  
    IS_VICTORY       = 3  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ending type ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the ending type is in.  
`identifier` | string | The identifier for the ending type within the namespace.  
`primary_color` | color |  
`is_victory` | bool |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
EndingType.find(identifier, [namespace]) -> EndingType or nil  
```

Searches for the specified ending type and returns it.  
  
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
EndingType.find_all(filter, [property]) -> table  
```

Returns a table of ending types matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`EndingType.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EndingType#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
EndingType.wrap(id) -> EndingType  
```

Returns an EndingType wrapper containing the provided ending type ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The ending type ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
endingType:print() -> nil  
```

Prints the ending type's properties.  

**Parameters**  
None