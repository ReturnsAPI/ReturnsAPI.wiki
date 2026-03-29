* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#enums)  
  * [`Item.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#Property)  
  * [`Item.LootTag`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#LootTag)  
  * [`Item.StackKind`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#StackKind)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#static-methods)  
  * [`Item.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#new)  
  * [`Item.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#find)  
  * [`Item.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#find_all)  
  * [`Item.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#instance-methods)  
  * [`item:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#print)  
  * [`item:create`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#create)  
  * [`item:set_sprite`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#set_sprite)  
  * [`item:set_tier`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#set_tier)  
  * [`item:get_holding_actors`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#get_holding_actors)  
  * [`item:is_loot`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#is_loot)  
  * [`item:toggle_loot`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#toggle_loot)  
  * [`item:get_loot_pools`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#get_loot_pools)  
  * [`item:get_available_loot_pools`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#get_available_loot_pools)  
  * [`item:get_achievement`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#get_achievement)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Item.Property = {
    NAMESPACE          = 0  
    IDENTIFIER         = 1  
    TOKEN_NAME         = 2  
    TOKEN_TEXT         = 3  
    ON_ACQUIRED        = 4  
    ON_REMOVED         = 5  
    TIER               = 6  
    SPRITE_ID          = 7  
    OBJECT_ID          = 8  
    ITEM_LOG_ID        = 9  
    ACHIEVEMENT_ID     = 10  
    IS_HIDDEN          = 11  
    EFFECT_DISPLAY     = 12  
    ACTOR_COMPONENT    = 13  
    LOOT_TAGS          = 14  
    IS_NEW_ITEM        = 15  
}
```

<a name="LootTag"></a>
```lua
Item.LootTag = {
    CATEGORY_DAMAGE                  = 1  
    CATEGORY_HEALING                 = 2  
    CATEGORY_UTILITY                 = 4  
    EQUIPMENT_BLACKLIST_ENIGMA       = 8  
    EQUIPMENT_BLACKLIST_CHAOS        = 16  
    EQUIPMENT_BLACKLIST_ACTIVATOR    = 32  
    ITEM_BLACKLIST_ENGI_TURRETS      = 64  
    ITEM_BLACKLIST_VENDOR            = 128  
    ITEM_BLACKLIST_INFUSER           = 256  
}
```

<a name="StackKind"></a>
```lua
Item.StackKind = {
    NORMAL            = 0  
    TEMPORARY_BLUE    = 1  
    TEMPORARY_RED     = 2  
    ANY               = 3  
    TEMPORARY_ANY     = 4  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The item ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the item is in.  
`identifier` | string | The identifier for the item within the namespace.  
`token_name` | string | The localization token for the item's name.  
`token_text` | string | The localization token for the item's pickup text.  
`on_acquired` | number | The ID of the callback that runs when the item is acquired. <br>The callback function should have the arguments `actor, stack`. <br>`stack` is the value *after* pickup.  
`on_removed` | number | The ID of the callback that runs when the item is removed. <br>The callback function should have the arguments `actor, stack`. <br>`stack` is the value *before* removal.  
`tier` | number | The tier of the item.  
`sprite_id` | sprite | The sprite ID of the item.  
`object_id` | object | The object ID of the item.  
`item_log_id` | number | The item log ID of the item.  
`achievement_id` | number | The achievement ID of the item. <br>If *not* `-1`, the item will be locked until the achievement is unlocked.  
`is_hidden` | bool |  
`effect_display` | EffectDisplay |  
`actor_component` | |  
`loot_tags` | number | The *sum* of all loot tags applied to the item. <br>(E.g., `Item.LootTag.CATEGORY_DAMAGE + Item.LootTag.CATEGORY_HEALING` will add the damage and healing tags.)  
`is_new_item` | bool | `true` for new vanilla items added in *Returns*.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Item.new(identifier) -> Item  
```

Creates a new item with the given identifier if it does not already exist,  
or returns the existing one if it does.  
  
The pickup object for the item will have the same namespace and identifier.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the item.

<br><br>

<a name="find"></a>
```lua
Item.find(identifier, [namespace]) -> Item or nil  
```

Searches for the specified item and returns it.  
  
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
Item.find_all(filter, [property]) -> table  
```

Returns a table of items matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Item.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Item.wrap(id) -> Item  
```

Returns an Item wrapper containing the provided item ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The item ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
item:print() -> nil  
```

Prints the item's properties.  

**Parameters**  
None

<br><br>

<a name="create"></a>
```lua
item:create(x, y, [target], [hack_double]) -> Instance  
```

Spawns and returns an item drop.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x spawn coordinate.
`y` | number | The y spawn coordinate.
`[target]` | Instance | *Optional.* If provided, the drop will move towards the target instance's position. <br>The position is determined on spawn, and does not follow the instance if they move. <br>If `nil`, will drop in a random direction around the spawn location. <br>`nil` by default.
`[hack_double]` | bool | *Optional.* If `true`, spawns 2 drops. <br>`false` by default.

<br><br>

<a name="set_sprite"></a>
```lua
item:set_sprite(sprite) -> nil  
```

Sets the sprite of the item.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`sprite` | sprite | The sprite to set.

<br><br>

<a name="set_tier"></a>
```lua
item:set_tier(tier) -> nil  
```

Sets the tier of the item, and assigns it to the appropriate  
loot pool (will remove from all previous loot pools).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`tier` | number | The [tier](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#constants) to set.

<br><br>

<a name="get_holding_actors"></a>
```lua
item:get_holding_actors() -> table  
```

Returns a table of all actors that currently hold at least 1 stack of the item.  

**Parameters**  
None

<br><br>

<a name="is_loot"></a>
```lua
item:is_loot() -> bool  
```

Returns `true` if the item is available as a drop in at least one loot pool.  

**Parameters**  
None

<br><br>

<a name="toggle_loot"></a>
```lua
item:toggle_loot(bool) -> nil  
```

Toggles whether or not the item is available to drop from the loot pools it's in.  
  
*Technical:* When `gm.run_update_available_loot` is called, the item is removed  
from all `available_drop_pool`s if toggled off; `drop_pool` is *not* modified.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`bool` | bool | `true` - The item can drop as loot. <br>`false` - The item cannot drop as loot.

<br><br>

<a name="get_loot_pools"></a>
```lua
item:get_loot_pools() -> table  
```

Returns a table of all [LootPools](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPools) the item is in, ignoring [`toggle_loot`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#toggle_loot).  

**Parameters**  
None

<br><br>

<a name="get_available_loot_pools"></a>
```lua
item:get_available_loot_pools() -> table  
```

Returns a table of all [LootPools](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPools) the item is available to drop from.  

**Parameters**  
None

<br><br>

<a name="get_achievement"></a>
```lua
item:get_achievement() -> Achievement  
```

Returns the associated [Achievement](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement) if it exists,  
or an invalid Achievement if it does not.  

**Parameters**  
None