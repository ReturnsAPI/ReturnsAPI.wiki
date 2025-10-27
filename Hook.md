Allows for calling a function before/after a game function.  
  
**Script hook callback arguments**  
Argument | Type | Description  
| - | - | -  
`self` | Instance, Struct, or nil | The calling instance.  
`other` | Instance, Struct, or nil | The "other" instance.  
`result` | | The post-hook return value (`nil` for pre-hooks). <br>Get/set using `result.value`. <br>Can only be set in post-hooks.  
`args` | table | The called game function's arguments. <br>Get/set using `args[i].value`. <br>Can only be set in pre-hooks.  
  
**Object hook callback arguments**  
Argument | Type | Description  
| - | - | -  
`self` | Instance, Struct, or nil | The calling instance.  
`other` | Instance, Struct, or nil | The "other" instance.  
  
In a pre-hook, returning `false` will prevent normal execution of the game function (post-hooks will still run).  
  
<br><br>

---

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#static-methods)  
  * [`Hook.add_pre`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#add_pre)  
  * [`Hook.add_post`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#add_post)  
  * [`Hook.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#remove_all)  
  * [`Hook.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#instance-methods)  
  * [`hook:remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#remove)  
  * [`hook:is_enabled`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#is_enabled)  
  * [`hook:toggle`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Hook#toggle)  

<br><br>

---

## Static Methods  

<a name="add_pre"></a>
```lua
Hook.add_pre(script, fn) -> Hook  
Hook.add_pre(script, priority, fn) -> Hook  
```

Registers a function under a game function pre-hook  
Returns a Hook wrapper of the unique ID of the registered function.  
  
**Priority Convention**  
To allow for a decent amount of space between priorities,  
use the enum values in [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority).  
If you need to be more specific than that, try to keep a distance of at least `100`.  
  
*Technical:* Uses `gm.pre_script_hook` (script) or `gm.pre_code_execute` (object) internally, passing auto-wrapped values.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`script` | number or string | The game function to hook. <br>(E.g., `gm.constants.instance_number`, `"gml_Object_oOptionsMenu_Create_0"`, etc.)
`fn` | function | The function to register. <br>The parameters for it are `self, other, result, args` for script hooks, <br>and `self, other` for object hooks.

Parameter | Type | Description
| - | - | -
`script` | number or string | The game function to hook. <br>(E.g., `gm.constants.instance_number`, `"gml_Object_oOptionsMenu_Create_0"`, etc.)
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register. <br>The parameters for it are `self, other, result, args` for script hooks, <br>and `self, other` for object hooks.

<br><br>

<a name="add_post"></a>
```lua
Hook.add_post(script, fn) -> Hook  
Hook.add_post(script, priority, fn) -> Hook  
```

Registers a function under a game function post-hook  
Returns a Hook wrapper of the unique ID of the registered function.  
  
**Priority Convention**  
To allow for a decent amount of space between priorities,  
use the enum values in [`Callback.Priority`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Callback#Priority).  
If you need to be more specific than that, try to keep a distance of at least `100`.  
  
*Technical:* Uses `gm.post_script_hook` (script) or `gm.post_code_execute` (object) internally, passing auto-wrapped values.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`script` | number or string | The game function to hook. <br>(E.g., `gm.constants.instance_number`, `"gml_Object_oOptionsMenu_Create_0"`, etc.)
`fn` | function | The function to register. <br>The parameters for it are `self, other, result, args` for script hooks, <br>and `self, other` for object hooks.

Parameter | Type | Description
| - | - | -
`script` | number or string | The game function to hook. <br>(E.g., `gm.constants.instance_number`, `"gml_Object_oOptionsMenu_Create_0"`, etc.)
`priority` | number | The priority of the function. <br>Higher values run before lower ones; can be negative. <br>`Callback.Priority.NORMAL` (`0`) by default.
`fn` | function | The function to register. <br>The parameters for it are `self, other, result, args` for script hooks, <br>and `self, other` for object hooks.

<br><br>

<a name="remove_all"></a>
```lua
Hook.remove_all() -> nil  
```

Removes all registered hook functions from your namespace.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None

<br><br>

<a name="wrap"></a>
```lua
Hook.wrap(id) -> Hook  
```

Returns a Hook wrapper containing the provided hook function ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The hook function ID to wrap.

<br><br>

---

## Instance Methods  

<a name="remove"></a>
```lua
hook:remove() -> function  
```

Removes and returns the registered hook function.  

**Parameters**  
None

<br><br>

<a name="is_enabled"></a>
```lua
hook:is_enabled() -> bool  
```

Returns `true` if the hook function is enabled.  

**Parameters**  
None

<br><br>

<a name="toggle"></a>
```lua
hook:toggle(bool) -> nil  
```

Toggles the enabled status of the registered hook function.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`bool` | bool | `true` - Enable function <br>`false` - Disable function