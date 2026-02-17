* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#enums)  
  * [`ActorState.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#Property)  
  * [`ActorState.ActivityFlag`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#ActivityFlag)  
  * [`ActorState.InterruptPriority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#InterruptPriority)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#static-methods)  
  * [`ActorState.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#new)  
  * [`ActorState.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#find)  
  * [`ActorState.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#find_all)  
  * [`ActorState.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#instance-methods)  
  * [`actorState:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#print)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
ActorState.Property = {
    NAMESPACE                    = 0  
    IDENTIFIER                   = 1  
    ON_ENTER                     = 2  
    ON_EXIT                      = 3  
    ON_STEP                      = 4  
    ON_GET_INTERRUPT_PRIORITY    = 5  
    CALLABLE_SERIALIZE           = 6  
    CALLABLE_DESERIALIZE         = 7  
    IS_SKILL_STATE               = 8  
    IS_CLIMB_STATE               = 9  
    ACTIVITY_FLAGS               = 10  
}
```

<a name="ActivityFlag"></a>
```lua
ActorState.ActivityFlag = {
    NONE                 = 0  
    ALLOW_ROPE_CANCEL    = 1  
    ALLOW_AIM_TURN       = 2  
}
```

<a name="InterruptPriority"></a>
```lua
ActorState.InterruptPriority = {
    ANY                       = 0  
    SKILL_INTERRUPT_PERIOD    = 1  
    SKILL                     = 2  
    PRIORITY_SKILL            = 3  
    LEGACY_ACTIVITY_STATE     = 4  
    CLIMB                     = 5  
    PAIN                      = 6  
    FROZEN                    = 7  
    CHARGE                    = 8  
    VEHICLE                   = 9  
    BURROWED                  = 10  
    SPAWN                     = 11  
    TELEPORT                  = 12  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The state ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the state is in.  
`identifier` | string | The identifier for the state within the namespace.  
`on_enter` | number | The ID of the callback that runs when the state is entered. <br>The callback function should have the arguments `actor, data`. <br>`data` is a persistent Struct created by the game.  
`on_exit` | number | The ID of the callback that runs when the state is exited. <br>The callback function should have the arguments `actor, data`. <br>`data` is a persistent Struct created by the game.  
`on_step` | number | The ID of the callback that runs every frame while in the state. <br>The callback function should have the arguments `actor, data`. <br>`data` is a persistent Struct created by the game.  
`on_get_interrupt_priority` | number |  
`callable_serialize` | |  
`callable_deserialize` | |  
`is_skill_state` | bool |  
`is_climb_state` | bool |  
`activity_flags` | number |  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
ActorState.new(identifier) -> ActorState  
```

Creates a new state with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the state.

<br><br>

<a name="find"></a>
```lua
ActorState.find(identifier, [namespace]) -> ActorState or nil  
```

Searches for the specified state and returns it.  
  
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
ActorState.find_all(filter, [property]) -> table  
```

Returns a table of states matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`ActorState.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorState#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
ActorState.wrap(id) -> ActorState  
```

Returns an ActorState wrapper containing the provided state ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The state ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
actorState:print() -> nil  
```

Prints the state's properties.  

**Parameters**  
None