* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#enums)  
  * [`__template.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#static-methods)  
  * [`__template.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#find)  
  * [`__template.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#find_all)  
  * [`__template.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#instance-methods)  
  * [`__template:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/__template#print_properties)  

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
`value` | number | *Read-only.* The <class_lower> ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the <class_lower> is in.  
`identifier` | string | The identifier for the <class_lower> within the namespace.  
`` | |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
__template.find(identifier, [namespace]) -> <class_capital> or nil  
```

Searches for the specified <class_lower> and returns it.  
If no namespace is provided, searches in your mod's namespace first, and "ror" second.  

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

Returns a table of <class_lower>s matching the specified filter and property.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`<class_capital>.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/<class_capital>#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
__template.wrap(id) -> <class_capital>  
```

Returns an <class_capital> wrapper containing the provided <class_lower> ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The <class_lower> ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print_properties"></a>
```lua
__template:print_properties() -> nil  
```

Prints the <class_lower>'s properties.  

**Parameters**  
None