This class provides functionality for calling GameMaker script functions.  
  
Calling one directly will use the `self` and `other` binded to the wrapper.  
If you need to directly pass a struct/instance into `self`/`other`, use `script.SO`.  
  
E.g.,  
```lua  
-- `script` is some Script wrapper  
-- The first two arguments are `self, other`  
script.SO(instance, instance, arg1, arg2)  
```  
  
Getting a script function from a Struct or  
Instance will automatically bind it as `self`/`other`.  
  
E.g.,  
```lua  
-- Automatically binds `self_struct` as self/other when calling  
-- `skill_start_cooldown` since it was gotten from `self_struct`  
self_struct.skill_start_cooldown()  
```  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Script#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Script#static-methods)  
  * [`Script.bind`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Script#bind)  
  * [`Script.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Script#wrap)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value`/`cscriptref`| CScriptRef | *Read-only.* The `sol.CScriptRef*` being wrapped  
`RAPI` | string | *Read-only.* The wrapper name.  
`name`/`script_name`| string | *Read-only.* The script name.  
`self` | Struct or Instance | The struct/instance binded as `self`; used when calling.  
`other` | Struct or Instance | The struct/instance binded as `other`; used when calling.  

<br><br>

---

## Static Methods  

<a name="bind"></a>
```lua
Script.bind(func) -> Script  
```

Binds a Lua function to a GML script function and returns it.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`func` | function | The function to bind.

<br><br>

<a name="wrap"></a>
```lua
Script.wrap(script) -> Script  
```

Returns a Script wrapper containing the provided script.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`script` | `sol.CScriptRef*` or Script wrapper | The script to wrap.