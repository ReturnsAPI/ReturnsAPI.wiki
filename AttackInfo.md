* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#enums)  
  * [`AttackInfo.Flag`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#Flag)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#static-methods)  
  * [`AttackInfo.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#instance-methods)  
  * [`attackInfo:use_raw_damage`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#use_raw_damage)  
  * [`attackInfo:get_damage_nocrit`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#get_damage_nocrit)  
  * [`attackInfo:set_damage`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#set_damage)  
  * [`attackInfo:set_critical`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#set_critical)  
  * [`attackInfo:get_flag`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#get_flag)  
  * [`attackInfo:set_flag`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#set_flag)  

<br><br>

---

## Enums  

<a name="Flag"></a>
```lua
AttackInfo.Flag = {
    CD_RESET_ON_KILL            = bit.lshift(1, 0)  
    INFLICT_POISON_DOT          = bit.lshift(1, 1)  
    CHEF_IGNITE                 = bit.lshift(1, 2)  
    STUN_PROC_EF                = bit.lshift(1, 3)  
    KNOCKBACK_PROC_EF           = bit.lshift(1, 4)  
    SPAWN_LIGHTNING             = bit.lshift(1, 5)  
    SNIPER_BONUS_60             = bit.lshift(1, 6)  
    SNIPER_BONUS_30             = bit.lshift(1, 7)  
    HAND_STEAM_1                = bit.lshift(1, 8)  
    HAND_STEAM_5                = bit.lshift(1, 9)  
    DRIFTER_SCRAP_BIT1          = bit.lshift(1, 10)  
    DRIFTER_SCRAP_BIT2          = bit.lshift(1, 11)  
    DRIFTER_EXECUTE             = bit.lshift(1, 12)  
    MINER_HEAT                  = bit.lshift(1, 13)  
    COMMANDO_WOUND              = bit.lshift(1, 14)  
    COMMANDO_WOUND_DAMAGE       = bit.lshift(1, 15)  
    GAIN_SKULL_ON_KILL          = bit.lshift(1, 16)  
    GAIN_SKULL_BOOSTED          = bit.lshift(1, 17)  
    CHEF_FREEZE                 = bit.lshift(1, 18)  
    CHEF_BIGFREEZE              = bit.lshift(1, 19)  
    CHEF_FOOD                   = bit.lshift(1, 20)  
    INFLICT_ARMOR_STRIP         = bit.lshift(1, 21)  
    INFLICT_FLAME_DOT           = bit.lshift(1, 22)  
    MERC_AFTERIMAGE_NODAMAGE    = bit.lshift(1, 23)  
    PILOT_RAID                  = bit.lshift(1, 24)  
    PILOT_RAID_BOOSTED          = bit.lshift(1, 25)  
    PILOT_MINE                  = bit.lshift(1, 26)  
    INFLICT_ARTI_FLAME_DOT      = bit.lshift(1, 27)  
    SAWMERANG                   = bit.lshift(1, 28)  
    FORCE_PROC                  = bit.lshift(1, 29)  
}
```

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
attackInfo:set_critical(bool) -> nil  
```

Sets whether or not this attack is a critical hit.  
*Technical:* Multiplies/divides `damage` by 2 alongside setting `critical`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`bool` | bool | `true` - Crit <br>`false` - Non-crit

<br><br>

<a name="get_flag"></a>
```lua
attackInfo:get_flag(flag) -> bool  
```

Returns `true` if the attack flag is active, and `false` otherwise.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`flag` | number | The [flag](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#Flag) to check.

<br><br>

<a name="set_flag"></a>
```lua
attackInfo:set_flag(flag, state) -> nil  
```

Returns `true` if the attack flag is active, and `false` otherwise.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`flag` | number or table | A [flag](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo#Flag) or table of flags to modify.
`state` | bool | `true` - Enable flag(s) <br>`false` - Disable flag(s)