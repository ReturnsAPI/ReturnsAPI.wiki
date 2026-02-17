* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#enums)  
  * [`EnvironmentLog.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#static-methods)  
  * [`EnvironmentLog.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#new)  
  * [`EnvironmentLog.new_from_stage`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#new_from_stage)  
  * [`EnvironmentLog.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#find)  
  * [`EnvironmentLog.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#find_all)  
  * [`EnvironmentLog.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#instance-methods)  
  * [`environmentLog:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#print)  
  * [`environmentLog:set_initial_camera_position`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#set_initial_camera_position)  
  * [`environmentLog:set_hidden`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#set_hidden)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
EnvironmentLog.Property = {
    NAMESPACE                 = 0  
    IDENTIFIER                = 1  
    TOKEN_NAME                = 2  
    TOKEN_STORY               = 3  
    STAGE_ID                  = 4  
    DISPLAY_ROOM_IDS          = 5  
    INITIAL_CAM_X_1080        = 6  
    INITIAL_CAM_Y_1080        = 7  
    INITIAL_CAM_X_720         = 8  
    INITIAL_CAM_Y_720         = 9  
    INITIAL_CAM_ALT_X_1080    = 10  
    INITIAL_CAM_ALT_Y_1080    = 11  
    INITIAL_CAM_ALT_X_720     = 12  
    INITIAL_CAM_ALT_Y_720     = 13  
    IS_SECRET                 = 14  
    SPR_ICON                  = 15  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The item log ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the log is in.  
`identifier` | string | The identifier for the log within the namespace.  
`token_name` | string | The localization token for the log's name.  
`token_story` | string | The localization token for the log's story.  
`stage_id` | number | The ID of the stage that the log belongs to.  
`display_room_ids` | Array |  
`initial_cam_x_1080` | number |  
`initial_cam_y_1080` | number |  
`initial_cam_x_720` | number |  
`initial_cam_y_720` | number |  
`initial_cam_alt_x_1080` | number |  
`initial_cam_alt_y_1080` | number |  
`initial_cam_alt_x_720` | number |  
`initial_cam_alt_y_720` | number |  
`is_secret` | bool | If `true`, the log will be hidden in Logbook until acquired.  
`spr_icon` | sprite | The sprite used for the small icon in Logbook (163px x 68px).  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
EnvironmentLog.new(identifier) -> EnvironmentLog  
```

Creates a new environment log with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the environment log.

<br><br>

<a name="new_from_stage"></a>
```lua
EnvironmentLog.new_from_stage(stage) -> EnvironmentLog  
```

Creates a new environment log using a stage as a base,  
automatically populating the log's properties and  
setting the stage's `log_id` property.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`stage` | Stage | The stage to use as a base.

<br><br>

<a name="find"></a>
```lua
EnvironmentLog.find(identifier, [namespace]) -> EnvironmentLog or nil  
```

Searches for the specified environment log and returns it.  
  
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
EnvironmentLog.find_all(filter, [property]) -> table  
```

Returns a table of environment logs matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`EnvironmentLog.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/EnvironmentLog#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
EnvironmentLog.wrap(id) -> EnvironmentLog  
```

Returns an EnvironmentLog wrapper containing the provided environment log ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The environment log ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
environmentLog:print() -> nil  
```

Prints the environment log's properties.  

**Parameters**  
None

<br><br>

<a name="set_initial_camera_position"></a>
```lua
environmentLog:set_initial_camera_position(x, y) -> nil  
```

Sets the initial position of the freecam view in the Logbook.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The initial x position.
`y` | number | The initial y position.

<br><br>

<a name="set_hidden"></a>
```lua
environmentLog:set_hidden(bool) -> nil  
```

Sets whether or not the log is hidden in Logbook until acquired.  
  
*Technical:* Toggles `is_secret` and moves the log position.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`bool` | bool | `true` - The log is hidden until acquired. <br>`false` - The log is not hidden.