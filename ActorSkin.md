This class is here for completeness.  
Skin adding should be done through [`survivor:add_skin`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Survivor#add_skin).  
  
<br><br>

---

* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#enums)  
  * [`ActorSkin.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#static-methods)  
  * [`ActorSkin.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#find)  
  * [`ActorSkin.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#find_all)  
  * [`ActorSkin.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#instance-methods)  
  * [`actorSkin:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#print)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
ActorSkin.Property = {
    NAMESPACE                  = 0  
    IDENTIFIER                 = 1  
    EFFECT_DISPLAY             = 2  
    DRAW_LOADOUT_PREVIEW       = 3  
    GET_SKIN_SPRITE            = 4  
    DRAW_SKINNABLE_INSTANCE    = 5  
    SKIN_TYPE_INDEX            = 6  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The skin ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the skin is in.  
`identifier` | string | The identifier for the skin within the namespace.  
`effect_display` | EffectDisplay |  
`draw_loadout_preview` | |  
`get_skin_sprite` | |  
`draw_skinnable_instance` | |  
`skin_type_index` | number |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
ActorSkin.find(identifier, [namespace]) -> ActorSkin or nil  
```

Searches for the specified skin and returns it.  
  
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
ActorSkin.find_all(filter, [property]) -> table  
```

Returns a table of skins matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`ActorSkin.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
ActorSkin.wrap(id) -> ActorSkin  
```

Returns an ActorSkin wrapper containing the provided skin ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The skin ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
actorSkin:print() -> nil  
```

Prints the skin's properties.  

**Parameters**  
None