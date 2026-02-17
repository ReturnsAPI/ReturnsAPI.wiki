* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#constants)  

* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#enums)  
  * [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#static-methods)  
  * [`Callback.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#add)  
  * [`Callback.add_SO`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#add_SO)  
  * [`Callback.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#remove_all)  
  * [`Callback.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#find)  
  * [`Callback.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#find_all)  
  * [`Callback.wrap_type`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#wrap_type)  
  * [`Callback.wrap_function`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#wrap_function)  
  * [`Callback.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#new)  

* [**Instance Methods (CallbackType)**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#instance-methods-callbacktype)  
  * [`callback:call`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#call)  
  * [`Callback.has_any`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#has_any)  

* [**Instance Methods (CallbackFunction)**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#instance-methods-callbackfunction)  
  * [`callback:remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#remove)  
  * [`callback:is_enabled`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#is_enabled)  
  * [`callback:toggle`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#toggle)  

<br><br>

---

## Constants  

```lua
Callback.ON_LOAD                              = 0  
Callback.POST_LOAD                            = 1  
Callback.ON_STEP                              = 2  
Callback.PRE_STEP                             = 3  
Callback.POST_STEP                            = 4  
Callback.ON_DRAW                              = 5  
Callback.PRE_HUD_DRAW                         = 6  
Callback.ON_HUD_DRAW                          = 7  
Callback.POST_HUD_DRAW                        = 8  
Callback.CAMERA_ON_VIEW_CAMERA_UPDATE         = 9  
Callback.ON_SCREEN_REFRESH                    = 10  
Callback.ON_GAME_START                        = 11  
Callback.ON_GAME_END                          = 12  
Callback.ON_DIRECTOR_POPULATE_SPAWN_ARRAYS    = 13  
Callback.ON_STAGE_START                       = 14  
Callback.ON_SECOND                            = 15  
Callback.ON_MINUTE                            = 16  
Callback.ON_ATTACK_CREATE                     = 17  
Callback.ON_ATTACK_HIT                        = 18  
Callback.ON_ATTACK_HANDLE_START               = 19  
Callback.ON_ATTACK_HANDLE_END                 = 20  
Callback.ON_DAMAGE_BLOCKED                    = 21  
Callback.ON_ENEMY_INIT                        = 22  
Callback.ON_ELITE_INIT                        = 23  
Callback.ON_DEATH                             = 24  
Callback.ON_PLAYER_INIT                       = 25  
Callback.ON_PLAYER_STEP                       = 26  
Callback.PRE_PLAYER_HUD_DRAW                  = 27  
Callback.ON_PLAYER_HUD_DRAW                   = 28  
Callback.ON_PLAYER_INVENTORY_UPDATE           = 29  
Callback.ON_PLAYER_DEATH                      = 30  
Callback.ON_CHECKPOINT_RESPAWN                = 31  
Callback.ON_INPUT_PLAYER_DEVICE_UPDATE        = 32  
Callback.ON_PICKUP_COLLECTED                  = 33  
Callback.ON_PICKUP_ROLL                       = 34  
Callback.ON_EQUIPMENT_USE                     = 35  
Callback.POST_EQUIPMENT_USE                   = 36  
Callback.ON_INTERACTABLE_ACTIVATE             = 37  
Callback.ON_HIT_PROC                          = 38  
Callback.ON_DAMAGED_PROC                      = 39  
Callback.ON_KILL_PROC                         = 40  
Callback.NET_MESSAGE_ON_RECEIVED              = 41  
Callback.CONSOLE_ON_COMMAND                   = 42  
```

<br><br>

The following are custom callbacks added by ReturnsAPI.  

```lua
Callback.CUSTOM_START    = 10000  
```

```lua
Callback.ON_HEAL              = 10000  
Callback.ON_SHIELD_BREAK      = 10001  
Callback.ON_SHIELD_RESTORE    = 10002  
Callback.ON_SKILL_ACTIVATE    = 10003  
Callback.ON_EQUIPMENT_SWAP    = 10004  
```

<br><br>

---

## Enums  

<a name="Priority"></a>
```lua
Callback.Priority = {
    NORMAL    = 0  
    BEFORE    = 1000  
    AFTER     = -1000  
}
```

<br><br>

---

## Properties  

**Wrapper (CallbackType)**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the callback type.  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace the callback type is in.  
`identifier` | string | *Read-only.* The identifier for the callback type within the namespace.  
  
<br>  
  
**Wrapper (CallbackFunction)**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the callback function.  
`RAPI` | string | *Read-only.* The wrapper name.  

<br><br>

---

## Static Methods  

<a name="add"></a>
```lua
Callback.add(callback, fn) -> CallbackFunction  
Callback.add(callback, priority, fn) -> CallbackFunction  
```

Registers a function under a callback type.  
Returns a CallbackFunction wrapper containing a unique ID for the registered function.  
  
**Priority Convention**  
To allow for a decent amount of space between priorities,  
use the enum values in [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority).  
If you need to be more specific than that, try to keep a distance of at least `100`.  
  
**Parameters**  
Parameter | Type | Description
| - | - | -
`callback` | CallbackType | The [callback type](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#constants) to register under.
`fn` | function | The function to register. <br>The parameters for it depend on the callback type (see below).

Parameter | Type | Description
| - | - | -
`callback` | CallbackType | The [callback type](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#constants) to register under.
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register. <br>The parameters for it depend on the callback type (see below).  
  
**Callbacks**  
Parameters are listed in order for each callback.  
Callback | Parameters  
| --------------------------------- | ----------  
`ON_LOAD` | None <br><br>This is never called.  
`POST_LOAD` | None <br><br>This is never called.  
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
`ON_ATTACK_CREATE` | `attack_info` (AttackInfo)  
`ON_ATTACK_HIT` | `hit_info` (HitInfo)  
`ON_ATTACK_HANDLE_START` | `attack_info` (AttackInfo)  
`ON_ATTACK_HANDLE_END` | `attack_info` (AttackInfo)  
`ON_DAMAGE_BLOCKED` | `actor` (Actor) <br>`?` (?) <br>`?` (number)  
`ON_ENEMY_INIT` | `actor` (Actor)  
`ON_ELITE_INIT` | `actor` (Actor)  
`ON_DEATH` | `actor` (Actor) - The actor that died <br>`out_of_bounds` (bool) - `true` if the actor died by falling out of bounds  
`ON_PLAYER_INIT` | `player` (Player)  
`ON_PLAYER_STEP` | `player` (Player)  
`PRE_PLAYER_HUD_DRAW` | `player` (Player) <br>`x` (number) <br>`y` (number)  
`ON_PLAYER_HUD_DRAW` | `player` (Player) <br>`x` (number) <br>`y` (number)  
`ON_PLAYER_INVENTORY_UPDATE` | `player` (Player)  
`ON_PLAYER_DEATH` | `player` (Player)  
`ON_CHECKPOINT_RESPAWN` | `player` (Player)  
`ON_INPUT_PLAYER_DEVICE_UPDATE` | `?` (number)  
`ON_PICKUP_COLLECTED` | `pickup` (Instance) <br>`actor` (Actor)  
`ON_PICKUP_ROLL` | `?` (?)  
`ON_EQUIPMENT_USE` | `player` (Player) <br>`equipment` (Equipment) <br>`?` (bool) <br>`?` (number)  
`POST_EQUIPMENT_USE` | `player` (Player) <br>`equipment` (Equipment) <br>`?` (bool) <br>`?` (number)  
`ON_INTERACTABLE_ACTIVATE` | `interactable` (Instance) <br>`player` (Player)  
`ON_HIT_PROC` | `attacker` (Actor) <br>`target` (Actor) <br>`hit_info` (HitInfo)  
`ON_DAMAGED_PROC` | `actor` (Actor) <br>`hit_info` (HitInfo)  
`ON_KILL_PROC` | `target` (Actor) <br>`attacker` (Actor)  
`NET_MESSAGE_ON_RECEIVED` | `packet` (Packet) <br>`buffer` (Buffer) <br>`buffer_tell` (number) <br>`player` (Player)  
`CONSOLE_ON_COMMAND` | `command` (string)  
  
**ReturnsAPI Custom Callbacks**  
The following are custom callbacks added by ReturnsAPI.  
Callback | Parameters  
| --------------------------------- | ----------  
`ON_HEAL` | `actor` (Actor) - The actor that is being healed. <br>`amount` (table) - The heal value; access with `.value`. <br><br>Set `amount.value` to change the heal value. <br>This is called *before* healing is applied, and does <br>*not* cover passive health regeneration or Sprouting Egg.  
`ON_SHIELD_BREAK` | `actor` (Actor) <br>`hit_info` (HitInfo) <br><br>This only runs when the actor loses shield <br>from taking damage, not when setting `shield`.  
`ON_SHIELD_RESTORE` | `actor` (Actor) <br><br>This runs *before* `shield = maxshield`.  
`ON_SKILL_ACTIVATE` | `actor` (Actor) <br>`slot` (number)  
`ON_EQUIPMENT_SWAP` | `actor` (Actor) <br>`new` (Equipment) <br>`old` (Equipment) <br><br>Runs *before* the equipment is actually set for the actor. 

<br><br>

<a name="add_SO"></a>
```lua
Callback.add_SO(callback, fn) -> CallbackFunction  
Callback.add_SO(callback, priority, fn) -> CallbackFunction  
```

Variant of [`Callback.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#add) that passes `self, other`  
as the first two arguments to the callback function,  
which may have useful context for some callback types.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`callback` | CallbackType | The [callback type](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#constants) to register under.
`fn` | function | The function to register. <br>The parameters for it are `self, other`, followed <br>by parameters of the callback type (see above).

Parameter | Type | Description
| - | - | -
`callback` | CallbackType | The [callback type](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#constants) to register under.
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register. <br>The parameters for it are `self, other`, followed <br>by parameters of the callback type (see above).

<br><br>

<a name="remove_all"></a>
```lua
Callback.remove_all() -> nil  
```

Removes all registered callbacks functions from your namespace.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None

<br><br>

<a name="find"></a>
```lua
Callback.find(identifier, [namespace]) -> CallbackType or nil  
```

Searches for the specified callback type and returns it.  
  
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
Callback.find_all([namespace]) -> table  
```

Returns a table of all callback types in the specified namespace.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="wrap_type"></a>
```lua
Callback.wrap_type(id) -> CallbackType  
```

Returns a CallbackType wrapper containing the provided callback type.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The callback type to wrap.

<br><br>

<a name="wrap_function"></a>
```lua
Callback.wrap_function(id) -> CallbackFunction  
```

Returns a CallbackFunction wrapper containing the provided callback function ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The callback function ID to wrap.

<br><br>

---  
  
## Static Methods (Custom Callbacks)  

<br><br>

<a name="new"></a>
```lua
Callback.new(identifier) -> CallbackType  
```

Creates a new custom callback with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the custom callback.

<br><br>

---

## Instance Methods (CallbackType)  

<a name="call"></a>
```lua
callback:call([...]) -> Any or nil  
```

Call this custom callback; this should generally only be done by the custom callback creator.  
The return value is whatever the most recent return value of a callback function was.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[...]` |  | *Optional.* Optional values to pass to callback functions. <br>No wrapping/unwrapping is done on these <br>since this system is entirely Lua-sided.

<br><br>

<a name="has_any"></a>
```lua
Callback.has_any() -> bool  
```

Returns `true` if there are any callback functions present for this callback type.  
You can use this as a check before running any logic for {`call` | Callback#call}.  

**Parameters**  
None

<br><br>

---

## Instance Methods (CallbackFunction)  

<a name="remove"></a>
```lua
callback:remove() -> function  
```

Removes and returns the registered callback function.  

**Parameters**  
None

<br><br>

<a name="is_enabled"></a>
```lua
callback:is_enabled() -> bool  
```

Returns `true` if the callback function is enabled.  

**Parameters**  
None

<br><br>

<a name="toggle"></a>
```lua
callback:toggle(bool) -> nil  
```

Toggles the enabled status of the registered callback function.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`bool` | bool | `true` - Enable function <br>`false` - Disable function