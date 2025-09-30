* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#enums)  
  * [`Achievement.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#Property)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#static-methods)  
  * [`Achievement.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#find)  
  * [`Achievement.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#find_all)  
  * [`Achievement.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#instance-methods)  
  * [`achievement:print_properties`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#print_properties)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
Achievement.Property = {
    NAMESPACE                = 0  
    IDENTIFIER               = 1  
    TOKEN_NAME               = 2  
    TOKEN_DESC               = 3  
    TOKEN_DESC2              = 4  
    TOKEN_UNLOCK_NAME        = 5  
    UNLOCK_KIND              = 6  
    UNLOCK_ID                = 7  
    SPRITE_ID                = 8  
    SPRITE_SUBIMAGE          = 9  
    SPRITE_SCALE             = 10  
    SPRITE_SCALE_INGAME      = 11  
    IS_HIDDEN                = 12  
    IS_TRIAL                 = 13  
    IS_SERVER_AUTHORATIVE    = 14  
    MILESTONE_ALT_UNLOCK     = 15  
    MILESTONE_SURVIVOR       = 16  
    PROGRESS                 = 17  
    UNLOCKED                 = 18  
    PARENT_ID                = 19  
    PROGRESS_NEEDED          = 20  
    DEATH_RESET              = 21  
    GROUP                    = 22  
    ON_COMPLETED             = 23  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The achievement ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
  
<br>  
  
Property | Type | Description  
| - | - | -  
`namespace` | string | The namespace the achievement is in.  
`identifier` | string | The identifier for the achievement within the namespace.  
`token_name` | string |  
`token_desc` | string |  
`token_desc2` | string |  
`token_unlock_name` | string |  
`unlock_kind` | |  
`unlock_id` | number |  
`sprite_id` | number |  
`sprite_subimage` | number |  
`sprite_scale` | number |  
`sprite_scale_ingame` | number |  
`is_hidden` | bool |  
`is_trial` | bool |  
`is_server_authorative` | bool |  
`milestone_alt_unlock` | |  
`milestone_survivor` | |  
`progress` | number |  
`unlocked` | |  
`parent_id` | number |  
`progress_needed` | |  
`death_reset` | |  
`group` | number |  
`on_completed` | |  

<br><br>

---

## Static Methods  

<a name="find"></a>
```lua
Achievement.find(identifier, [namespace]) -> Achievement or nil  
```

Searches for the specified achievement and returns it.  
If no namespace is provided, searches in your mod's namespace first, and "ror" second.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier to search for.
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="find_all"></a>
```lua
Achievement.find_all(filter, [property]) -> table  
```

Returns a table of achievements matching the specified filter and property.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`Achievement.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Achievement#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
Achievement.wrap(id) -> Achievement  
```

Returns an Achievement wrapper containing the provided achievement ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The achievement ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print_properties"></a>
```lua
achievement:print_properties() -> nil  
```

Prints the achievement's properties.  

**Parameters**  
None