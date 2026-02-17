Not to be confused with [ActorSkill](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill).  
  
<br><br>

---

* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#enums)  
  * [`Skill.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#Property)  
  * [`Skill.Slot`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#Slot)  
  * [`Skill.OverridePriority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#OverridePriority)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#static-methods)  
  * [`Skill.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#new)  
  * [`Skill.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#find)  
  * [`Skill.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#find_all)  
  * [`Skill.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#instance-methods)  
  * [`skill:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#print)  
  * [`skill:get_achievement`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#get_achievement)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Skill.Property = {
    NAMESPACE                      = 0  
    IDENTIFIER                     = 1  
    TOKEN_NAME                     = 2  
    TOKEN_DESCRIPTION              = 3  
    SPRITE                         = 4  
    SUBIMAGE                       = 5  
    COOLDOWN                       = 6  
    DAMAGE                         = 7  
    MAX_STOCK                      = 8  
    START_WITH_STOCK               = 9  
    AUTO_RESTOCK                   = 10  
    REQUIRED_STOCK                 = 11  
    REQUIRE_KEY_PRESS              = 12  
    ALLOW_BUFFERED_INPUT           = 13  
    USE_DELAY                      = 14  
    ANIMATION                      = 15  
    IS_UTILITY                     = 16  
    IS_PRIMARY                     = 17  
    REQUIRED_INTERRUPT_PRIORITY    = 18  
    HOLD_FACING_DIRECTION          = 19  
    OVERRIDE_STRAFE_DIRECTION      = 20  
    IGNORE_AIM_DIRECTION           = 21  
    DISABLE_AIM_STALL              = 22  
    DOES_CHANGE_ACTIVITY_STATE     = 23  
    ON_CAN_ACTIVATE                = 24  
    ON_ACTIVATE                    = 25  
    ON_STEP                        = 26  
    ON_EQUIPPED                    = 27  
    ON_UNEQUIPPED                  = 28  
    UPGRADE_SKILL                  = 29  
}
```

<a name="Slot"></a>
```lua
Skill.Slot = {
    PRIMARY      = 0  
    SECONDARY    = 1  
    UTILITY      = 2  
    SPECIAL      = 3  
}
```

<a name="OverridePriority"></a>
```lua
Skill.OverridePriority = {
    UPGRADE    = 0  
    BOOSTED    = 1  
    RELOAD     = 2  
    CANCEL     = 3  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The skill ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the skill is in.  
`identifier` | string | The identifier for the skill within the namespace.  
`token_name` | string |  
`token_description` | string |  
`sprite` | sprite |  
`subimage` | number |  
`cooldown` | number | The base cooldown of the skill (in frames).  
`damage` | number | The damage of the skill; `1` is 100% damage. <br>Does nothing if the skill/states themselves do not refer to it. <br>Can also be gotten using `GM.skill_get_damage( skill )`.  
`max_stock` | number |  
`start_with_stock` | bool | If `true`, this skill will start with `max_stock` instead of `0`.  
`auto_restock` | |  
`required_stock` | |  
`require_key_press` | bool |  
`allow_buffered_input` | |  
`use_delay` | |  
`animation` | |  
`is_utility` | bool |  
`is_primary` | bool |  
`required_interrupt_priority` | |  
`hold_facing_direction` | |  
`override_strafe_direction` | |  
`ignore_aim_direction` | bool |  
`disable_aim_stall` | bool |  
`does_change_activity_state` | |  
`on_can_activate` | number | The ID of the callback that runs when . <br>The callback function should have the arguments `(TODO)`.  
`on_activate` | number | The ID of the callback that runs when the skill is used. <br>The callback function should have the arguments `actor, skill, slot`.  
`on_step` | number | The ID of the callback that runs every frame while slotted. <br>The callback function should have the arguments `actor, skill, slot`.  
`on_equipped` | number | The ID of the callback that runs when the skill is slotted. <br>The callback function should have the arguments `actor, skill, slot`.  
`on_unequipped` | number | The ID of the callback that runs when the skill is unslotted. <br>The callback function should have the arguments `actor, skill, slot`.  
`upgrade_skill` | number | The ID of the skill to upgrade to when picking up Ancient Scepter.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Skill.new(identifier) -> Skill  
```

Creates a new skill with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the skill.

<br><br>

<a name="find"></a>
```lua
Skill.find(identifier, [namespace]) -> Skill or nil  
```

Searches for the specified skill and returns it.  
  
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
Skill.find_all(filter, [property]) -> table  
```

Returns a table of skills matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Skill.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Skill.wrap(id) -> Skill  
```

Returns an Skill wrapper containing the provided skill ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The skill ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
skill:print() -> nil  
```

Prints the skill's properties.  

**Parameters**  
None

<br><br>

<a name="get_achievement"></a>
```lua
skill:get_achievement() -> Achievement  
```

Returns the associated [Achievement](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement) if it exists,  
or an invalid Achievement if it does not.  

**Parameters**  
None