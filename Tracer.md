* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#constants)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#static-methods)  
  * [`Tracer.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#new)  
  * [`Tracer.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#find)  
  * [`Tracer.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#find_all)  
  * [`Tracer.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#instance-methods)  
  * [`tracer:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#print)  
  * [`tracer:set_callback`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#set_callback)  

<br><br>

---

## Constants  

```lua
Tracer.NONE                    = 0  
Tracer.WISPG                   = 1  
Tracer.WISPG2                  = 2  
Tracer.PILOT_RAID              = 3  
Tracer.PILOT_RAID_BOOSTED      = 4  
Tracer.PILOT_PRIMARY           = 5  
Tracer.PILOT_PRIMARY_STRONG    = 6  
Tracer.PILOT_PRIMARY_ALT       = 7  
Tracer.COMMANDO1               = 8  
Tracer.COMMANDO2               = 9  
Tracer.COMMANDO3               = 10  
Tracer.COMMANDO3_R             = 11  
Tracer.SNIPER1                 = 12  
Tracer.SNIPER2                 = 13  
Tracer.ENGI_TURRET             = 14  
Tracer.ENFORCER1               = 15  
Tracer.ROBOMANDO1              = 16  
Tracer.ROBOMANDO2              = 17  
Tracer.BANDIT1                 = 18  
Tracer.BANDIT2                 = 19  
Tracer.BANDIT2_R               = 20  
Tracer.BANDIT3                 = 21  
Tracer.BANDIT3_R               = 22  
Tracer.ACRID                   = 23  
Tracer.NO_SPARKS_ON_MISS       = 24  
Tracer.END_SPARKS_ON_PIERCE    = 25  
Tracer.DRILL                   = 26  
Tracer.PLAYER_DRONE            = 27  
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the tracer.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the tracer is in.  
`identifier` | string | The identifier for the tracer within the namespace.  
`consistent_sparks_flip` | bool |  
`show_sparks_if_miss` | bool |  
`sparks_offset_y` | number |  
`show_end_sparks_on_piercing_hit` | bool |  
`override_sparks_miss` | number |  
`override_sparks_solid` | number |  
`draw_tracer` | bool |  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Tracer.new(identifier) -> Tracer  
```

Creates a new tracer with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the tracer.

<br><br>

<a name="find"></a>
```lua
Tracer.find(identifier, [namespace]) -> Tracer or nil  
```

Searches for the specified tracer and returns it.  
  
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
Tracer.find_all([namespace]) -> table  
```

Returns a table of all tracers in the specified namespace.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[namespace]` | string | *Optional.* The namespace to check.

<br><br>

<a name="wrap"></a>
```lua
Tracer.wrap(tracer) -> Tracer  
```

Returns a Tracer wrapper containing the provided tracer.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`tracer` | number | The tracer to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
tracer:print() -> nil  
```

Prints the tracer's properties.  

**Parameters**  
None

<br><br>

<a name="set_callback"></a>
```lua
tracer:set_callback(func) -> nil  
```

Sets the function that gets called while the tracer is drawn.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`func` | function | The function to set. <br>The parameters for it are `x1, y1, x2, y2, color`.