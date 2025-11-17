* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats#static-methods)  
  * [`RecalculateStats.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats#add)  
  * [`RecalculateStats.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats#remove)  
  * [`RecalculateStats.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats#remove_all)  

* [**`api`**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/RecalculateStats#api)  

<br><br>

---

## Static Methods  

<a name="add"></a>
```lua
RecalculateStats.add(fn) -> number  
RecalculateStats.add(priority, fn) -> number  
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
`fn` | function | The function to register. <br>The parameters for it are `actor, api`.

Parameter | Type | Description
| - | - | -
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register. <br>The parameters for it are `actor, api`.

<br><br>

<a name="remove"></a>
```lua
RecalculateStats.remove(id) -> function  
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
RecalculateStats.remove_all() -> nil  
```

Removes all registered stat recalculation functions from your namespace.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None

<br><br>

---

## `api`  

### Methods  
Method | Arguments | Notes  
| - | - | -  
`maxhp_add( value )` | `value` (number) <br>* The value to add. |  
`maxhp_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`hp_regen_add( value )` | `value` (number) <br>* The value to add. |  
`hp_regen_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`damage_add( value )` | `value` (number) <br>* The value to add. |  
`damage_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`attack_speed_add( value )` | `value` (number) <br>* The value to add. |  
`attack_speed_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`critical_chance_add( value )` | `value` (number) <br>* The value to add. |  
`critical_chance_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`maxshield_add( value )` | `value` (number) <br>* The value to add. |  
`maxshield_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`maxshield_add_from_maxhp( value )` | `value` (number) <br>* The value to add. | Adds `maxshield` based on % of `maxhp` (without modifying `maxhp`).  
`maxhp_convert_to_maxshield( value )` | `value` (number) <br>* The value to convert. | *Converts* % of `maxhp` to `maxshield`. <br>This value *can* be greater than `1.0`.  
`maxbarrier_add( value )` | `value` (number) <br>* The value to add. |  
`maxbarrier_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`armor_add( value )` | `value` (number) <br>* The value to add. |  
`armor_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`cooldown_mult( value )` | `value` (number) <br>* The value to multiply by. | E.g., To reduce cooldowns by 70%, multiply by `0.3`.  
`equipment_cooldown_mult( value )` | `value` (number) <br>* The value to multiply by. | E.g., To reduce cooldown by 70%, multiply by `0.3`.  
`knockback_cap_add( value )` | `value` (number) <br>* The value to add. | Damage threshold to get staggered by an attack. <br> Base value is `1e+25` for players (i.e., can only <br>get stunned from attacks marked as such).  
`knockback_cap_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`pHmax_add( value )` | `value` (number) <br>* The value to add. |  
`pHmax_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`pVmax_add( value )` | `value` (number) <br>* The value to add. |  
`pVmax_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`pGravity1_add( value )` | `value` (number) <br>* The value to add. |  
`pGravity1_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`pGravity2_add( value )` | `value` (number) <br>* The value to add. |  
`pGravity2_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`skill_secondary.max_stock_add( value )` | `value` (number) <br>* The value to add. |  
`skill_secondary.cooldown_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`skill_utility.max_stock_add( value )` | `value` (number) <br>* The value to add. |  
`skill_utility.cooldown_mult( value )` | `value` (number) <br>* The value to multiply by. |  
`skill_special.max_stock_add( value )` | `value` (number) <br>* The value to add. |  
`skill_special.cooldown_mult( value )` | `value` (number) <br>* The value to multiply by. |  