* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#constants)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#static-methods)  
  * [`AttackFlag.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#new)  
  * [`AttackFlag.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#find)  
  * [`AttackFlag.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#instance-methods)  
  * [`attackFlag:set_func`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#set_func)  

<br><br>

---

## Constants  

The actual values used in-game are $2^n$ (i.e., bitwise).  

```lua
AttackFlag.CD_RESET_ON_KILL            = 0  
AttackFlag.INFLICT_POISON_DOT          = 1  
AttackFlag.CHEF_IGNITE                 = 2  
AttackFlag.STUN_PROC_EF                = 3  
AttackFlag.KNOCKBACK_PROC_EF           = 4  
AttackFlag.SPAWN_LIGHTNING             = 5  
AttackFlag.SNIPER_BONUS_60             = 6  
AttackFlag.SNIPER_BONUS_30             = 7  
AttackFlag.HAND_STEAM_1                = 8  
AttackFlag.HAND_STEAM_5                = 9  
AttackFlag.DRIFTER_SCRAP_BIT1          = 10  
AttackFlag.DRIFTER_SCRAP_BIT2          = 11  
AttackFlag.DRIFTER_EXECUTE             = 12  
AttackFlag.MINER_HEAT                  = 13  
AttackFlag.COMMANDO_WOUND              = 14  
AttackFlag.COMMANDO_WOUND_DAMAGE       = 15  
AttackFlag.GAIN_SKULL_ON_KILL          = 16  
AttackFlag.GAIN_SKULL_BOOSTED          = 17  
AttackFlag.CHEF_FREEZE                 = 18  
AttackFlag.CHEF_BIGFREEZE              = 19  
AttackFlag.CHEF_FOOD                   = 20  
AttackFlag.INFLICT_ARMOR_STRIP         = 21  
AttackFlag.INFLICT_FLAME_DOT           = 22  
AttackFlag.MERC_AFTERIMAGE_NODAMAGE    = 23  
AttackFlag.PILOT_RAID                  = 24  
AttackFlag.PILOT_RAID_BOOSTED          = 25  
AttackFlag.PILOT_MINE                  = 26  
AttackFlag.INFLICT_ARTI_FLAME_DOT      = 27  
AttackFlag.SAWMERANG                   = 28  
AttackFlag.FORCE_PROC                  = 29  
```

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
AttackFlag.new(identifier) -> AttackFlag  
```

Creates a new attack flag with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the attack flag.

<br><br>

<a name="find"></a>
```lua
AttackFlag.find(identifier, [namespace]) -> AttackFlag or nil  
```

Searches for the specified attack flag and returns it.  
If no namespace is provided, searches in your mod's namespace.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier to search for.
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="wrap"></a>
```lua
AttackFlag.wrap(flag) -> AttackFlag  
```

Returns an AttackFlag wrapper containing the provided attack flag.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`flag` | number | The attack flag to wrap.

<br><br>

---

## Instance Methods  

<a name="set_func"></a>
```lua
attackFlag:set_func(func) -> nil  
```

Sets the function that gets called whenever the attack flag is used.  
  
The function is only called for the host.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`func` | function | The function to set. <br>The parameters for it are `hit_info`.