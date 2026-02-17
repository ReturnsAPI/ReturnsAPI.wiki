* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#enums)  
  * [`Artifact.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#static-methods)  
  * [`Artifact.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#new)  
  * [`Artifact.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#find)  
  * [`Artifact.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#find_all)  
  * [`Artifact.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#instance-methods)  
  * [`artifact:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#print)  
  * [`artifact:get_achievement`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#get_achievement)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Artifact.Property = {
    NAMESPACE            = 0  
    IDENTIFIER           = 1  
    TOKEN_NAME           = 2  
    TOKEN_PICKUP_NAME    = 3  
    TOKEN_DESCRIPTION    = 4  
    SPRITE_LOADOUT_ID    = 5  
    SPRITE_PICKUP_ID     = 6  
    ON_SET_ACTIVE        = 7  
    ACTIVE               = 8  
    ACHIEVEMENT_ID       = 9  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The artifact ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the artifact is in.  
`identifier` | string | The identifier for the artifact within the namespace.  
`token_name` | string | The localization token for the artifact's name.  
`token_pickup_name` | string |  
`token_description` | string |  
`sprite_loadout_id` | sprite |  
`sprite_pickup_id` | sprite |  
`on_set_active` | number | The ID of the callback that runs when entering *and* exiting a run with the artifact enabled. <br>The callback function should have the argument `active` (`true` when entering and `false` when exiting).  
`active` | bool | `true` while in a run with the artifact enabled.  
`achievement_id` | number | The achievement ID of the artifact. <br>If *not* `-1`, the artifact will be locked until the achievement is unlocked.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Artifact.new(identifier) -> Artifact  
```

Creates a new artifact with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the artifact.

<br><br>

<a name="find"></a>
```lua
Artifact.find(identifier, [namespace]) -> Artifact or nil  
```

Searches for the specified artifact and returns it.  
  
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
Artifact.find_all(filter, [property]) -> table  
```

Returns a table of artifacts matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Artifact.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Artifact#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Artifact.wrap(id) -> Artifact  
```

Returns an Artifact wrapper containing the provided artifact ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The artifact ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
artifact:print() -> nil  
```

Prints the artifact's properties.  

**Parameters**  
None

<br><br>

<a name="get_achievement"></a>
```lua
artifact:get_achievement() -> Achievement  
```

Returns the associated [Achievement](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement) if it exists,  
or an invalid Achievement if it does not.  

**Parameters**  
None