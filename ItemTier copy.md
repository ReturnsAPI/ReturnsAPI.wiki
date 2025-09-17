* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier copy#constants)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier copy#static-methods)  
  * [`ItemTier copy.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier copy#new)  
  * [`ItemTier copy.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier copy#find)  
  * [`ItemTier copy.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier copy#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier copy#instance-methods)  
  * [`itemTier copy:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemTier copy#print_properties)  

<br><br>

---

## Constants  

```lua
ItemTier copy.COMMON       = 0  
ItemTier copy.UNCOMMON     = 1  
ItemTier copy.RARE         = 2  
ItemTier copy.EQUIPMENT    = 3  
ItemTier copy.BOSS         = 4  
ItemTier copy.SPECIAL      = 5  
ItemTier copy.FOOD         = 6  
ItemTier copy.NOTIER       = 7  
```

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
ItemTier copy.new(identifier) -> ItemTier  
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
ItemTier copy.find(identifier, [namespace]) -> ItemTier or nil  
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
ItemTier copy.wrap(tier) -> ItemTier  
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
itemTier copy:print_properties() -> nil  
```

Prints the item tier's properties.  

**Parameters**  
None