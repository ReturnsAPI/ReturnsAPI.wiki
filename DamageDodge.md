* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageDodge#constants)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageDodge#static-methods)  
  * [`DamageDodge.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageDodge#add)  
  * [`DamageDodge.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageDodge#remove)  
  * [`DamageDodge.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageDodge#remove_all)  

* [**`api`**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageDodge#api)  

<br><br>

---

## Constants  

`IMMUNE` will read as "INVINCIBLE" if an actor's immunity frames are over 1000.  

```lua
DamageDodge.NONE         = 0  
DamageDodge.IMMUNE       = 1  
DamageDodge.EVADED       = 2  
DamageDodge.BLOCKED      = 3  
DamageDodge.DEFLECTED    = 4  
```

<br><br>

---

## Static Methods  

<a name="add"></a>
```lua
DamageDodge.add(fn) -> number  
DamageDodge.add(priority, fn) -> number  
```

Registers a function that runs whenever actor attack evasion/blocking is checked.  
The function runs for both host and client.  
Returns the unique ID of the registered function.  
  
**Priority Convention**  
To allow for a decent amount of space between priorities,  
use the enum values in [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority).  
If you need to be more specific than that, try to keep a distance of at least `100`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`fn` | function | The function to register. <br>The parameter for it is `api, current_dodge`.

Parameter | Type | Description
| - | - | -
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register. <br>The parameter for it is `api, current_dodge`.

<br><br>

<a name="remove"></a>
```lua
DamageDodge.remove(id) -> function  
```

Removes and returns a registered DamageDodge function.  
The ID is the one from [`DamageDodge.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageDodge#add).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The unique ID of the registered function to remove.

<br><br>

<a name="remove_all"></a>
```lua
DamageDodge.remove_all() -> nil  
```

Removes all registered DamageDodge functions from your namespace.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None

<br><br>

---

## `api`  

### Properties  
These can all be get/set to.  
Property | Type | Description  
| - | - | -  
`hit` | Actor | The actor being hit.  
`attacker_x` | number | The x position of the attacker.  
`damage` | number | The damage of the attack.  
`ignore_immune` | bool | If `true`, ignore immunity (i.e., if `DamageDodge.IMMUNE` is used).  
  
<br>  
  
### Forcing a dodge  
Return a [DamageDodge constant](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageDodge#Constants).  
If `DamageDodge.NONE` is returned, existing evasion will be removed.  