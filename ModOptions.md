Each ModOptions has it's own header, but you can create subheaders by naming your field `mysubheader.option`.  
This will automatically create a `mysubheader.header` element and put the option under it.  
Using more dots lets you create subsubheaders.  
  
Here is an example of what this looks like in the language file  
  
```lua  
test = {  
header = "TEST",  
mysubheader = {  
    header = "SUBHEADER",  
    ["header.desc"] = "sub description",  
    mysubsubheader = {  
        header = "SUBSUBHEADER",  
        ["header.desc"] = "sub sub description"  
    }  
}  
```  
  
--]]  
  
ModOptions = new_class()  
  
run_once(function()  
__mod_options_headers = {}  
end)  
  
  
  
-- ========== Properties ==========  
  
--@section Properties  
  
@mlstart  
**Wrapper**  
Property | Type | Description  
| - | - | -  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace of the ModOptions.  
  
<br><br>

---

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#static-methods)  
  * [`ModOptions.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#new)  
  * [`ModOptions.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#find)  
  * [`ModOptions.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#remove)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#instance-methods)  
  * [`modOptions:add_button`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_button)  
  * [`modOptions:add_checkbox`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_checkbox)  
  * [`modOptions:add_dropdown`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_dropdown)  
  * [`modOptions:add_slider`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_slider)  
  * [`modOptions:add_keybind`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_keybind)  
  * [`modOptions:add_textfield`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#add_textfield)  
  * [`modOptions:find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#find)  
  * [`modOptions:find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#find_all)  
  * [`modOptions:remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#remove)  
  * [`modOptions:remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptions#remove_all)  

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

<a name="add_slider"></a>
```lua
modOptions:add_slider(identifier, [display_type], [value_min], [value_max], [value_int]) -> ModOptionsSlider  
```

Adds a [slider](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsSlider) to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.
`[display_type]` | number | *Optional.* The display_type of the slider (percentage by default).
`[value_min]` | number | *Optional.* The minimum value of the slider (0 by default).
`[value_max]` | number | *Optional.* The maximum value of the slider (1 by default).
`[value_int]` | bool | *Optional.* Whether the value is limited to integers (false by default).

<br><br>

<a name="add_keybind"></a>
```lua
modOptions:add_keybind(identifier, default, [default_gamepad]) -> ModOptionsKeybind  
```

Adds a [keybind](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsKeybind) to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.
`default` | number | The [keycode](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/Keyboard_Input.htm) of the default bind. <br>If not provided, will be unbinded by default.
`[default_gamepad]` | number | *Optional.* The [input code](https://manual.gamemaker.io/beta/en/GameMaker_Language/GML_Reference/Game_Input/GamePad_Input/Gamepad_Input.htm) of the default bind. <br>If not provided, will be unbinded by default.

<br><br>

<a name="add_textfield"></a>
```lua
modOptions:add_textfield(identifier, [max_length], [numeric_only]) -> ModOptionsTextField  
```

Adds a [textfield](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsTextField) to the ModOptions.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the element.
`[max_length]` | number | *Optional.* The maximum number of characters allowed in the text field (250 by default).
`[numeric_only]` | bool | *Optional.* *Disabled* Whether the text field only accepts numeric input (false by default).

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