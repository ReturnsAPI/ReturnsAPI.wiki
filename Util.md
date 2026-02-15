* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#static-methods)  
  * [`Util.get_mod_info`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#get_mod_info)  
  * [`Util.print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#print)  
  * [`Util.type`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#type)  
  * [`Util.tostring`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#tostring)  
  * [`Util.log_hook`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#log_hook)  
  * [`Util.gm_trace`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#gm_trace)  
  * [`Util.bool`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#bool)  
  * [`Util.chance`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#chance)  
  * [`Util.table_print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_print)  
  * [`Util.table_has`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_has)  
  * [`Util.table_find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_find)  
  * [`Util.table_remove_value`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_remove_value)  
  * [`Util.table_get_keys`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_get_keys)  
  * [`Util.table_merge`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_merge)  
  * [`Util.table_append`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_append)  
  * [`Util.table_insert`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_insert)  
  * [`Util.table_shallow_copy`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_shallow_copy)  
  * [`Util.table_to_string`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_to_string)  
  * [`Util.string_to_table`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#string_to_table)  
  * [`Util.setmetatable_gc`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#setmetatable_gc)  
  * [`Util.set`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#set)  
  * [`Util.enum`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#enum)  
  * [`Util.mixed_hyperbolic`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#mixed_hyperbolic)  
  * [`Util.benchmark`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#benchmark)  
  * [`Util.pad_string_left`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#pad_string_left)  
  * [`Util.pad_string_right`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#pad_string_right)  
  * [`Util.pad_string_left_to_width`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#pad_string_left_to_width)  
  * [`Util.pad_string_right_to_width`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#pad_string_right_to_width)  

<br><br>

---

## Static Methods  

<a name="get_mod_info"></a>
```lua
Util.get_mod_info(identifier) -> table or nil  
```

Returns a table containing the following keys:  
- `namespace`  
- `guid`  
- `path`  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The guid or ReturnsAPI namespace of the mod.

<br><br>

<a name="print"></a>
```lua
Util.print(...) -> nil  
```

Prints a variable number of arguments.  
Works just like regular `print`, but prints wrapper types instead of "table".  
  
Automatically replaces `print()` with this on `.auto()` import;  
the original is saved as `lua_print()`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` |  | A variable amount of arguments to print.

<br><br>

<a name="type"></a>
```lua
Util.type(value, [is_RAPI?]) -> string, [bool]  
```

Returns the type of the value as a string.  
Wrappers (which are just tables) will have their type returned instead of "table".  
  
Automatically replaces `type()` with this on `.auto()` import;  
the original is saved as `lua_type()`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to check.
`[is_RAPI?]` | bool | *Optional.* If `true`, will return a bool as a second argument. <br>It will be `true` if the type is a RAPI wrapper, and `false` otherwise.

<br><br>

<a name="tostring"></a>
```lua
Util.tostring(value) -> string  
```

Returns the string representation of the value.  
Works just like regular `tostring`, but "table" substrings  
are replaced with the appropriate wrapper type (if applicable).  
  
Automatically replaces `tostring()` with this on `.auto()` import;  
the original is saved as `lua_tostring()`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to make a string representation of.

<br><br>

<a name="log_hook"></a>
```lua
Util.log_hook(self, other, result, args) -> nil  
```

Prints the values of a script hook to the console.  
  
E.g.,  
```lua  
gm.post_script_hook(gm.constants.damager_calculate_damage, function(self, other, result, args)  
    Util.log_hook(self, other, result, args)  
end)  
  
Hook.add_post(gm.constants.damager_calculate_damage, function(self, other, result, args)  
    Util.log_hook(self, other, result, args)  
end)  
```  

**Parameters**  
Parameter | Type | Description
| - | - | -
`self` |  | The `self` argument of the hook.
`other` |  | The `other` argument of the hook.
`result` |  | The `result` argument of the hook.
`args` |  | The `args` argument of the hook.

<br><br>

<a name="gm_trace"></a>
```lua
Util.gm_trace() -> nil  
```

Prints the results of `GM.debug_get_callstack()`.  
The value at the top was the most recent previous call.  

**Parameters**  
None

<br><br>

<a name="bool"></a>
```lua
Util.bool(value) -> bool  
```

Converts a numerical value into a bool,  
returning `true` if > 0.5, and `false` otherwise.  
  
Other cases:  
Non-numerical, non-bool values will return `true`.  
`nil` will return `false`.  
  
Works just like [`GM.bool`](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Variable_Functions/bool.htm).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to convert.

<br><br>

<a name="chance"></a>
```lua
Util.chance(n) -> bool  
```

Rolls for a binary outcome.  
Returns `true` on success, and `false` otherwise.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`n` | number | The chance to succeed, between `0` and `1`.

<br><br>

<a name="table_print"></a>
```lua
Util.table_print(t) -> nil  
```

Prints a table recursively.  
  
E.g.,  
```lua  
Util.table_print{  
    [1] = "abc",  
    [2] = 123,  
    [3] = {  
        [1] = "def",  
        [2] = "what",  
        bruh = {  
            baz = "qux"  
        }  
    },  
    foo = "bar",  
    vec = Vector.ZERO,  
    quux = {  
        okay = Instance.wrap(-4)  
    }  
}  
```  
```  
From '...<file.lua>' (line <line>)  
1 = "abc"  
2 = 123  
3:  
    1 = "def"  
    2 = "what"  
    bruh:  
        baz = "qux"  
vec = <0, 0>  
quux:  
    okay = Instance: 00000242806A2388  
foo = "bar"  
```  

**Parameters**  
Parameter | Type | Description
| - | - | -
`t` | table | The table to print.

<br><br>

<a name="table_has"></a>
```lua
Util.table_has(table, value) -> bool  
```

Returns `true` if the table contains the value, and `false` otherwise.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | The table to search through.
`value` |  | The value to search for.

<br><br>

<a name="table_find"></a>
```lua
Util.table_find(table, value) -> string or nil  
```

Returns the key of the value to search for,  
or `nil` if it does not exist.  
  
If multiple of the specified value exists,  
the first key found will be returned.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | The table to search through.
`value` |  | The value to search for.

<br><br>

<a name="table_remove_value"></a>
```lua
Util.table_remove_value(table, value) -> nil  
```

Removes the first occurence of the specified  
value from a numerically-indexed table.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | The table to search through.
`value` |  | The value to remove.

<br><br>

<a name="table_get_keys"></a>
```lua
Util.table_get_keys(table) -> table  
```

Returns a table of keys of the specified table.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | The table to get the keys of.

<br><br>

<a name="table_merge"></a>
```lua
Util.table_merge(...) -> table  
```

Returns a new table containing the values from input tables.  
The tables are merged in order.  
  
Combining two number indexed tables will order them in the order that they were inputted.  
When mixing number indexed and string keys, the indexed values will come first in order, while string keys will come after unordered.  
Multiple tables with the same string key will take the value of the last table in argument order.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` |  | A variable amount of tables to combine.

<br><br>

<a name="table_append"></a>
```lua
Util.table_append(dest, src) -> nil  
```

Appends keys from `src` to `dest`.  
Existing keys will be overwritten.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`dest` | table | The original table to append to.
`src` | table | The table to append.

<br><br>

<a name="table_insert"></a>
```lua
Util.table_insert(dest, src) -> nil  
```

Inserts a table of values (`src`) to `dest`.  
Both should be *numerically-indexed* tables.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`dest` | table | The original table to insert to.
`src` | table | The table to insert.

<br><br>

<a name="table_shallow_copy"></a>
```lua
Util.table_shallow_copy(src) -> nil  
```

Returns a shallow copy of the table.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`src` | table | The table to copy.

<br><br>

<a name="table_to_string"></a>
```lua
Util.table_to_string(table) -> string  
```

Returns a string encoding of a *numerically-indexed* table.  
The table should contain only basic Lua types (`bool`, `number`, `string`, `table`, `nil`).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | The table to encode.

<br><br>

<a name="string_to_table"></a>
```lua
Util.string_to_table(string) -> table  
```

Returns the table from a [string encoding](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Util#table_to_string).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`string` | string | The string to decode.

<br><br>

<a name="setmetatable_gc"></a>
```lua
Util.setmetatable_gc(table, metatable) -> table  
```

A version of `setmetatable()` that allows for Lua 5.2's `__gc` metamethod.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | 
`metatable` | table | The metatable to assign to the table.

<br><br>

<a name="set"></a>
```lua
Util.set(list) -> table  
```

Returns a set from a list of keys (i.e., table where `k = true` for all `k` in the list)  

**Parameters**  
Parameter | Type | Description
| - | - | -
`list` | table | The list of keys.

<br><br>

<a name="enum"></a>
```lua
Util.enum(list, [start], [add], [mult]) -> table  
```

Returns an enum from a list of keys (i.e., table where `k = <number>` for all `k` in the list)  

**Parameters**  
Parameter | Type | Description
| - | - | -
`list` | table | The list of keys.
`[start]` | number | *Optional.* The starting value for the first element. <br>`1` by default.
`[add]` | number | *Optional.* Increment for each key. <br>`1` by default.
`[mult]` | number | *Optional.* Multiplier for each key (applied *after* `add`). <br>`1` by default.

<br><br>

<a name="mixed_hyperbolic"></a>
```lua
Util.mixed_hyperbolic(stack_count, chance, [base_chance]) -> number  
```

Returns the % chance (between `0` and `1`) of the stack count using a variant of hyperbolic scaling.  
The first stack will always equal the stack %, and not slightly under (which happens with the normal hyperbolic formula used).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`stack_count` | number | The stack count.
`chance` | number | The proc chance/scaling/etc. *per stack*, between `0` and `1`.
`[base_chance]` | number | *Optional.* A base value (between `0` and `1`), should the additional <br>stack value be different from the first stack.

<br><br>

<a name="benchmark"></a>
```lua
Util.benchmark(n, fn, [...]) -> nil  
```

Benchmarks a function and prints the results (in milliseconds, up to 7 decimal places).  
The amount of milliseconds per frame is 16.66~ ms.  
  
"Leeway" here is a measure of how many times the function can be called  
per frame *in a vacuum* before stuttering starts to occur.  
(The actual value in practice will be much lower when accounting for the rest of the game.)  

**Parameters**  
Parameter | Type | Description
| - | - | -
`n` | number | The number of calls to make.
`fn` | function | The function to call.
`[...]` |  | *Optional.* A variable number of arguments to pass.

<br><br>

<a name="pad_string_left"></a>
```lua
Util.pad_string_left(str, length, [char]) -> string  
```

Returns a string with character padding on the  
left side to match the desired string length.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`str` | string | The string to pad.
`length` | number | The desired string length.
`[char]` | string | *Optional.* The character to use. <br>`" "` (space) by default.

<br><br>

<a name="pad_string_right"></a>
```lua
Util.pad_string_right(str, length, [char]) -> string  
```

Returns a string with character padding on the  
right side to match the desired string length.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`str` | string | The string to pad.
`length` | number | The desired string length.
`[char]` | string | *Optional.* The character to use. <br>`" "` (space) by default.

<br><br>

<a name="pad_string_left_to_width"></a>
```lua
Util.pad_string_left_to_width(str, width, [char]) -> string  
```

Returns a string with character padding on the  
left side to match the desired pixel width.  
Width information is based on the current font.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`str` | string | The string to pad.
`width` | number | The desired pixel width.
`[char]` | string | *Optional.* The character to use. <br>`" "` (space) by default.

<br><br>

<a name="pad_string_right_to_width"></a>
```lua
Util.pad_string_right_to_width(str, width, [char]) -> string  
```

Returns a string with character padding on the  
right side to match the desired pixel width.  
Width information is based on the current font.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`str` | string | The string to pad.
`width` | number | The desired pixel width.
`[char]` | string | *Optional.* The character to use. <br>`" "` (space) by default.