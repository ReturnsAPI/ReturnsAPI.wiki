* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Initialize#static-methods)  
  * [`Initialize.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Initialize#add)  
  * [`Initialize.add_hotloadable`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Initialize#add_hotloadable)  
  * [`Initialize.has_started`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Initialize#has_started)  
  * [`Initialize.is_done`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Initialize#is_done)  

<br><br>

---

## Static Methods  

<a name="add"></a>
```lua
Initialize.add(fn) -> nil  
Initialize.add(priority, fn) -> nil  
```

Adds a new function to run exactly once during ReturnsAPI's initialization loop.  
This happens after all vanilla content has loaded.  
  
**Priority Convention**  
To allow for a decent amount of space between priorities,  
use the enum values in [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority).  
If you need to be more specific than that, try to keep a distance of at least `100`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`fn` | function | The function to register.

Parameter | Type | Description
| - | - | -
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register.

<br><br>

<a name="add_hotloadable"></a>
```lua
Initialize.add_hotloadable(fn) -> nil  
Initialize.add_hotloadable(priority, fn) -> nil  
```

Variant of [`Initialize.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Initialize#add) that automatically calls the function  
again when your mod is hotloaded after ReturnsAPI's initialization loop.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`fn` | function | The function to register.

Parameter | Type | Description
| - | - | -
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register.

<br><br>

<a name="has_started"></a>
```lua
Initialize.has_started() -> bool  
```

Returns `true` if ReturnsAPI's initialization loop has started.  
This happens after all vanilla content has loaded.  

**Parameters**  
None

<br><br>

<a name="is_done"></a>
```lua
Initialize.is_done() -> bool  
```

Returns `true` if ReturnsAPI's initialization loop has finished.  

**Parameters**  
None