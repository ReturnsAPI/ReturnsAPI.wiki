* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#enums)  
  * [`Survivor.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#Property)  
  * [`Survivor.Class`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#Class)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#static-methods)  
  * [`Survivor.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#new)  
  * [`Survivor.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#find)  
  * [`Survivor.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#find_all)  
  * [`Survivor.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#instance-methods)  
  * [`survivor:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#print)  
  * [`survivor:set_stats_base`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#set_stats_base)  
  * [`survivor:set_stats_level`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#set_stats_level)  
  * [`survivor:get_stats_base`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#get_stats_base)  
  * [`survivor:get_stats_level`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#get_stats_level)  
  * [`survivor:add_skill`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#add_skill)  
  * [`survivor:remove_skill`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#remove_skill)  
  * [`survivor:remove_skill_at_index`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#remove_skill_at_index)  
  * [`survivor:get_skills`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#get_skills)  
  * [`survivor:add_skin`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#add_skin)  
  * [`survivor:get_achievement`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#get_achievement)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Survivor.Property = {
    NAMESPACE                  = 0  
    IDENTIFIER                 = 1  
    TOKEN_NAME                 = 2  
    TOKEN_NAME_UPPER           = 3  
    TOKEN_DESCRIPTION          = 4  
    TOKEN_END_QUOTE            = 5  
    SKILL_FAMILY_Z             = 6  
    SKILL_FAMILY_X             = 7  
    SKILL_FAMILY_C             = 8  
    SKILL_FAMILY_V             = 9  
    SKIN_FAMILY                = 10  
    ALL_LOADOUT_FAMILIES       = 11  
    ALL_SKILL_FAMILIES         = 12  
    SPRITE_LOADOUT             = 13  
    SPRITE_TITLE               = 14  
    SPRITE_IDLE                = 15  
    SPRITE_PORTRAIT            = 16  
    SPRITE_PORTRAIT_SMALL      = 17  
    SPRITE_PALETTE             = 18  
    SPRITE_PORTRAIT_PALETTE    = 19  
    SPRITE_LOADOUT_PALETTE     = 20  
    SPRITE_CREDITS             = 21  
    PRIMARY_COLOR              = 22  
    SELECT_SOUND_ID            = 23  
    LOG_ID                     = 24  
    ACHIEVEMENT_ID             = 25  
    MILESTONE_KILLS_1          = 26  
    MILESTONE_ITEMS_1          = 27  
    MILESTONE_STAGES_1         = 28  
    ON_INIT                    = 29  
    ON_STEP                    = 30  
    ON_REMOVE                  = 31  
    IS_SECRET                  = 32  
    CAPE_OFFSET                = 33  
}
```

<a name="Class"></a>
```lua
Survivor.Class = {
    COMMANDO     = 0  
    HUNTRESS     = 1  
    ENFORCER     = 2  
    BANDIT       = 3  
    HAND         = 4  
    ENGINEER     = 5  
    MINER        = 6  
    SNIPER       = 7  
    ACRID        = 8  
    MERCENARY    = 9  
    LOADER       = 10  
    CHEF         = 11  
    PILOT        = 12  
    ARTIFICER    = 13  
    DRIFTER      = 14  
    ROBOMANDO    = 15  
}
```

```lua
Survivor.CUSTOM_START    = 16  
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The survivor ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the survivor is in.  
`identifier` | string | The identifier for the survivor within the namespace.  
`token_name` | string |  
`token_name_upper` | string |  
`token_description` | string |  
`token_end_quote` | string |  
`skill_family_z` | |  
`skill_family_x` | |  
`skill_family_c` | |  
`skill_family_v` | |  
`skin_family` | |  
`all_loadout_families` | |  
`all_skill_families` | |  
`sprite_loadout` | sprite |  
`sprite_title` | sprite |  
`sprite_idle` | sprite |  
`sprite_portrait` | sprite |  
`sprite_portrait_small` | sprite |  
`sprite_palette` | sprite | **This should not be manually set.**  
`sprite_portrait_palette` | sprite | Unused in vanilla, but used by ReturnsAPI. **This should not be manually set.**  
`sprite_loadout_palette` | sprite | Unused in vanilla, but used by ReturnsAPI. **This should not be manually set.**  
`sprite_credits` | sprite |  
`primary_color` | color |  
`select_sound_id` | sound |  
`log_id` | number |  
`achievement_id` | number |  
`milestone_kills_1` | |  
`milestone_items_1` | |  
`milestone_stages_1` | |  
`on_init` | number | The ID of the callback that runs when an instance of the survivor is created. <br>The callback function should have the argument `actor`.  
`on_step` | number | The ID of the callback that runs when (TODO). <br>The callback function should have the arguments `(TODO)`.  
`on_remove` | number | The ID of the callback that runs when (TODO). <br>The callback function should have the arguments `(TODO)`.  
`is_secret` | bool |  
`cape_offset` | Array | Stores the drawing offset for Prophet's Cape. <br>Array order: `x_offset, y_offset, x_offset_climbing, y_offset_climbing`  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Survivor.new(identifier) -> Survivor  
```

Creates a new survivor with the given identifier if it does not already exist,  
or returns the existing one if it does.  
  
The survivor will have a placeholder skill created for each slot.  
You can call [`survivor:get_skills( slot )[1]`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#get_skills) to access them.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the survivor.

<br><br>

<a name="find"></a>
```lua
Survivor.find(identifier, [namespace]) -> Survivor or nil  
```

Searches for the specified survivor and returns it.  
  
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
Survivor.find_all(filter, [property]) -> table  
```

Returns a table of survivors matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Survivor.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Survivor.wrap(id) -> Survivor  
```

Returns an Survivor wrapper containing the provided survivor ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The survivor ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
survivor:print() -> nil  
```

Prints the survivor's properties.  

**Parameters**  
None

<br><br>

<a name="set_stats_base"></a>
```lua
survivor:set_stats_base(table) -> nil  
```

Sets the base stats for the survivor.  
  
**Valid stats**  
Property | Type | Description  
| - | - | -  
`health` | number | `110` by default.  
`damage` | number | `12` by default.  
`regen` | number | `0.01` by default.  
`armor` | number | `0` by default.  
`attack_speed` | number | `1` by default.  
`critical_chance` | number | `1` by default.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | A key-value pair table containing stats to set.

<br><br>

<a name="set_stats_level"></a>
```lua
survivor:set_stats_level(table) -> nil  
```

Sets the stats gained per level up for the survivor.  
  
**Valid stats**  
Property | Type | Description  
| - | - | -  
`health` | number | `32` by default.  
`damage` | number | `3` by default.  
`regen` | number | `0.002` by default.  
`armor` | number | `2` by default.  
`attack_speed` | number | `0` by default.  
`critical_chance` | number | `0` by default.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | A key-value pair table containing stats to set.

<br><br>

<a name="get_stats_base"></a>
```lua
survivor:get_stats_base() -> table or nil  
```

Returns the base stats for the survivor; valid stats are listed in [`set_stats_base`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#set_stats_base).  
Returns `nil` if `set_stats_base` was never called for the survivor.  

**Parameters**  
None

<br><br>

<a name="get_stats_level"></a>
```lua
survivor:get_stats_level() -> table or nil  
```

Returns the stats gained per level up for the survivor; valid stats are listed in [`set_stats_level`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#set_stats_level).  
Returns `nil` if `set_stats_level` was never called for the survivor.  

**Parameters**  
None

<br><br>

<a name="add_skill"></a>
```lua
survivor:add_skill(slot, skill) -> nil  
```

Adds a skill to the specified slot.  
Does nothing if the skill is already present in that slot.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to add to.
`skill` | Skill | The skill to add.

<br><br>

<a name="remove_skill"></a>
```lua
survivor:remove_skill(slot, skill) -> nil  
```

Removes a skill from the specified slot.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to remove from.
`skill` | Skill | The skill to remove.

<br><br>

<a name="remove_skill_at_index"></a>
```lua
survivor:remove_skill_at_index(slot, index) -> nil  
```

Removes the skill at the given index from the specified slot.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to remove from.
`index` | number | The index at which to remove, starting at `1`.

<br><br>

<a name="get_skills"></a>
```lua
survivor:get_skills(slot) -> table  
```

Returns a table containing a list of Skills belonging to the specified slot.  
  
*Technical:* Returns a table copy of `survivor.skill_family_<slot>.elements`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to get from.

<br><br>

<a name="add_skin"></a>
```lua
survivor:add_skin(identifiers, palette, palette_portrait, palette_loadout, [paint_color]) -> nil  
```

Adds a skin(s).  
Existing identifiers will be overwritten with the new palette.  
  
For modded survivors, the **first skin added should be the default palette**.  
  
**Vanilla skins**  
The modified vanilla palettes that ReturnsAPI uses can be found in `ReturnsAPI-ReturnsAPI/core/sprites`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifiers` | string or table | The identifier(s) for the skin(s); consider prefixing with your mod's namespace. <br>If multiple skins are in the given sprites, pass a table of identifiers (one for each).
`palette` | sprite | The palette sprite used in-run.
`palette_portrait` | sprite | The palette sprite used in the character portrait. <br>Skin count (width) should be equal to `palette`.
`palette_loadout` | sprite | The palette sprite used in the character select animation. <br>Skin count (width) should be equal to `palette`.
`[paint_color]` | color or table | *Optional.* The color of the paint in the achievement popup's paint bucket. <br>If multiple skins are in the given sprites, pass a table of colors (one for each). <br>If not provided, the paint bucket icon will not appear.

<br><br>

<a name="get_achievement"></a>
```lua
survivor:get_achievement() -> Achievement  
```

Returns the associated [Achievement](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement) if it exists,  
or an invalid Achievement if it does not.  

**Parameters**  
None