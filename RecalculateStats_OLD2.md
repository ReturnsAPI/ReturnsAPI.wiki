**[!]** The functionality of this class is subject to change in the future once a more accurate system is established.  
  
<br><br>

---

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats_OLD2#static-methods)  
  * [`RecalculateStats_OLD2.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats_OLD2#add)  
  * [`RecalculateStats_OLD2.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats_OLD2#remove)  
  * [`RecalculateStats_OLD2.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats_OLD2#remove_all)  

<br><br>

---

## Static Methods  

<a name="add"></a>
```lua
RecalculateStats_OLD2.add(fn) -> number  
RecalculateStats_OLD2.add(priority, fn) -> number  
```

Registers a function for stat recalculation.  
Returns the unique ID of the registered function.  
  
*Technical:* This function will run in `recalculate_stats` post-hook.  
  
**Priority Convention**  
To allow for a decent amount of space between priorities,  
use the enum values in [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority).  
If you need to be more specific than that, try to keep a distance of at least `100`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`fn` | function | The function to register. <br>The parameter for it is `actor`.

Parameter | Type | Description
| - | - | -
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register. <br>The parameter for it is `actor`.

<br><br>

<a name="remove"></a>
```lua
RecalculateStats_OLD2.remove(id) -> function  
```

Removes and returns a registered stat recalculation function.  
The ID is the one from [`RecalculateStats.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats#add).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The unique ID of the registered function to remove.

<br><br>

<a name="remove_all"></a>
```lua
RecalculateStats_OLD2.remove_all() -> nil  
```

Removes all registered stat recalculation functions from your namespace.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None