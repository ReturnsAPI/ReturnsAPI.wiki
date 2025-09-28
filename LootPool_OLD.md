* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#constants)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#static-methods)  
  * [`LootPool_OLD.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#new)  
  * [`LootPool_OLD.new_from_tier`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#new_from_tier)  
  * [`LootPool_OLD.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#find)  
  * [`LootPool_OLD.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#instance-methods)  
  * [`lootPool_OLD:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#print_properties)  
  * [`lootPool_OLD:add_item`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#add_item)  
  * [`lootPool_OLD:remove_item`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#remove_item)  
  * [`lootPool_OLD:add_equipment`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#add_equipment)  
  * [`lootPool_OLD:remove_equipment`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#remove_equipment)  
  * [`lootPool_OLD:roll`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/LootPool_OLD#roll)  

<br><br>

---

## Constants  

```lua
LootPool_OLD.COMMON            = 0  
LootPool_OLD.UNCOMMON          = 1  
LootPool_OLD.RARE              = 2  
LootPool_OLD.EQUIPMENT         = 3  
LootPool_OLD.BOSS              = 4  
LootPool_OLD.BOSS_EQUIPMENT    = 5  
LootPool_OLD.FOOD              = 6  
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the loot pool.  
`RAPI` | string | *Read-only.* The wrapper name.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
LootPool_OLD.new(identifier) -> LootPool  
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
LootPool_OLD.new_from_tier(tier) -> LootPool  
```

Creates a new loot pool using an item tier as a base,  
automatically populating the pool's properties and  
setting the item tier's `_pool_for_reroll` properties.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`tier` | ItemTier | The item tier to use as a base.

<br><br>

<a name="find"></a>
```lua
LootPool_OLD.find(identifier, [namespace]) -> LootPool or nil  
```

Searches for the specified loot pool and returns it.  
If no namespace is provided, searches in your mod's namespace first, and vanilla pools second.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier to search for.
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="wrap"></a>
```lua
LootPool_OLD.wrap(pool) -> LootPool  
```

Returns an LootPool wrapper containing the provided loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`pool` | number | The loot pool to wrap.

<br><br>

---

## Instance Methods  

<a name="print_properties"></a>
```lua
lootPool_OLD:print_properties() -> nil  
```

Prints the loot pool's properties.  

**Parameters**  
None

<br><br>

<a name="add_item"></a>
```lua
lootPool_OLD:add_item(item) -> nil  
```

Adds an item to the loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`item` | Item | The item to add.

<br><br>

<a name="remove_item"></a>
```lua
lootPool_OLD:remove_item(item) -> nil  
```

Removes an item from the loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`item` | Item | The item to remove.

<br><br>

<a name="add_equipment"></a>
```lua
lootPool_OLD:add_equipment(equip) -> nil  
```

Adds an equipment to the loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`equip` | Equipment | The equipment to add.

<br><br>

<a name="remove_equipment"></a>
```lua
lootPool_OLD:remove_equipment(equip) -> nil  
```

Removes an equipment from the loot pool.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`equip` | Equipment | The equipment to remove.

<br><br>

<a name="roll"></a>
```lua
lootPool_OLD:roll([required_loot_tags], [disallowed_loot_tags]) -> Item, number  
```

Rolls for a random item from the loot pool, taking  
into account allowed and disallowed loot tags.  
  
Returns the chosen Item and the `object_index` of its drop.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[required_loot_tags]` | number or table | *Optional.* A bit sum of flags; the chosen item must have at least one. <br>Alternatively, table containing multiple flags can be provided. <br>`0` by default.
`[disallowed_loot_tags]` | number or table | *Optional.* A bit sum of flags; the chosen item must not have any of these. <br>Alternatively, table containing multiple flags can be provided. <br>`0` by default.