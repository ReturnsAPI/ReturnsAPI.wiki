* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#enums)  
  * [`Stage.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#static-methods)  
  * [`Stage.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#new)  
  * [`Stage.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#find)  
  * [`Stage.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#find_all)  
  * [`Stage.print_tiers`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#print_tiers)  
  * [`Stage.add_room`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#add_room)  
  * [`Stage.remove_all_rooms`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_all_rooms)  
  * [`Stage.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#instance-methods)  
  * [`stage:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#print)  
  * [`stage:set_tier`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#set_tier)  
  * [`stage:get_tiers`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#get_tiers)  
  * [`stage:get_room`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#get_room)  
  * [`stage:add_interactable`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#add_interactable)  
  * [`stage:remove_interactable`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_interactable)  
  * [`stage:remove_all_interactables`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_all_interactables)  
  * [`stage:add_interactable_loop`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#add_interactable_loop)  
  * [`stage:remove_interactable_loop`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_interactable_loop)  
  * [`stage:remove_all_interactables_loop`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_all_interactables_loop)  
  * [`stage:add_monster`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#add_monster)  
  * [`stage:remove_monster`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_monster)  
  * [`stage:remove_all_monsters`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_all_monsters)  
  * [`stage:add_monster_loop`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#add_monster_loop)  
  * [`stage:remove_monster_loop`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_monster_loop)  
  * [`stage:remove_all_monsters_loop`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#remove_all_monsters_loop)  
  * [`stage:set_title_screen_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#set_title_screen_properties)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Stage.Property = {
    NAMESPACE                      = 0  
    IDENTIFIER                     = 1  
    TOKEN_NAME                     = 2  
    TOKEN_SUBNAME                  = 3  
    SPAWN_ENEMIES                  = 4  
    SPAWN_ENEMIES_LOOP             = 5  
    SPAWN_INTERACTABLES            = 6  
    SPAWN_INTERACTABLES_LOOP       = 7  
    SPAWN_INTERACTABLE_RARITY      = 8  
    INTERACTABLE_SPAWN_POINTS      = 9  
    ALLOW_MOUNTAIN_SHRINE_SPAWN    = 10  
    CLASSIC_VARIANT_COUNT          = 11  
    IS_NEW_STAGE                   = 12  
    ROOM_LIST                      = 13  
    MUSIC_ID                       = 14  
    TELEPORTER_INDEX               = 15  
    POPULATE_BIOME_PROPERTIES      = 16  
    LOG_ID                         = 17  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The stage ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the stage is in.  
`identifier` | string | The identifier for the stage within the namespace.  
`token_name` | string | The localization token for the stage's name.  
`token_subname` | string | The localization token for the stage's subname.  
`spawn_enemies` | number (List) |  
`spawn_enemies_loop` | number (List) |  
`spawn_interactables` | number (List) |  
`spawn_interactables_loop` | number (List) |  
`spawn_interactable_rarity` | |  
`interactable_spawn_points` | |  
`allow_mountain_shrine_spawn` | bool |  
`classic_variant_count` | |  
`is_new_stage` | bool |  
`room_list` | number | The ID of a list containing the rooms (variants) of the stage.  
`music_id` | number | The ID of the sound to play as background music.  
`teleporter_index` | number |  
`populate_biome_properties` | Struct |  
`log_id` | number | The environment log ID of the stage.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Stage.new(identifier) -> Stage  
```

Creates a new stage with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the stage.

<br><br>

<a name="find"></a>
```lua
Stage.find(identifier, [namespace]) -> Stage or nil  
```

Searches for the specified stage and returns it.  
  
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
Stage.find_all(filter, [property]) -> table  
```

Returns a table of stages matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Stage.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Stage#Property) by default.

<br><br>

<a name="print_tiers"></a>
```lua
Stage.print_tiers() -> nil  
```

Prints the stage progression order.  

**Parameters**  
None

<br><br>

<a name="add_room"></a>
```lua
Stage.add_room(stage, ...) -> nil  
```

Adds a new room(s) to the stage, and adds it as  
a variant to the environment log (if applicable).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`stage` | Stage | The stage to add rooms to.
`...` | string(s) | A variable number of paths. <br>`~` expands to your mod folder.

<br><br>

<a name="remove_all_rooms"></a>
```lua
Stage.remove_all_rooms() -> nil  
```

Removes all rooms (variants) added from your mod.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None

<br><br>

<a name="wrap"></a>
```lua
Stage.wrap(id) -> Stage  
```

Returns a Stage wrapper containing the provided stage ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The stage ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
stage:print() -> nil  
```

Prints the item's properties.  

**Parameters**  
None

<br><br>

<a name="set_tier"></a>
```lua
stage:set_tier([...]) -> nil  
```

Adds the stage to the specified tiers *after removing it from its previous ones*  
(i.e., overwrites the stage's tier list).  
Tiers are indexed from 1.  
If *no arguments* are provided, removes the stage from progression.  
  
A new tier may be created by providing a tier 1 higher than the current count.  
(E.g., By default, there are 5 tiers of progression, excluding the final stage;  
assigning the stage to tier 6 will add another one.)  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[...]` |  | *Optional.* A variable number of tiers. <br>Alternatively, a table may be provided. <br>If not provided, removes stage from progression.

<br><br>

<a name="get_tiers"></a>
```lua
stage:get_tiers() -> table, bool  
```

Returns a table of tiers the stage is in,  
and `true` if the table is *not* empty.  

**Parameters**  
None

<br><br>

<a name="get_room"></a>
```lua
stage:get_room(variant) -> number  
```

Returns the room ID of the specified variant.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`variant` | number | The stage variant to get the room of. <br>Starts from `1`.

<br><br>

<a name="add_interactable"></a>
```lua
stage:add_interactable(...) -> nil  
```

Adds an [interactable card(s)](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard) to the stage's spawn pool.  
Does nothing if the card is already present.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | InteractableCard or string | A variable number of interactable cards. <br>Alternatively, a table may be provided. <br>Identifier strings may be provided if they are vanilla.

<br><br>

<a name="remove_interactable"></a>
```lua
stage:remove_interactable(...) -> nil  
```

Removes an [interactable card(s)](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard) from the stage's spawn pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | InteractableCard or string | A variable number of interactable cards. <br>Alternatively, a table may be provided. <br>Identifier strings may be provided if they are vanilla.

<br><br>

<a name="remove_all_interactables"></a>
```lua
stage:remove_all_interactables() -> nil  
```

Removes all interactable cards from the stage's spawn pool.  

**Parameters**  
None

<br><br>

<a name="add_interactable_loop"></a>
```lua
stage:add_interactable_loop(...) -> nil  
```

Adds an [interactable card(s)](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard) to the stage's post-loop spawn pool.  
Does nothing if the card is already present.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | InteractableCard or string | A variable number of interactable cards. <br>Alternatively, a table may be provided. <br>Identifier strings may be provided if they are vanilla.

<br><br>

<a name="remove_interactable_loop"></a>
```lua
stage:remove_interactable_loop(...) -> nil  
```

Removes an [interactable card(s)](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard) from the stage's post-loop spawn pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | InteractableCard or string | A variable number of interactable cards. <br>Alternatively, a table may be provided. <br>Identifier strings may be provided if they are vanilla.

<br><br>

<a name="remove_all_interactables_loop"></a>
```lua
stage:remove_all_interactables_loop() -> nil  
```

Removes all interactable cards from the stage's post-loop spawn pool.  

**Parameters**  
None

<br><br>

<a name="add_monster"></a>
```lua
stage:add_monster(...) -> nil  
```

Adds a [monster card(s)](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard) to the stage's spawn pool.  
Does nothing if the card is already present.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | MonsterCard or string | A variable number of monster cards. <br>Alternatively, a table may be provided. <br>Identifier strings may be provided if they are vanilla.

<br><br>

<a name="remove_monster"></a>
```lua
stage:remove_monster(...) -> nil  
```

Removes a [monster card(s)](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard) from the stage's spawn pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | MonsterCard or string | A variable number of monster cards. <br>Alternatively, a table may be provided. <br>Identifier strings may be provided if they are vanilla.

<br><br>

<a name="remove_all_monsters"></a>
```lua
stage:remove_all_monsters() -> nil  
```

Removes all monster cards from the stage's spawn pool.  

**Parameters**  
None

<br><br>

<a name="add_monster_loop"></a>
```lua
stage:add_monster_loop(...) -> nil  
```

Adds a [monster card(s)](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard) to the stage's post-loop spawn pool.  
Does nothing if the card is already present.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | MonsterCard or string | A variable number of monster cards. <br>Alternatively, a table may be provided. <br>Identifier strings may be provided if they are vanilla.

<br><br>

<a name="remove_monster_loop"></a>
```lua
stage:remove_monster_loop(...) -> nil  
```

Removes a [monster card(s)](https://github.com/ReturnsAPI/ReturnsAPI/wiki/MonsterCard) from the stage's post-loop spawn pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | MonsterCard or string | A variable number of monster cards. <br>Alternatively, a table may be provided. <br>Identifier strings may be provided if they are vanilla.

<br><br>

<a name="remove_all_monsters_loop"></a>
```lua
stage:remove_all_monsters_loop() -> nil  
```

Removes all monster cards from the stage's post-loop spawn pool.  

**Parameters**  
None

<br><br>

<a name="set_title_screen_properties"></a>
```lua
stage:set_title_screen_properties(ground_strip, [objs_back], [objs_front]) -> nil  
```

Sets the properties of the mini-planet on the title screen.  
  
If both `objs_back` and `objs_front` are empty,  
the default random object sprite set will be used.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`ground_strip` | sprite | The sprite to use for the planet's ground (64px x 393px).
`[objs_back]` | table | *Optional.* A table of sprites for the random objects on the planet, rendered *behind*.
`[objs_front]` | table | *Optional.* A table of sprites for the random objects on the planet, rendered *in front*.