* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#enums)  
  * [`InteractableCard.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#static-methods)  
  * [`InteractableCard.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#new)  
  * [`InteractableCard.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#find)  
  * [`InteractableCard.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#find_all)  
  * [`InteractableCard.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#instance-methods)  
  * [`interactableCard:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#print)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
InteractableCard.Property = {
    NAMESPACE                        = 0  
    IDENTIFIER                       = 1  
    SPAWN_COST                       = 2  
    SPAWN_WEIGHT                     = 3  
    OBJECT_ID                        = 4  
    REQUIRED_TILE_SPACE              = 5  
    SPAWN_WITH_SACRIFICE             = 6  
    IS_NEW_INTERACTABLE              = 7  
    DEFAULT_SPAWN_RARITY_OVERRIDE    = 8  
    DECREASE_WEIGHT_ON_SPAWN         = 9  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The interactable card ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the interactable card is in.  
`identifier` | string | The identifier for the interactable card within the namespace.  
`spawn_cost` | number |  
`spawn_weight` | number |  
`object_id` | number |  
`required_tile_space` | number |  
`spawn_with_sacrifice` | bool |  
`is_new_interactable` | bool |  
`default_spawn_rarity_override` | |  
`decrease_weight_on_spawn` | bool |  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
InteractableCard.new(identifier) -> InteractableCard  
```

Creates a new card with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the card.

<br><br>

<a name="find"></a>
```lua
InteractableCard.find(identifier, [namespace]) -> InteractableCard or nil  
```

Searches for the specified interactable card and returns it.  
  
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
InteractableCard.find_all(filter, [property]) -> table  
```

Returns a table of interactable cards matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`InteractableCard.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/InteractableCard#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
InteractableCard.wrap(id) -> InteractableCard  
```

Returns an InteractableCard wrapper containing the provided interactable card ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The interactable card ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
interactableCard:print() -> nil  
```

Prints the interactable card's properties.  

**Parameters**  
None