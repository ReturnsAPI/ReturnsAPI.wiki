* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#constants)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#static-methods)  
  * [`AttackFlag.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#new)  
  * [`AttackFlag.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#find)  
  * [`AttackFlag.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#find_all)  
  * [`AttackFlag.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackFlag#wrap)  

<br><br>

---

## Constants  

The actual values used by the game are $2^n$ (i.e., bitwise).  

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

```lua
AttackFlag.CUSTOM_START    = 32  
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the attack flag.  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace the attack flag is in.  
`identifier` | string | *Read-only.* The identifier for the attack flag within the namespace.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
AttackFlag.new(identifier) -> AttackFlag  
```

Allocates a new attack flag value for the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the attack flag.

<br><br>

<a name="find"></a>
```lua
AttackFlag.find(identifier, [namespace]) -> AttackFlag  
```

Searches for the specified attack flag value and returns it.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier to search for.
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="find_all"></a>
```lua
AttackFlag.find_all([namespace]) -> table  
```

Returns a table of all attack flags in the specified namespace.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="wrap"></a>
```lua
AttackFlag.wrap(id) -> AttackFlag  
```

Returns an AttackFlag wrapper containing the provided attack flag ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The attack flag ID to wrap.