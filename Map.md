This class allows for easier manipulation of GameMaker DS Maps.  
  
DS resources should always be destroyed once  
they are no longer in use to free up memory.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#static-methods)  
  * [`Map.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#new)  
  * [`Map.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#instance-methods)  
  * [`map:exists`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#exists)  
  * [`map:destroy`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#destroy)  
  * [`map:get`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#get)  
  * [`map:set`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#set)  
  * [`map:set_rvalue`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#set_rvalue)  
  * [`map:size`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#size)  
  * [`map:delete`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#delete)  
  * [`map:delete_rvalue`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#delete_rvalue)  
  * [`map:clear`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#clear)  
  * [`map:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Map#print)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the Map.  
`RAPI` | string | *Read-only.* The wrapper name.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Map.new([table]) -> Map  
```

Returns a newly created GameMaker map.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[table]` | table | *Optional.* A key-value pair table to convert into a map.

<br><br>

<a name="wrap"></a>
```lua
Map.wrap(map) -> Map  
```

Returns a Map wrapper containing the provided map ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`map` | number | The ID of the map.

<br><br>

---

## Instance Methods  

<a name="exists"></a>
```lua
map:exists() -> bool  
```

Returns `true` if the DS Map exists.  

**Parameters**  
None

<br><br>

<a name="destroy"></a>
```lua
map:destroy() -> nil  
```

Destroys the DS Map.  

**Parameters**  
None

<br><br>

<a name="get"></a>
```lua
map:get(key) -> any  
```

Returns the value of the specified key.  
You can also use Lua syntax (e.g., `map.my_key`).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`key` |  | The key to get from.

<br><br>

<a name="set"></a>
```lua
map:set(key, value) -> nil  
```

Sets the value of the specified key.  
You can also use Lua syntax (e.g., `map.my_key = 123`).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`key` |  | The key to set to.
`value` |  | The value to set.

<br><br>

<a name="set_rvalue"></a>
```lua
map:set_rvalue(key, value) -> nil  
```

Variant of `set` that accepts RValues.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`key` | RValue | The key to set to.
`value` | RValue | The value to set.

<br><br>

<a name="size"></a>
```lua
map:size() -> number  
```

Returns the size (length) of the map.  
You can also use Lua syntax (i.e., `#map`).  

**Parameters**  
None

<br><br>

<a name="delete"></a>
```lua
map:delete(key) -> nil  
```

Deletes the key-value pair of the specified key.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`key` |  | The key to delete.

<br><br>

<a name="delete_rvalue"></a>
```lua
map:delete_rvalue(key) -> nil  
```

Variant of `delete` that accepts an RValue.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`key` | RValue | The key to delete.

<br><br>

<a name="clear"></a>
```lua
map:clear() -> nil  
```

Deletes all key-value pairs in the map.  

**Parameters**  
None

<br><br>

<a name="print"></a>
```lua
map:print() -> nil  
```

Prints the map.  

**Parameters**  
None