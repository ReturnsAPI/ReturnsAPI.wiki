This class provides a way to modify `attack_info` structs on-hit *before* they are applied to the target.  
  
<br><br>

---

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageCalculate#static-methods)  
  * [`DamageCalculate.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageCalculate#add)  
  * [`DamageCalculate.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageCalculate#remove)  
  * [`DamageCalculate.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageCalculate#remove_all)  

* [**`api`**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageCalculate#api)  

<br><br>

---

## Static Methods  

<a name="add"></a>
```lua
DamageCalculate.add(fn) -> number  
DamageCalculate.add(priority, fn) -> number  
```

Registers a function for modifying damage calculation.  
The function runs for both host and client.  
Returns the unique ID of the registered function.  
  
**Priority Convention**  
To allow for a decent amount of space between priorities,  
use the enum values in [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority).  
If you need to be more specific than that, try to keep a distance of at least `100`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`fn` | function | The function to register. <br>The parameter for it is `api`.

Parameter | Type | Description
| - | - | -
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register. <br>The parameter for it is `api`.

<br><br>

<a name="remove"></a>
```lua
DamageCalculate.remove(id) -> function  
```

Removes and returns a registered damage calculation function.  
The ID is the one from [`DamageCalculate.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/DamageCalculate#add).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The unique ID of the registered function to remove.

<br><br>

<a name="remove_all"></a>
```lua
DamageCalculate.remove_all() -> nil  
```

Removes all registered damage calculation functions from your namespace.  
  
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
`hit_info` | Struct | The `hit_info` struct. <br>May not exist. <br>Does not exist for clients.  
`true_hit` | Actor(?) | The actual instance hit. <br>May be different from `hit` (i.e., a worm segment).  
`hit` | Actor | The actor that was hit.  
`damage` | number | The damage of the attack.  
`critical` | bool | `true` if the attack is a critical hit.  
`parent` | Actor | The parent actor of the attack.  
`proc` | bool | `true` if the attack can proc.  
`attack_flags` | number | The [attack flags](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#constants) of the attack.  
`damage_col` | number | The damage color.  
`team` | number | The team the attack belongs to.  
`climb` | number |  
`percent_hp` | number | If non-`0`, the minimum damage of the attack is <br>`percent_hp`% of the actor's current health.  
`xscale` | number |  
`hit_x` | number | The x coordinate the attack hit.  
`hit_y` | number | The y coordinate the attack hit.  
  
<br>  
  
### Methods  
Method | Arguments | Description  
| - | - | -  
`damage_mult( value, update_damage_number )` | `value` (number) <br>* The damage multiplier. <br>* `1` leaves damage unchanged. <br><br>`update_damage_number` (bool) <br>* Whether or not to update the damage number. <br>* `true` by default. | Multiplies damage by `value`. <br>If `update_damage_number` is `false`, the damage number will not be updated; instead, the difference between the new and old damage will be returned, which can be manually drawn.  
`set_critical( bool )` | `bool` (bool) <br>* If `true`, the attack will be a critical hit. <br>* If `false`, the attack will not crit. | Sets the critical hit state of the attack.  