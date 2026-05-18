* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsSlider#enums)  
  * [`ModOptionsSlider.DisplayType`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsSlider#DisplayType)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsSlider#properties)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsSlider#instance-methods)  
  * [`modOptionsSlider:add_getter`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsSlider#add_getter)  
  * [`modOptionsSlider:add_setter`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsSlider#add_setter)  

<br><br>

---

## Enums  

<a name="DisplayType"></a>
```lua
ModOptionsSlider.DisplayType = {
    NONE          = 0  
    PERCENTAGE    = 1  
    MULTIPLIER    = 2  
    RAW           = 3  
    QUALITY       = 4  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace of the ModOptions the element is in.  
`identifier` | string | *Read-only.* The identifier of the element.  
`display_type` | number | *Read-only.* The display_type of the slider (percentage by default).  
`value_min` | number | *Read-Only.* The minimum value of the slider (0 by default).  
`value_max` | number | *Read-Only.* The maximum value of the slider (1 by default).  
`value_int` | bool | *Read-Only.* Whether the value is limited to integers (false by default).  

<br><br>

---

## Instance Methods  

<a name="add_getter"></a>
```lua
modOptionsSlider:add_getter(...) -> nil  
```

Add a function(s) that is called by the game to  
load the default value when opening the options menu.  
The function **should return a number between the min_value and max_value, as well as respecting the value_int boolean**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | function(s) | A variable amount of functions to call. <br>Alternatively, a table may be provided.

<br><br>

<a name="add_setter"></a>
```lua
modOptionsSlider:add_setter(...) -> nil  
```

Add a function(s) to call when the slider value is changed.  
The parameters for it are `value` (bool).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | function(s) | A variable amount of functions to call. <br>Alternatively, a table may be provided.