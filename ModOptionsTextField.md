* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsTextField#properties)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsTextField#instance-methods)  
  * [`modOptionsTextField:add_getter`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsTextField#add_getter)  
  * [`modOptionsTextField:add_setter`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsTextField#add_setter)  
  * [`modOptionsTextField:add_choice`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsTextField#add_choice)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace of the ModOptions the element is in.  
`identifier` | string | *Read-only.* The identifier of the element.  
`max_length` | number | *Read-only.* The maximum number of characters allowed in the text field (default 250).  
`numeric_only` | bool | *Disabled* *Read-only.* Whether the text field only accepts numeric input (false by default).  

<br><br>

---

## Instance Methods  

<a name="add_getter"></a>
```lua
modOptionsTextField:add_getter(...) -> nil  
```

Add a function(s) that is called by the game to  
load the default choice when opening the options menu.  
The function **should return a number value between `0` and `number of choices - 1`.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | function(s) | A variable amount of functions to call. <br>Alternatively, a table may be provided.

<br><br>

<a name="add_setter"></a>
```lua
modOptionsTextField:add_setter(...) -> nil  
```

Add a function(s) to call when a choice is toggled.  
The parameters for it are `value` (bool).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | function(s) | A variable amount of functions to call. <br>Alternatively, a table may be provided.

<br><br>

<a name="add_choice"></a>
```lua
modOptionsTextField:add_choice(...) -> nil  
```

Add a choice(s) to the Field.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | string | A variable amount of localization tokens for each choice. <br>Alternatively, a table may be provided.