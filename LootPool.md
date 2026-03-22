* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#constants)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#static-methods)  
  * [`LootPool.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#new)  
  * [`LootPool.new_from_tier`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#new_from_tier)  
  * [`LootPool.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#find)  
  * [`LootPool.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#find_all)  
  * [`LootPool.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#instance-methods)  
  * [`lootPool:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#print)  
  * [`lootPool:add_item`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#add_item)  
  * [`lootPool:remove_item`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#remove_item)  
  * [`lootPool:add_equipment`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#add_equipment)  
  * [`lootPool:remove_equipment`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#remove_equipment)  
  * [`lootPool:roll`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#roll)  
  * [`lootPool:get_crate`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool#get_crate)  

<br><br>

---

## Constants  

```lua
LootPool.COMMON            = 0  
LootPool.UNCOMMON          = 1  
LootPool.RARE              = 2  
LootPool.EQUIPMENT         = 3  
LootPool.BOSS              = 4  
LootPool.BOSS_EQUIPMENT    = 5  
LootPool.FOOD              = 6  
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the loot pool.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the loot pool is in.  
`identifier` | string | The identifier for the loot pool within the namespace.  
`drop_pool` | number | List containing item/equipment `object_id`s that may appear as drops.  
`available_drop_pool` | number | List containing item/equipment `object_id`s that may appear as drops. <br>Populated on run creation from `drop_pool` and is what's actually used.  
`item_tier` | number | The associated item tier.  
`is_equipment_pool` | bool | Whether or not this pool is marked as dropping equipment. <br>`false` by default.  
  
<br>  
  
The following modify the generated command crate.  
(Not available for vanilla LootPools.)  
  
Property | Type | Description  
| - | - | -  
`crate_sprite` | sprite | The sprite ID of the crate.  
`crate_sprite_death` | sprite | The sprite ID of the crate after use.  
`crate_outline_index_inactive` | number |  
`crate_outline_index_active` | number |  
`crate_sprite_ping` | sprite |  
`crate_col_index` | number |  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
LootPool.new(identifier) -> LootPool  
```

Creates a new loot pool with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the loot pool.

<br><br>

<a name="new_from_tier"></a>
```lua
LootPool.new_from_tier(tier) -> LootPool  
```

Creates a new loot pool using an item tier as a base,  
automatically populating the pool's properties and  
setting the item tier's `*_pool_for_reroll` properties.  
  
This also populates the pool's `drop_pool` with all items *currently* in the tier;  
if you are relying on this, this must be called *after* setting all desired items to the tier.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`tier` | ItemTier | The item tier to use as a base.

<br><br>

<a name="find"></a>
```lua
LootPool.find(identifier, [namespace]) -> LootPool or nil  
```

Searches for the specified loot pool and returns it.  
  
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
LootPool.find_all([namespace]) -> table  
```

Returns a table of all loot pools in the specified namespace.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[namespace]` | string | *Optional.* The namespace to check.

<br><br>

<a name="wrap"></a>
```lua
LootPool.wrap(pool) -> LootPool  
```

Returns an LootPool wrapper containing the provided loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`pool` | number | The loot pool to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
lootPool:print() -> nil  
```

Prints the loot pool's properties.  

**Parameters**  
None

<br><br>

<a name="add_item"></a>
```lua
lootPool:add_item(...) -> nil  
```

Adds an item(s) to the loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | Item(s) | A variable number of items. <br>Alternatively, a table may be provided.

<br><br>

<a name="remove_item"></a>
```lua
lootPool:remove_item(...) -> nil  
```

Removes an item(s) from the loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | Item(s) | A variable number of items. <br>Alternatively, a table may be provided.

<br><br>

<a name="add_equipment"></a>
```lua
lootPool:add_equipment(...) -> nil  
```

Adds (an) equipment to the loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | Equipment | A variable number of equipment. <br>Alternatively, a table may be provided.

<br><br>

<a name="remove_equipment"></a>
```lua
lootPool:remove_equipment(...) -> nil  
```

Removes (an) equipment from the loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | Equipment | A variable number of equipment. <br>Alternatively, a table may be provided.

<br><br>

<a name="roll"></a>
```lua
lootPool:roll([required_loot_tags], [disallowed_loot_tags]) -> Item, Object  
```

Rolls for a random item from the loot pool, taking  
into account allowed and disallowed loot tags.  
  
Returns the chosen Item and its pickup object.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[required_loot_tags]` | number or table | *Optional.* A bit sum of flags; the chosen item must have at least one. <br>Alternatively, table containing multiple flags can be provided. <br>`0` by default.
`[disallowed_loot_tags]` | number or table | *Optional.* A bit sum of flags; the chosen item must not have any of these. <br>Alternatively, table containing multiple flags can be provided. <br>`0` by default.

<br><br>

<a name="get_crate"></a>
```lua
lootPool:get_crate() -> Object  
```

Returns the command crate that was generated alongside this loot pool.  

**Parameters**  
None