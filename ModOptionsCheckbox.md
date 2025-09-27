* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsCheckbox#instance-methods)  
  * [`modOptionsCheckbox:add_getter`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsCheckbox#add_getter)  
  * [`modOptionsCheckbox:add_setter`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsCheckbox#add_setter)  

<br><br>

---

## Instance Methods  

<a name="add_getter"></a>
```lua
modOptionsCheckbox:add_getter(...) -> nil  
```

Add a function(s) that is called by the game to  
load the default value when opening the options menu.  
The function **should return a bool value.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | function(s) | A variable amount of functions to call. <br>Alternatively, a table may be provided.

<br><br>

<a name="add_setter"></a>
```lua
modOptionsCheckbox:add_setter(...) -> nil  
```

Add a function(s) to call when the checkbox is toggled.  
The function **should return a bool value.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | function(s) | A variable amount of functions to call. <br>Alternatively, a table may be provided.