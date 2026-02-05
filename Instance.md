This class provides get/set functionality for GameMaker instances,  
as well as allowing GM function calls with the instance passed in as `self`/`other` using `:` syntax.  
  
<br><br>

---

* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#constants)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#static-methods)  
  * [`Instance.exists`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#exists)  
  * [`Instance.create`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#create)  
  * [`Instance.destroy`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#destroy-static)  
  * [`Instance.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#find)  
  * [`Instance.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#find_all)  
  * [`Instance.nearest`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#nearest)  
  * [`Instance.count`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#count)  
  * [`Instance.get_data`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#get_data)  
  * [`Instance.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#instance-methods)  
  * [`instance:destroy`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#destroy-instance)  
  * [`instance:get_object`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#get_object)  
  * [`instance:get_object_index`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#get_object_index)  
  * [`instance:is_colliding`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#is_colliding)  
  * [`instance:get_collisions`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#get_collisions)  
  * [`instance:get_collisions_rectangle`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#get_collisions_rectangle)  
  * [`instance:get_collisions_circle`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#get_collisions_circle)  
  * [`instance:has_tag`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#has_tag)  
  * [`instance:print_variables`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#print_variables)  

<br><br>

---

## Constants  

```lua
Instance.INVALID    = Instance_with_value_`nil`_and_id_`-4`  
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value`/`cinstance` | CInstance | *Read-only.* The `sol.CInstance*` of the Instance.  
`RAPI` | string | *Read-only.* The wrapper name.  
`id` | number | *Read-only.* The instance ID of the Instance.  
`attack_info` | AttackInfo | The attack_info struct of *attack instances*. <br>Comes automatically wrapped.  
  
<br>  
  
`Instance`s possess all the builtin [GameMaker instance variables](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/Instance_Variables.htm).  

<br><br>

---

## Static Methods  

<a name="exists"></a>
```lua
Instance.exists(inst) -> bool  
```

Returns `true` if the instance exists, and `false` otherwise.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`inst` | Instance | The instance to check.

<br><br>

<a name="create"></a>
```lua
Instance.create(x, y, object) -> Instance  
```

Creates and returns an instance of the specified object.  
  
Also exists as a [method of Object](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Object#create).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x spawn coordinate.
`y` | number | The y spawn coordinate.
`object` | Object | The object to spawn.

<br><br>

<a name="destroy-static"></a>
```lua
Instance.destroy(inst) -> nil  
```

Destroys the instance.  
  
Also exists as an [instance method](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#destroy-instance).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`inst` | Instance | The instance to destroy.

<br><br>

<a name="find"></a>
```lua
Instance.find(object, n) -> Instance  
```

Returns the first (or *n*-th) instance of the specified object,  
or an [invalid instance](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#constants) if none are found.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`object` | Object | The object to check.
`n` | number | The *n*-th instance, indexed from 1. <br>`1` by default.

<br><br>

<a name="find_all"></a>
```lua
Instance.find_all(object) -> table  
```

Returns a table of all instances of the specified object.  
  
**NOTE:** The execution time scales with the number of  
instances of the object, and can be *very* expensive at high numbers.  
Try not to call this too much.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`object` | Object | The object to check.

<br><br>

<a name="nearest"></a>
```lua
Instance.nearest(x, y, object) -> Instance  
```

Returns the instance of the given object nearest to the specified position,  
or an [invalid instance](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#constants) if none are found.  
  
Works with custom objects too.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x position to check from.
`y` | number | The y position to check from.
`object` | Object | The object to check.

<br><br>

<a name="count"></a>
```lua
Instance.count(object) -> number  
```

Returns the instance count of the specified object.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`object` | Object | The object to check.

<br><br>

<a name="get_data"></a>
```lua
Instance.get_data(instance, [subtable], [namespace]) -> table  
```

Returns a table unique to each instance (will be initially empty) and unique to each mod calling this.  
(e.g., Given the same instance and two mods A and B, A calling `get_data` will return a different table to B calling `get_data`).  
  
This table is useful for storing Lua data (such as tables) in instances, which cannot be done with normal instance variables.  
It is automatically deleted upon the instance's destruction.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`instance` | Instance | The instance to get the table from.
`[subtable]` | string | *Optional.* If specified, returns a different table under the ID `subtable`. <br>Useful for organization and preventing variable name conflicts within a mod itself. <br>This string can be whatever you want.
`[namespace]` | string | *Optional.* If specified, returns another mod's table for the instance.

<br><br>

<a name="wrap"></a>
```lua
Instance.wrap(inst) -> Instance  
```

Returns an Instance wrapper containing the provided instance.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`inst` | CInstance or number | The CInstance or instance ID to wrap.

<br><br>

---

## Instance Methods  

<a name="destroy-instance"></a>
```lua
instance:destroy() -> nil  
```

Destroys the instance.  
  
Also exists as a [static method](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance#destroy-static).  

**Parameters**  
None

<br><br>

<a name="get_object"></a>
```lua
instance:get_object() -> Object  
```

Returns the object that the instance is a type of, accounting for custom objects.  

**Parameters**  
None

<br><br>

<a name="get_object_index"></a>
```lua
instance:get_object_index() -> number  
```

Returns the instance's correct object *index* (i.e., the actual number), accounting for custom objects.  

**Parameters**  
None

<br><br>

<a name="is_colliding"></a>
```lua
instance:is_colliding(instance, [x], [y]) -> bool  
instance:is_colliding(object, [x], [y]) -> bool  
```

Returns `true` if this instance is colliding with a specified instance,  
or *any* instance of a specified object.  
  
**NOTE:** Checking for the latter with custom objects is *much* slower than with vanilla objects.  
Be mindful of this.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`instance` | Instance | The instance to check.
`[x]` | number | *Optional.* The x position to check at. <br>Uses this instance's current position by default.
`[y]` | number | *Optional.* The y position to check at. <br>Uses this instance's current position by default.

Parameter | Type | Description
| - | - | -
`object` | Object | The object to check.
`[x]` | number | *Optional.* The x position to check at. <br>Uses this instance's current position by default.
`[y]` | number | *Optional.* The y position to check at. <br>Uses this instance's current position by default.

<br><br>

<a name="get_collisions"></a>
```lua
instance:get_collisions(object, [x], [y]) -> table  
```

Returns a table of all instances of the specified object that this instance is colliding with.  
  
**NOTE:** The execution time scales with the number of  
instances found, and can be somewhat expensive at high numbers.  
Be mindful of this.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`object` | Object | The object to check.
`[x]` | number | *Optional.* The x position to check at. <br>Uses this instance's current position by default.
`[y]` | number | *Optional.* The y position to check at. <br>Uses this instance's current position by default.

<br><br>

<a name="get_collisions_rectangle"></a>
```lua
instance:get_collisions_rectangle(object, x1, y1, x2, y2) -> table  
```

Returns a table of all instances of the specified object that  
this instance can collide with in the given rectangular area.  
  
**NOTE:** The execution time scales with the number of  
instances found, and can be somewhat expensive at high numbers.  
Be mindful of this.  
  
*Technical:* Calls `gm.collision_rectangle_list`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`object` | Object | The object to check.
`x1` | number | The left side of the rectangle.
`y1` | number | The top side of the rectangle.
`x2` | number | The right side of the rectangle.
`y2` | number | The bottom side of the rectangle.

<br><br>

<a name="get_collisions_circle"></a>
```lua
instance:get_collisions_circle(object, radius, [x], [y]) -> table  
```

Returns a table of all instances of the specified object that  
this instance can collide with in the given circular area.  
  
**NOTE:** The execution time scales with the number of  
instances found, and can be somewhat expensive at high numbers.  
Be mindful of this.  
  
*Technical:* Calls `gm.collision_circle_list`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`object` | Object | The object to check.
`radius` | number | The radius of the circle.
`[x]` | number | *Optional.* The central x position of the circle. <br>Uses this instance's current position by default.
`[y]` | number | *Optional.* The central y position of the circle. <br>Uses this instance's current position by default.

<br><br>

<a name="has_tag"></a>
```lua
instance:has_tag(tag) -> bool  
```

Returns `true` if this instance is of an object with the specified [tag](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Object#add_tag).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`tag` | string | The tag to check.

<br><br>

<a name="print_variables"></a>
```lua
instance:print_variables() -> nil  
```

Prints the instances's variables.  

**Parameters**  
None