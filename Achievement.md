* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#enums)  
  * [`Achievement.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#Property)  
  * [`Achievement.Kind`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#Kind)  
  * [`Achievement.Group`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#Group)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#static-methods)  
  * [`Achievement.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#new)  
  * [`Achievement.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#find)  
  * [`Achievement.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#find_all)  
  * [`Achievement.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#instance-methods)  
  * [`achievement:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#print)  
  * [`achievement:set_unlock_artifact`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#set_unlock_artifact)  
  * [`achievement:set_unlock_equipment`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#set_unlock_equipment)  
  * [`achievement:set_unlock_item`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#set_unlock_item)  
  * [`achievement:set_unlock_skill`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#set_unlock_skill)  
  * [`achievement:set_unlock_skin`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#set_unlock_skin)  
  * [`achievement:set_unlock_survivor`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#set_unlock_survivor)  
  * [`achievement:is_unlocked`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#is_unlocked)  
  * [`achievement:is_unlocked_any`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#is_unlocked_any)  
  * [`achievement:add_progress`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#add_progress)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Achievement.Property = {
    NAMESPACE                = 0  
    IDENTIFIER               = 1  
    TOKEN_NAME               = 2  
    TOKEN_DESC               = 3  
    TOKEN_DESC2              = 4  
    TOKEN_UNLOCK_NAME        = 5  
    UNLOCK_KIND              = 6  
    UNLOCK_ID                = 7  
    SPRITE_ID                = 8  
    SPRITE_SUBIMAGE          = 9  
    SPRITE_SCALE             = 10  
    SPRITE_SCALE_INGAME      = 11  
    IS_HIDDEN                = 12  
    IS_TRIAL                 = 13  
    IS_SERVER_AUTHORATIVE    = 14  
    MILESTONE_ALT_UNLOCK     = 15  
    MILESTONE_SURVIVOR       = 16  
    PROGRESS                 = 17  
    UNLOCKED                 = 18  
    PARENT_ID                = 19  
    PROGRESS_NEEDED          = 20  
    DEATH_RESET              = 21  
    GROUP                    = 22  
    ON_COMPLETED             = 23  
}
```

<a name="Kind"></a>
```lua
Achievement.Kind = {
    NONE                           = 0  
    MODE                           = 1  
    SURVIVOR                       = 2  
    ITEM                           = 3  
    EQUIPMENT                      = 4  
    ARTIFACT                       = 5  
    SURVIVOR_LOADOUT_UNLOCKABLE    = 6  
}
```

<a name="Group"></a>
```lua
Achievement.Group = {
    CHALLENGE    = 0  
    CHARACTER    = 1  
    ARTIFACT     = 2  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The achievement ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the achievement is in.  
`identifier` | string | The identifier for the achievement within the namespace.  
`token_name` | string | The localization token for the achievement's name.  
`token_desc` | string |  
`token_desc2` | string |  
`token_unlock_name` | string | The localization token for the name of the associated content.  
`unlock_kind` | number |  
`unlock_id` | number |  
`sprite_id` | number |  
`sprite_subimage` | number |  
`sprite_scale` | number |  
`sprite_scale_ingame` | number |  
`is_hidden` | bool |  
`is_trial` | bool |  
`is_server_authorative` | bool |  
`milestone_alt_unlock` | |  
`milestone_survivor` | |  
`progress` | number |  
`unlocked` | |  
`parent_id` | number | The ID of the parent achievement to list the achievement under in Logbook. <br>Used in vanilla for survivor skill unlocks. <br>`-1` by default.  
`progress_needed` | number | The amount of progress required to unlock the achievement. <br>`1` by default.  
`death_reset` | bool | If `true`, progress will be reset on death. <br>`false` by default.  
`group` | number | The section to list under in Logbook. <br>`0` - Challenge <br>`1` - Characters <br>`2` - Artifacts <br>`0` by default.  
`on_completed` | number | The ID of the callback that runs when the achievement is unlocked. <br>The callback function should have no arguments.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Achievement.new(identifier) -> Achievement  
```

Creates a new achievement with the given identifier if it does not already exist,  
or returns the existing one if it does.  
  
The achievement can be associated with a *single*  
piece of content using the `set_unlock_*` instance methods below.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the achievement.

<br><br>

<a name="find"></a>
```lua
Achievement.find(identifier, [namespace]) -> Achievement or nil  
```

Searches for the specified achievement and returns it.  
  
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
Achievement.find_all(filter, [property]) -> table  
```

Returns a table of achievements matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Achievement.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Achievement.wrap(id) -> Achievement  
```

Returns an Achievement wrapper containing the provided achievement ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The achievement ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
achievement:print() -> nil  
```

Prints the achievement's properties.  

**Parameters**  
None

<br><br>

<a name="set_unlock_artifact"></a>
```lua
achievement:set_unlock_artifact(artifact) -> nil  
```

Associates the achievement with an artifact.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`artifact` | Artifact | The artifact to associate with.

<br><br>

<a name="set_unlock_equipment"></a>
```lua
achievement:set_unlock_equipment(equipment) -> nil  
```

Associates the achievement with an equipment.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`equipment` | Equipment | The equipment to associate with.

<br><br>

<a name="set_unlock_item"></a>
```lua
achievement:set_unlock_item(item) -> nil  
```

Associates the achievement with an item.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`item` | Item | The item to associate with.

<br><br>

<a name="set_unlock_skill"></a>
```lua
achievement:set_unlock_skill(skill) -> nil  
```

Associates the achievement with a skill.  
  
More specifically, it associates with all `SurvivorSkillLoadoutUnlockable`s  
that are of the skill, so the **skill must be added to the survivor first**.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`skill` | Skill | The skill to associate with.

<br><br>

<a name="set_unlock_skin"></a>
```lua
achievement:set_unlock_skin(skin) -> nil  
```

(TODO)  
  
Associates the achievement with a skin.  
  
More specifically, it associates with all `SurvivorSkinLoadoutUnlockable`s  
that are of the skin, so the **skin must be added to the survivor first**.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`skin` | ActorSkin | The skin to associate with.

<br><br>

<a name="set_unlock_survivor"></a>
```lua
achievement:set_unlock_survivor(survivor) -> nil  
```

Associates the achievement with a survivor.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`survivor` | Survivor | The survivor to associate with.

<br><br>

<a name="is_unlocked"></a>
```lua
achievement:is_unlocked() -> bool  
```

Returns `true` if the achievement is unlocked for this player.  

**Parameters**  
None

<br><br>

<a name="is_unlocked_any"></a>
```lua
achievement:is_unlocked_any() -> bool  
```

Returns `true` if the achievement is unlocked for any player in multiplayer.  

**Parameters**  
None

<br><br>

<a name="add_progress"></a>
```lua
achievement:add_progress(amount) -> nil  
```

Adds progress towards unlocking the achievement.  
The achievement will be unlocked once progress reaches `progress_needed`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`amount` | number | The amount of progress to add. <br>`1` by default.