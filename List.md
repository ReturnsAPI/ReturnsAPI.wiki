This class allows for easier manipulation of GameMaker DS Lists.  
  
DS resources should always be destroyed once  
they are no longer in use to free up memory.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#static-methods)  
  * [`List.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#new)  
  * [`List.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#instance-methods)  
  * [`list:exists`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#exists)  
  * [`list:destroy`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#destroy)  
  * [`list:get`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#get)  
  * [`list:set`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#set)  
  * [`list:size`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#size)  
  * [`list:add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#add)  
  * [`list:insert`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#insert)  
  * [`list:delete`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#delete)  
  * [`list:delete_value`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#delete_value)  
  * [`list:clear`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#clear)  
  * [`list:contains`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#contains)  
  * [`list:find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#find)  
  * [`list:sort`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#sort)  
  * [`list:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/List#print)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the List.  
`RAPI` | string | *Read-only.* The wrapper name.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
List.new([table]) -> List  
```

Returns a newly created GameMaker list.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[table]` | table | *Optional.* A numerically-indexed Lua table to convert into a list.

<br><br>

<a name="wrap"></a>
```lua
List.wrap(list) -> List  
```

Returns a List wrapper containing the provided list ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`list` | number | The ID of the list.

<br><br>

---

## Instance Methods  

<a name="exists"></a>
```lua
list:exists() -> bool  
```

Returns `true` if the DS List exists.  

**Parameters**  
None

<br><br>

<a name="destroy"></a>
```lua
list:destroy() -> nil  
```

Destroys the DS List.  

**Parameters**  
None

<br><br>

<a name="get"></a>
```lua
list:get(index) -> any  
```

Returns the value at the specified index (starting at `0`),  
or `nil` if out-of-bounds.  
You can also use Lua syntax (e.g., `list[4]`), which starts at `1`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`index` | number | The index to get from.

<br><br>

<a name="set"></a>
```lua
list:set(index, value) -> nil  
```

Sets the value at the specified index, starting at `0`.  
You can also use Lua syntax (e.g., `list[4] = 56`), which starts at `1`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`index` | number | The index to set to.
`value` |  | The value to set.

<br><br>

<a name="size"></a>
```lua
list:size() -> number  
```

Returns the size (length) of the list.  
You can also use Lua syntax (i.e., `#list`).  

**Parameters**  
None

<br><br>

<a name="add"></a>
```lua
list:add(...) -> nil  
```

Appends values to the end of the array.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` |  | A variable amount of values to add.

<br><br>

<a name="insert"></a>
```lua
list:insert(index, value) -> nil  
```

Inserts a value at the specified index, starting at `0`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`index` | number | The index to insert at.
`value` |  | The value to insert.

<br><br>

<a name="delete"></a>
```lua
list:delete(index) -> nil  
```

Deletes the value from the specified index, starting at `0`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`index` | number | The index to delete at.

<br><br>

<a name="delete_value"></a>
```lua
list:delete_value(value) -> nil  
```

Deletes the first occurence of the specified value.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to delete.

<br><br>

<a name="clear"></a>
```lua
list:clear() -> nil  
```

Deletes all elements in the list.  

**Parameters**  
None

<br><br>

<a name="contains"></a>
```lua
list:contains(value) -> bool  
```

Returns `true` if the list contains the specified value.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to check.

<br><br>

<a name="find"></a>
```lua
list:find(value) -> number or nil  
```

Returns the index (starting at `0`) of the first occurence of the specified value, or `nil` if not found.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to search for.

<br><br>

<a name="sort"></a>
```lua
list:sort([descending]) -> nil  
```

Sorts the list in ascending or descending order.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[descending]` | bool | *Optional.* If `true`, will sort in descending order. <br>`false` by default.

<br><br>

<a name="print"></a>
```lua
list:print() -> nil  
```

Prints the list.  

**Parameters**  
None