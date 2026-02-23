* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#enums)  
  * [`Buff.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#static-methods)  
  * [`Buff.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#new)  
  * [`Buff.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#find)  
  * [`Buff.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#find_all)  
  * [`Buff.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#instance-methods)  
  * [`buff:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#print)  
  * [`buff:get_holding_actors`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#get_holding_actors)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Buff.Property = {
    NAMESPACE                 = 0  
    IDENTIFIER                = 1  
    SHOW_ICON                 = 2  
    ICON_SPRITE               = 3  
    ICON_SUBIMAGE             = 4  
    ICON_FRAME_SPEED          = 5  
    ICON_STACK_SUBIMAGE       = 6  
    DRAW_STACK_NUMBER         = 7  
    STACK_NUMBER_COL          = 8  
    MAX_STACK                 = 9  
    ON_APPLY                  = 10  
    ON_REMOVE                 = 11  
    ON_STEP                   = 12  
    IS_TIMED                  = 13  
    IS_DEBUFF                 = 14  
    CLIENT_HANDLES_REMOVAL    = 15  
    EFFECT_DISPLAY            = 16  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The buff ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the buff is in.  
`identifier` | string | The identifier for the buff within the namespace.  
`show_icon` | bool | `true` if the icon should be shown. <br>`true` by default.  
`icon_sprite` | sprite |  
`icon_subimage` | number |  
`icon_frame_speed` | number |  
`icon_stack_subimage` | bool |  
`draw_stack_number` | bool | `true` if the buff stack count should be displayed beside the icon. <br>`false` by default.  
`stack_number_col` | Array | An array of colors to use for the drawn stack count. <br>`Array.new(1, Color.WHITE)` by default.  
`max_stack` | number | The maximum number of stacks. <br>`1` by default.  
`on_apply` | number | The ID of the callback that runs when the buff is applied. <br>The callback function should have the argument `actor`.  
`on_remove` | number | The ID of the callback that runs when the buff is *fully* removed. <br>The callback function should have the argument `actor`.  
`on_step` | number | The ID of the callback that runs every frame while having the buff. <br>The callback function should have the argument `actor`.  
`is_timed` | bool | <br>`true` by default.  
`is_debuff` | bool | `true` if the buff is considered a debuff. <br>`true` by default.  
`client_handles_removal` | bool | <br>`false` by default.  
`effect_display` | EffectDisplay |  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Buff.new(identifier) -> Buff  
```

Creates a new buff with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the buff.

<br><br>

<a name="find"></a>
```lua
Buff.find(identifier, [namespace]) -> Buff or nil  
```

Searches for the specified buff and returns it.  
  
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
Buff.find_all(filter, [property]) -> table  
```

Returns a table of buffs matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Buff.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buff#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Buff.wrap(id) -> Buff  
```

Returns an Buff wrapper containing the provided buff ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The buff ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
buff:print() -> nil  
```

Prints the buff's properties.  

**Parameters**  
None

<br><br>

<a name="get_holding_actors"></a>
```lua
buff:get_holding_actors() -> table  
```

Returns a table of all actors that currently hold at least 1 stack of the buff.  

**Parameters**  
None