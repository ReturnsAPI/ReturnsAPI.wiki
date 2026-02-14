This class allows for manipulation of GameMaker structs.  
Struct wrappers can be get/set to using dot syntax (e.g., `struct.my_key = 123`).  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct#static-methods)  
  * [`Struct.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct#new)  
  * [`Struct.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct#instance-methods)  
  * [`struct:get_keys`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct#get_keys)  
  * [`struct:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct#print)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value`/`cinstance` | | *Read-only.* The `sol.YYObjectBase*` being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Struct.new([table]) -> Struct  
Struct.new(constructor, [...]) -> Struct  
```

Returns a newly created GameMaker struct.  
Can also create one from a constructor.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[table]` | table | *Optional.* A Lua table to create the struct from.

Parameter | Type | Description
| - | - | -
`constructor` | number | The constructor to use.
`[...]` |  | *Optional.* Arguments to pass to the constructor. <br>Alternatively, a table may be provided.

<br><br>

<a name="wrap"></a>
```lua
Struct.wrap(struct) -> Struct  
```

Returns a Struct wrapper containing the provided struct.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`struct` | `sol.YYObjectBase*` or Struct wrapper | The struct to wrap.

<br><br>

---

## Instance Methods  

<a name="get_keys"></a>
```lua
struct:get_keys() -> table  
```

Returns a table of keys in use by the struct.  

**Parameters**  
None

<br><br>

<a name="print"></a>
```lua
struct:print() -> nil  
```

Prints the struct.  

**Parameters**  
None