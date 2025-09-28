* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier_OLD#constants)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier_OLD#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier_OLD#static-methods)  
  * [`ItemTier_OLD.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier_OLD#new)  
  * [`ItemTier_OLD.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier_OLD#find)  
  * [`ItemTier_OLD.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier_OLD#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier_OLD#instance-methods)  
  * [`itemTier_OLD:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier_OLD#print_properties)  

<br><br>

---

## Constants  

```lua
ItemTier_OLD.COMMON       = 0  
ItemTier_OLD.UNCOMMON     = 1  
ItemTier_OLD.RARE         = 2  
ItemTier_OLD.EQUIPMENT    = 3  
ItemTier_OLD.BOSS         = 4  
ItemTier_OLD.SPECIAL      = 5  
ItemTier_OLD.FOOD         = 6  
ItemTier_OLD.NOTIER       = 7  
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The ID of the item tier.  
`RAPI` | string | *Read-only.* The wrapper name.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
ItemTier_OLD.new(identifier) -> ItemTier  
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
ItemTier_OLD.find(identifier, [namespace]) -> ItemTier or nil  
```

Searches for the specified item tier and returns it.  
If no namespace is provided, searches in your mod's namespace first, and vanilla tiers second.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier to search for.
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="wrap"></a>
```lua
ItemTier_OLD.wrap(tier) -> ItemTier  
```

Returns an ItemTier wrapper containing the provided item tier.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`tier` | number | The item tier to wrap.

<br><br>

---

## Instance Methods  

<a name="print_properties"></a>
```lua
itemTier_OLD:print_properties() -> nil  
```

Prints the item tier's properties.  

**Parameters**  
None