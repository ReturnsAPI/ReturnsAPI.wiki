AttackInfo wrappers are "children" of [`Struct`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct) , and can use its properties and instance methods.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#static-methods)  
  * [`AttackInfo.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#instance-methods)  
  * [`attackInfo:use_raw_damage`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#use_raw_damage)  
  * [`attackInfo:get_damage_nocrit`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#get_damage_nocrit)  
  * [`attackInfo:set_damage`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#set_damage)  
  * [`attackInfo:set_critical`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#set_critical)  
  * [`attackInfo:set_knockback`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#set_knockback)  
  * [`attackInfo:get_flag`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#get_flag)  
  * [`attackInfo:set_flag`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#set_flag)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | | The `sol.YYObjectBase*` being wrapped.  
`RAPI` | string | The wrapper name.  

<br><br>

---

## Static Methods  

<a name="wrap"></a>
```lua
AttackInfo.wrap(attack_info) -> AttackInfo  
```

Returns an AttackInfo wrapper containing the provided `attack_info` struct.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`attack_info` | Struct | The `attack_info` struct to wrap.

<br><br>

---

## Instance Methods  

<a name="use_raw_damage"></a>
```lua
attackInfo:use_raw_damage() -> nil  
```

If called, treats the attack's damage as a raw value,  
instead of having been multiplied as a damage coefficient.  
*Technical:* Divides `damage` by `parent.damage`.  

**Parameters**  
None

<br><br>

<a name="get_damage_nocrit"></a>
```lua
attackInfo:get_damage_nocrit() -> number  
```

Returns the attack's damage *before* critical calculation.  

**Parameters**  
None

<br><br>

<a name="set_damage"></a>
```lua
attackInfo:set_damage(damage) -> nil  
```

Sets the damage of the attack *before* critical calculation.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`damage` | number | The damage to set.

<br><br>

<a name="set_critical"></a>
```lua
attackInfo:set_critical(bool, [ignore_spotter]) -> nil  
```

Sets whether or not this attack is a critical hit.  
*Technical:* Multiplies/divides `damage` by 2 alongside setting `critical`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`bool` | bool | `true` - Crit <br>`false` - Non-crit
`[ignore_spotter]` | bool | *Optional.* If `true`, the attack will *not* crit on a SCANned target (Sniper). <br>`false` by default.

<br><br>

<a name="set_knockback"></a>
```lua
attackInfo:set_knockback(direction, [duration], [force], [kind]) -> nil  
```

Sets the knockback (stun) that is applied to hit actors.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`direction` | number | The direction of knockback. <br>`-1` is left, and `1` is right. <br>Other values will stretch/compress the sprite horizontally.
`[duration]` | number | *Optional.* The duration of knockback (in frames). <br>`20` by default.
`[force]` | number | *Optional.* The force of knockback (in some unknown metric). <br>`3` by default.
`[kind]` | number | *Optional.* The [kind](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#KnockbackKind) of knockback. <br>`Actor.KnockbackKind.STANDARD` (`1`) by default.

<br><br>

<a name="get_flag"></a>
```lua
attackInfo:get_flag(flag) -> bool  
```

Returns `true` if the attack flag is active, and `false` otherwise.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`flag` | number | The [flag](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#Constants) to check.

<br><br>

<a name="set_flag"></a>
```lua
attackInfo:set_flag(flag, state) -> nil  
```

Sets the state of the specified attack flag(s).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`flag` | number or table | A [flag](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#Constants) or table of flags to modify.
`state` | bool | `true` - Enable flag(s) <br>`false` - Disable flag(s)