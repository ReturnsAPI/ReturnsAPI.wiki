* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#static-methods)  
  * [`ModOptions.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#new)  
  * [`ModOptions.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#find)  
  * [`ModOptions.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#remove)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#instance-methods)  
  * [`modOptions:add_button`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_button)  
  * [`modOptions:add_checkbox`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_checkbox)  
  * [`modOptions:add_dropdown`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_dropdown)  
  * [`modOptions:add_keybind`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_keybind)  
  * [`modOptions:find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#find)  
  * [`modOptions:find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#find_all)  
  * [`modOptions:remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#remove)  
  * [`modOptions:remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#remove_all)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace of the ModOptions.  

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
modOptions:add_button(identifier) -> ModOptionsButton  
```

Adds a [button](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsButton) to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.

<br><br>

<a name="add_checkbox"></a>
```lua
modOptions:add_checkbox(identifier) -> ModOptionsCheckbox  
```

Adds a [checkbox](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsCheckbox) to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.

<br><br>

<a name="add_dropdown"></a>
```lua
modOptions:add_dropdown(identifier) -> ModOptionsDropdown  
```

Adds a [dropdown](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsDropdown) to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.

<br><br>

<a name="add_keybind"></a>
```lua
modOptions:add_keybind(identifier, [default], [default_gamepad]) -> ModOptionsKeybind  
```

**This has been removed for now.**  
  
Adds a [keybind](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsKeybind) to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.
`[default]` | number | *Optional.* The [keycode](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/Keyboard_Input.htm) of the default bind. <br>If not provided, will be unbinded by default.
`[default_gamepad]` | number | *Optional.* The [input code](https://manual.gamemaker.io/beta/en/GameMaker_Language/GML_Reference/Game_Input/GamePad_Input/Gamepad_Input.htm) of the default bind. <br>If not provided, will be unbinded by default.

<br><br>

<a name="find"></a>
```lua
modOptions:find(identifier) -> ModOptions<Element> or nil  
```

Returns the element with the specified identifier if it exists.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | 

<br><br>

<a name="find_all"></a>
```lua
modOptions:find_all() -> table  
```

Returns a table of all elements belonging  
to the ModOptions in display order.  

**Parameters**  
None

<br><br>

<a name="remove"></a>
```lua
modOptions:remove(identifier) -> ModOptions<Element> or nil  
```

Removes and returns the element with the specified  
identifier from the ModOptions if it exists.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | 

<br><br>

<a name="remove_all"></a>
```lua
modOptions:remove_all() -> nil  
```

Removes all elements from the ModOptions.  

**Parameters**  
None