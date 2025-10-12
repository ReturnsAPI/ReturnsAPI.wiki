Not to be confused with [Skill](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill).  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#static-methods)  
  * [`ActorSkill.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#wrap)  

* [**Struct Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#struct-methods)  
  * [`actorSkill:set_cooldown`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#set_cooldown)  
  * [`actorSkill:freeze_cooldown`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#freeze_cooldown)  
  * [`actorSkill:cancel_cooldown`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#cancel_cooldown)  
  * [`actorSkill:reset_cooldown`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#reset_cooldown)  
  * [`actorSkill:override_cooldown`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#override_cooldown)  
  * [`actorSkill:set_stock`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#set_stock)  
  * [`actorSkill:add_stock`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#add_stock)  
  * [`actorSkill:remove_stock`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill#remove_stock)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | | *Read-only.* The `sol.YYObjectBase*` being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
`skill` | Skill | *Read-only.* The Skill of the ActorSkill.  
  
<br>  
  
TODO add the rest  
  
Property | Type | Description  
| - | - | -  
`parent` | Actor | The parent of the ActorSkill.  
`skill_id` | number | The ID of the Skill of the ActorSkill.  
`slot_index` | number | The [skill slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#Slot) this ActorSkill is in.  

<br><br>

---

## Static Methods  

<a name="wrap"></a>
```lua
ActorSkill.wrap(actor_skill) -> ActorSkill  
```

Returns an ActorSkill wrapper containing the provided `actor_skill` struct.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`actor_skill` | Struct | The `actor_skill` struct to wrap.

<br><br>

---

## Struct Methods  

**These should be called using `.` instead of `:`**,  
since they are methods belonging to the struct and not the wrapper (i.e., they are [Script](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Script) s).  

<br><br>

<a name="set_cooldown"></a>
```lua
actorSkill:set_cooldown(value, slot) -> nil  
```

Sets the base cooldown of the ActorSkill.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` | number | The cooldown to set (in frames).
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to get from.

<br><br>

<a name="freeze_cooldown"></a>
```lua
actorSkill:freeze_cooldown() -> nil  
```

Freezes the remaining cooldown of the ActorSkill for one frame.  

**Parameters**  
None

<br><br>

<a name="cancel_cooldown"></a>
```lua
actorSkill:cancel_cooldown() -> nil  
```

Removes the remaining cooldown for the ActorSkill.  

**Parameters**  
None

<br><br>

<a name="reset_cooldown"></a>
```lua
actorSkill:reset_cooldown() -> nil  
```

Restarts the cooldown for the ActorSkill and adds  
a stock if the Skill's `auto_restock` is `true`.  

**Parameters**  
None

<br><br>

<a name="override_cooldown"></a>
```lua
actorSkill:override_cooldown(value) -> nil  
```

Sets the remaining cooldown of the ActorSkill.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` | number | The cooldown to set (in frames).

<br><br>

<a name="set_stock"></a>
```lua
actorSkill:set_stock(value) -> nil  
```

Sets the current stock of the ActorSkill.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` | number | The stock to set.

<br><br>

<a name="add_stock"></a>
```lua
actorSkill:add_stock(value, ignore_max) -> nil  
```

Adds (a) stock to the ActorSkill.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` | number | The amount of stocks to add.
`ignore_max` | bool | If `true`, added stocks can go past `max_stock`.

<br><br>

<a name="remove_stock"></a>
```lua
actorSkill:remove_stock(value) -> nil  
```

Removes (a) stock from the ActorSkill.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` | number | The amount of stocks to remove.