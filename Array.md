This class allows for manipulation of GameMaker arrays.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#static-methods)  
  * [`Array.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#new)  
  * [`Array.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#instance-methods)  
  * [`array:get`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#get)  
  * [`array:set`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#set)  
  * [`array:size`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#size)  
  * [`array:resize`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#resize)  
  * [`array:push`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#push)  
  * [`array:pop`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#pop)  
  * [`array:insert`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#insert)  
  * [`array:delete`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#delete)  
  * [`array:delete_value`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#delete_value)  
  * [`array:clear`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#clear)  
  * [`array:contains`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#contains)  
  * [`array:find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#find)  
  * [`array:sort`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#sort)  
  * [`array:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Array#print)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | | *Read-only.* The `sol.RefDynamicArrayOfRValue*` being wrapped  
`RAPI` | string | *Read-only.* The wrapper name.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Array.new([size], [value]) -> Array  
Array.new(table) -> Array  
```

Returns a newly created GameMaker array.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[size]` | number | *Optional.* The size of the array. <br>`0` by default.
`[value]` |  | *Optional.* The value to populate the array with. <br>`0` by default.

Parameter | Type | Description
| - | - | -
`table` | table | A numerically-indexed Lua table to convert into an array.

<br><br>

<a name="wrap"></a>
```lua
Array.wrap(array) -> Array  
```

Returns an Array wrapper containing the provided array.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`array` | `sol.RefDynamicArrayOfRValue*` or Array wrapper | The array to wrap.

<br><br>

---

## Instance Methods  

<a name="get"></a>
```lua
array:get(index, [size]) -> any  
```

Returns the value at the specified index (starting at `0`),  
or `nil` if out-of-bounds.  
You can also use Lua syntax (e.g., `array[4]`), which starts at `1`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`index` | number | The index to get from.
`[size]` | number | *Optional.* The size of the array, if it already known (this skips a `:size()` call).

<br><br>

<a name="set"></a>
```lua
array:set(index, value) -> nil  
```

Sets the value at the specified index, starting at `0`.  
You can also use Lua syntax (e.g., `array[4] = 56`), which starts at `1`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`index` | number | The index to set to.
`value` |  | The value to set.

<br><br>

<a name="size"></a>
```lua
array:size() -> number  
```

Returns the size (length) of the array.  
You can also use Lua syntax (i.e., `#array`).  

**Parameters**  
None

<br><br>

<a name="resize"></a>
```lua
array:resize(size) -> nil  
```

Resizes the array.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`size` | number | The new size.

<br><br>

<a name="push"></a>
```lua
array:push(...) -> nil  
```

Appends values to the end of the array.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` |  | A variable amount of values to push.

<br><br>

<a name="pop"></a>
```lua
array:pop() -> any  
```

Removes and returns the last element of the array.  

**Parameters**  
None

<br><br>

<a name="insert"></a>
```lua
array:insert(index, value) -> nil  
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
array:delete(index, [number]) -> nil  
```

Deletes value(s) from the specified index, starting at `0`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`index` | number | The index to delete at.
`[number]` | number | *Optional.* The number of values to delete. <br>`1` by default.

<br><br>

<a name="delete_value"></a>
```lua
array:delete_value(value) -> nil  
```

Deletes the first occurence of the specified value.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to delete.

<br><br>

<a name="clear"></a>
```lua
array:clear() -> nil  
```

Deletes all elements in the array and resizes it to 0.  

**Parameters**  
None

<br><br>

<a name="contains"></a>
```lua
array:contains(value, [offset], [length]) -> bool  
```

Returns `true` if the array contains the specified value.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to check.
`[offset]` | number | *Optional.* The starting index of a subset to search in (`0`-based). <br>`0` by default.
`[length]` | number | *Optional.* The length of the subset. <br>`array:size()` by default.

<br><br>

<a name="find"></a>
```lua
array:find(value) -> number or nil  
```

Returns the index (starting at `0`) of the first occurence of the specified value, or `nil` if not found.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to search for.

<br><br>

<a name="sort"></a>
```lua
array:sort([descending]) -> nil  
```

Sorts the array in ascending or descending order.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[descending]` | bool | *Optional.* If `true`, will sort in descending order. <br>`false` by default.

<br><br>

<a name="print"></a>
```lua
array:print() -> nil  
```

Prints the array.  

**Parameters**  
None