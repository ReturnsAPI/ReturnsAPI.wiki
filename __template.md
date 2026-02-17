* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#enums)  
  * [`__template.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#static-methods)  
  * [`__template.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#find)  
  * [`__template.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#find_all)  
  * [`__template.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#instance-methods)  
  * [`__template:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#print)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
__template.Property = {
    NAMESPACE     = 0  
    IDENTIFIER    = 1  
  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The CLASS_LOWER ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the CLASS_LOWER is in.  
`identifier` | string | The identifier for the CLASS_LOWER within the namespace.  
`` | |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
__template.find(identifier, [namespace]) -> CLASS_CAPITAL or nil  
```

Searches for the specified CLASS_LOWER and returns it.  
  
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
__template.find_all(filter, [property]) -> table  
```

Returns a table of CLASS_LOWERs matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`CLASS_CAPITAL.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/CLASS_CAPITAL#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
__template.wrap(id) -> CLASS_CAPITAL  
```

Returns an CLASS_CAPITAL wrapper containing the provided CLASS_LOWER ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The CLASS_LOWER ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
__template:print() -> nil  
```

Prints the CLASS_LOWER's properties.  

**Parameters**  
None