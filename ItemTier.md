* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#constants)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#static-methods)  
  * [`ItemTier.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#new)  
  * [`ItemTier.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#find)  
  * [`ItemTier.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#find_all)  
  * [`ItemTier.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#instance-methods)  
  * [`itemTier:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#print)  
  * [`itemTier:set_head_shape`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier#set_head_shape)  

<br><br>

---

## Constants  

```lua
ItemTier.COMMON       = 0  
ItemTier.UNCOMMON     = 1  
ItemTier.RARE         = 2  
ItemTier.EQUIPMENT    = 3  
ItemTier.BOSS         = 4  
ItemTier.SPECIAL      = 5  
ItemTier.FOOD         = 6  
ItemTier.NOTIER       = 7  
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the item tier.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the item tier is in.  
`identifier` | string | The identifier for the item tier within the namespace.  
`fair_item_value` | number | <br>`0` by default.  
`text_color` | string | The text formatting color code. <br>`"w"` by default.  
`spawn_sound` | sound | The sound played when an item pickup is spawned. <br>`wItemDrop_White` by default.  
`pickup_color` | color | The color used for the pickup head shape and trail. <br>`Color.WHITE` by default.  
`pickup_color_bright` | color | The color used for the outer ring of the center of the pickup head. <br>`Color.WHITE` by default.  
`pickup_particle_type` | Particle | The particle that is emitted while the item pickup is traveling. <br>Particle should be white; it is blended with `pickup_color`. <br>`-1` by default.  
`pickup_head_shape` | Array | An array of points; each point has the format `[angle, dist_from_center]`. <br>E.g., `[[0, 11], [120, 11], [240, 11]\]` makes a triangle with each point being 11px from the center. <br>`nil` by default.  
`ignore_fair` | bool | <br>`false` by default.  
`item_pool_for_reroll` | number | The ID of the associated item loot pool. <br>`-1` (none) by default.  
`equipment_pool_for_reroll` | number | The ID of the associated equipment loot pool. <br>`-1` (none) by default.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
ItemTier.new(identifier) -> ItemTier  
```

Creates a new item tier with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the item tier.

<br><br>

<a name="find"></a>
```lua
ItemTier.find(identifier, [namespace]) -> ItemTier or nil  
```

Searches for the specified item tier and returns it.  
  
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
ItemTier.find_all([namespace]) -> table  
```

Returns a table of all item tiers in the specified namespace.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[namespace]` | string | *Optional.* The namespace to check.

<br><br>

<a name="wrap"></a>
```lua
ItemTier.wrap(tier) -> ItemTier  
```

Returns an ItemTier wrapper containing the provided item tier.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`tier` | number | The item tier to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
itemTier:print() -> nil  
```

Prints the item tier's properties.  

**Parameters**  
None

<br><br>

<a name="set_head_shape"></a>
```lua
itemTier:set_head_shape(points) -> nil  
```

Sets the item drop head shape.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`points` | table | A table of points; each point has the format `{angle, dist_from_center}`. <br>E.g., `{{0, 11}, {120, 11}, {240, 11}}` makes a triangle with each point being 11px from the center.