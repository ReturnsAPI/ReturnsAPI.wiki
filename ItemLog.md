* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#enums)  
  * [`ItemLog.Property`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#Property)  
  * [`ItemLog.Group`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#Group)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#static-methods)  
  * [`ItemLog.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#new)  
  * [`ItemLog.new_from_item`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#new_from_item)  
  * [`ItemLog.new_from_equipment`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#new_from_equipment)  
  * [`ItemLog.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#find)  
  * [`ItemLog.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#find_all)  
  * [`ItemLog.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#instance-methods)  
  * [`itemLog:print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#print)  
  * [`itemLog:set_group`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#set_group)  

<br><br>

---

## Enums  

<a name="Property"></a>
```lua
ItemLog.Property = {
    NAMESPACE            = 0  
    IDENTIFIER           = 1  
    TOKEN_NAME           = 2  
    TOKEN_DESCRIPTION    = 3  
    TOKEN_STORY          = 4  
    TOKEN_DATE           = 5  
    TOKEN_DESTINATION    = 6  
    TOKEN_PRIORITY       = 7  
    PICKUP_OBJECT_ID     = 8  
    SPRITE_ID            = 9  
    GROUP                = 10  
    ACHIEVEMENT_ID       = 11  
}
```

<a name="Group"></a>
```lua
ItemLog.Group = {
    COMMON              = 0  
    COMMON_LOCKED       = 1  
    UNCOMMON            = 2  
    UNCOMMON_LOCKED     = 3  
    RARE                = 4  
    RARE_LOCKED         = 5  
    EQUIPMENT           = 6  
    EQUIPMENT_LOCKED    = 7  
    BOSS                = 8  
    BOSS_LOCKED         = 9  
    LAST                = 10000 -- Normally 10, but this is to allow for custom tiers  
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
`token_description` | string | The localization token for the log's description.  
`token_story` | string | The localization token for the log's story.  
`token_date` | string | The localization token for the log's date.  
`token_destination` | string | The localization token for the log's destination.  
`token_priority` | string | The localization token for the log's priority.  
`pickup_object_id` | number | The ID of the item's pickup object.  
`sprite_id` | sprite | The sprite ID of the log.  
`group` | number | The ordering "group" the log is placed in.  
`achievement_id` | number | The achievement ID of the log. <br>If *not* `nil` or `-1`, the log will be locked until the achievement is unlocked.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
ItemLog.new(identifier) -> ItemLog  
```

Creates a new item log with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the item log.

<br><br>

<a name="new_from_item"></a>
```lua
ItemLog.new_from_item(item) -> ItemLog  
```

Creates a new item log using an item as a base,  
automatically populating the log's properties and  
setting the item's `item_log_id` property.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`item` | Item | The item to use as a base.

<br><br>

<a name="new_from_equipment"></a>
```lua
ItemLog.new_from_equipment(equip) -> ItemLog  
```

Creates a new item log using an equipment as a base,  
automatically populating the log's properties and  
setting the equipment's `item_log_id` property.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`equip` | Equipment | The equipment to use as a base.

<br><br>

<a name="find"></a>
```lua
ItemLog.find(identifier, [namespace]) -> ItemLog or nil  
```

Searches for the specified item log and returns it.  
  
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
ItemLog.find_all(filter, [property]) -> table  
```

Returns a table of item logs matching the specified filter and property.  
  
**Note on namespace filter:**  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  
  
**NOTE:** Filtering by a non-namespace property is *very slow*!  
Try not to do that too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`filter` |  | The filter to search by.
`[property]` | number | *Optional.* The property to check. <br>[`ItemLog.Property.NAMESPACE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ItemLog#Property) by default.

<br><br>

<a name="wrap"></a>
```lua
ItemLog.wrap(id) -> ItemLog  
```

Returns an ItemLog wrapper containing the provided item log ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The item log ID to wrap.

<br><br>

---

## Instance Methods  

<a name="print"></a>
```lua
itemLog:print() -> nil  
```

Prints the item log's properties.  

**Parameters**  
None

<br><br>

<a name="set_group"></a>
```lua
itemLog:set_group(group) -> nil  
```

Sets the group of the item log.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`group` | number | The group to set.