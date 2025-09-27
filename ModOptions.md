* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#static-methods)  
  * [`ModOptions.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#new)  
  * [`ModOptions.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#find)  
  * [`ModOptions.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#remove)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#instance-methods)  
  * [`modOptions:add_button`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_button)  
  * [`modOptions:add_checkbox`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_checkbox)  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
ModOptions.new() -> ModOptions  
```

Creates a new ModOptions for your mod if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
None

<br><br>

<a name="find"></a>
```lua
ModOptions.find(namespace) -> ModOptions or nil  
```

Returns the ModOptions belonging to the specified namespace if it exists.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`namespace` | string | 

<br><br>

<a name="remove"></a>
```lua
ModOptions.remove() -> nil  
```

Removes the ModOptions for your mod.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None

<br><br>

---

## Instance Methods  

<a name="add_button"></a>
```lua
modOptions:add_button(identifier, [...]) -> nil  
```

Adds a button to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.
`[...]` | function | *Optional.* A variable amount of functions to call when the button is pressed.

<br><br>

<a name="add_checkbox"></a>
```lua
modOptions:add_checkbox(identifier, [get], [set]) -> nil  
```

Adds a checkbox to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.
`[get]` | function | *Optional.* Called to load default value when opening the options menu. <br>**Should return a bool value.**
`[set]` | function | *Optional.* The function to call when the checkbox is toggled. <br>The parameter for it is `value` (bool).