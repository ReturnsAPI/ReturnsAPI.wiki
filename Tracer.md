* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#constants)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#instance-methods)  
  * [`tracer:set_func`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#set_func)  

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

## Instance Methods  

<a name="set_func"></a>
```lua
tracer:set_func(func) -> nil  
```

Sets the function that gets called whenever the tracer spawns.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`func` | function | The function to set. <br>The parameters for it are `x1, y1, x2, y2, tracer_col`.