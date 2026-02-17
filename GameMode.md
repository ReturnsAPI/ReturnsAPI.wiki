* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#enums)  
  * [`GameMode.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#static-methods)  
  * [`GameMode.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#find)  
  * [`GameMode.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#find_all)  
  * [`GameMode.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#instance-methods)  
  * [`gameMode:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#print)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
GameMode.Property = {
    NAMESPACE                     = 0  
    IDENTIFIER                    = 1  
    COUNT_NORMAL_UNLOCKS          = 2  
    COUNT_TOWARDS_GAMES_PLAYED    = 3  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The game mode ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the game mode is in.  
`identifier` | string | The identifier for the game mode within the namespace.  
`count_normal_unlocks` | |  
`count_towards_games_played` | |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
GameMode.find(identifier, [namespace]) -> GameMode or nil  
```

Searches for the specified game mode and returns it.  
  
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
GameMode.find_all(filter, [property]) -> table  
```

Returns a table of game modes matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`GameMode.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GameMode#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
GameMode.wrap(id) -> GameMode  
```

Returns an GameMode wrapper containing the provided game mode ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The game mode ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
gameMode:print() -> nil  
```

Prints the game mode's properties.  

**Parameters**  
None