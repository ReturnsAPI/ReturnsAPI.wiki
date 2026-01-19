* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#enums)  
  * [`ActorSkin.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#static-methods)  
  * [`ActorSkin.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#new)  
  * [`ActorSkin.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#find)  
  * [`ActorSkin.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#find_all)  
  * [`actorSkin:add_from_palette`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#add_from_palette)  
  * [`ActorSkin.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#instance-methods)  
  * [`actorSkin:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#print_properties)  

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

<a name="new"></a>
```lua
ActorSkin.new(identifier) -> ActorSkin  
```

Creates a new skin with the given identifier if it does not already exist,  
or returns the existing one if it does.  
  
This should generally not be called; use [`add_from_palette`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#add_from_palette) instead.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the skin.

<br><br>

<a name="find"></a>
```lua
ActorSkin.find(identifier, [namespace]) -> ActorSkin or nil  
```

Searches for the specified skin and returns it.  
If no namespace is provided, searches in your mod's namespace first, and "ror" second.  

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
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`ActorSkin.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkin#Property) by default.

<br><br>

<a name="add_from_palette"></a>
```lua
actorSkin:add_from_palette(survivor, identifiers, palette, [palette_portrait], [palette_loadout]) -> table  
```

Adds new skins from a palette sprite.  
Returns a table of ActorSkins.  
  
If adding skins to a survivor without an existing `palette` (i.e., in the  
case of new survivors), the first column should be the original colors.  
  
WIP  

**Parameters**  
Parameter | Type | Description
| - | - | -
`survivor` | Survivor | The survivor to add skins to.
`identifiers` | table | A table of string identifiers for the skins (in order).
`palette` | sprite | A sprite containing palette data for in-game sprites. <br>Each new skin should be in a single column, and the <br> width of the sprite is the amount of new skins to add.
`[palette_portrait]` | sprite | *Optional.* A sprite containing palette data for the mini portrait. <br>Uses `palette` by default.
`[palette_loadout]` | sprite | *Optional.* A sprite containing palette data for the select animation. <br>Uses `palette` by default.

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

<a name="print_properties"></a>
```lua
actorSkin:print_properties() -> nil  
```

Prints the skin's properties.  

**Parameters**  
None