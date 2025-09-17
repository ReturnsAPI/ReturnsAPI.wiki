* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback_OLD#constants)  

* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback_OLD#enums)  
  * [`Callback_OLD.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback_OLD#Priority)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback_OLD#static-methods)  
  * [`Callback_OLD.get_type_name`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback_OLD#get_type_name)  
  * [`Callback_OLD.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback_OLD#add)  
  * [`Callback_OLD.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback_OLD#remove)  
  * [`Callback_OLD.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback_OLD#remove_all)  

<br><br>

---

## Constants  

```lua
Callback_OLD.ON_LOAD                              = 0  
Callback_OLD.POST_LOAD                            = 1  
Callback_OLD.ON_STEP                              = 2  
Callback_OLD.PRE_STEP                             = 3  
Callback_OLD.POST_STEP                            = 4  
Callback_OLD.ON_DRAW                              = 5  
Callback_OLD.PRE_HUD_DRAW                         = 6  
Callback_OLD.ON_HUD_DRAW                          = 7  
Callback_OLD.POST_HUD_DRAW                        = 8  
Callback_OLD.CAMERA_ON_VIEW_CAMERA_UPDATE         = 9  
Callback_OLD.ON_SCREEN_REFRESH                    = 10  
Callback_OLD.ON_GAME_START                        = 11  
Callback_OLD.ON_GAME_END                          = 12  
Callback_OLD.ON_DIRECTOR_POPULATE_SPAWN_ARRAYS    = 13  
Callback_OLD.ON_STAGE_START                       = 14  
Callback_OLD.ON_SECOND                            = 15  
Callback_OLD.ON_MINUTE                            = 16  
Callback_OLD.ON_ATTACK_CREATE                     = 17  
Callback_OLD.ON_ATTACK_HIT                        = 18  
Callback_OLD.ON_ATTACK_HANDLE_START               = 19  
Callback_OLD.ON_ATTACK_HANDLE_END                 = 20  
Callback_OLD.ON_DAMAGE_BLOCKED                    = 21  
Callback_OLD.ON_ENEMY_INIT                        = 22  
Callback_OLD.ON_ELITE_INIT                        = 23  
Callback_OLD.ON_DEATH                             = 24  
Callback_OLD.ON_PLAYER_INIT                       = 25  
Callback_OLD.ON_PLAYER_STEP                       = 26  
Callback_OLD.PRE_PLAYER_HUD_DRAW                  = 27  
Callback_OLD.ON_PLAYER_HUD_DRAW                   = 28  
Callback_OLD.ON_PLAYER_INVENTORY_UPDATE           = 29  
Callback_OLD.ON_PLAYER_DEATH                      = 30  
Callback_OLD.ON_CHECKPOINT_RESPAWN                = 31  
Callback_OLD.ON_INPUT_PLAYER_DEVICE_UPDATE        = 32  
Callback_OLD.ON_PICKUP_COLLECTED                  = 33  
Callback_OLD.ON_PICKUP_ROLL                       = 34  
Callback_OLD.ON_EQUIPMENT_USE                     = 35  
Callback_OLD.POST_EQUIPMENT_USE                   = 36  
Callback_OLD.ON_INTERACTABLE_ACTIVATE             = 37  
Callback_OLD.ON_HIT_PROC                          = 38  
Callback_OLD.ON_DAMAGED_PROC                      = 39  
Callback_OLD.ON_KILL_PROC                         = 40  
Callback_OLD.NET_MESSAGE_ON_RECEIVED              = 41  
Callback_OLD.CONSOLE_ON_COMMAND                   = 42  
```

<br><br>

---

## Enums  

<a name="Priority"></a>
```lua
Callback_OLD.Priority = {
    NORMAL    = 0  
    BEFORE    = 1000  
    AFTER     = -1000  
}
```

<br><br>

---

## Static Methods  

<a name="get_type_name"></a>
```lua
Callback_OLD.get_type_name(num_id) -> string  
```

Returns the string name of the callback type with the given ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`num_id` | number | The numerical ID of the callback type (`0` to `42`).

<br><br>

<a name="add"></a>
```lua
Callback_OLD.add(callback, fn, [priority]) -> number  
```

Registers a function under a callback type.  
Returns the unique ID of the registered function.  
  
**Priority Convention**  
To allow for a decent amount of space between priorities,  
use the enum values in [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority).  
If you need to be more specific than that, try to keep a distance of at least `100`.  
  
**Parameters**  
Parameter | Type | Description
| - | - | -
`callback` | number | The [callback type](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#constants) to register under.
`fn` | function | The function to register. <br>The parameters for it depend on the callback type (see below).
`[priority]` | number | *Optional.* The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.  
  
**Callbacks**  
Parameters are listed in order for each callback.  
Callback | Parameters  
| --------------------------------- | ----------  
`ON_LOAD` | None  
`POST_LOAD` | None  
`ON_STEP` | None  
`PRE_STEP` | None  
`POST_STEP` | None  
`ON_DRAW` | None  
`PRE_HUD_DRAW` | None  
`ON_HUD_DRAW` | None  
`POST_HUD_DRAW` | None  
`CAMERA_ON_VIEW_CAMERA_UPDATE` | None  
`ON_SCREEN_REFRESH` | None  
`ON_GAME_START` | None  
`ON_GAME_END` | None  
`ON_DIRECTOR_POPULATE_SPAWN_ARRAYS` | None  
`ON_STAGE_START` | None  
`ON_SECOND` | `minute` (number) - Current minute on the timer <br>`second` (number) - Current second on the timer  
`ON_MINUTE` | `minute` (number) - Current minute on the timer <br>`second` (number) - Current second on the timer  
`ON_ATTACK_CREATE` |  
`ON_ATTACK_HIT` |  
`ON_ATTACK_HANDLE_START` |  
`ON_ATTACK_HANDLE_END` |  
`ON_DAMAGE_BLOCKED` |  
`ON_ENEMY_INIT` |  
`ON_ELITE_INIT` |  
`ON_DEATH` | `actor` (Actor) - The actor that died <br>`out_of_bounds` (bool) - `true` if the actor died by falling out of bounds  
`ON_PLAYER_INIT` |  
`ON_PLAYER_STEP` |  
`PRE_PLAYER_HUD_DRAW` |  
`ON_PLAYER_HUD_DRAW` |  
`ON_PLAYER_INVENTORY_UPDATE` |  
`ON_PLAYER_DEATH` |  
`ON_CHECKPOINT_RESPAWN` |  
`ON_INPUT_PLAYER_DEVICE_UPDATE` |  
`ON_PICKUP_COLLECTED` |  
`ON_PICKUP_ROLL` |  
`ON_EQUIPMENT_USE` |  
`POST_EQUIPMENT_USE` |  
`ON_INTERACTABLE_ACTIVATE` |  
`ON_HIT_PROC` |  
`ON_DAMAGED_PROC` |  
`ON_KILL_PROC` |  
`NET_MESSAGE_ON_RECEIVED` |  
`CONSOLE_ON_COMMAND` | 

<br><br>

<a name="remove"></a>
```lua
Callback_OLD.remove(id) -> nil  
```

Removes a registered callback function.  
The ID is the one from [`Callback.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#add).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The unique ID of the registered function to remove.

<br><br>

<a name="remove_all"></a>
```lua
Callback_OLD.remove_all() -> nil  
```

Removes all registered callbacks functions from your namespace.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None