* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#enums)  
  * [`Particle.System`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#System)  
  * [`Particle.Shape`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#Shape)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#static-methods)  
  * [`Particle.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#new)  
  * [`Particle.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#find)  
  * [`Particle.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#find_all)  
  * [`Particle.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#instance-methods)  
  * [`particle:create`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#create)  
  * [`particle:create_color`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#create_color)  
  * [`particle:get_identifier`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#get_identifier)  
  * [`particle:}`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#})  

* [**Particle Property Setters**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#particle-property-setters)  

<br><br>

---

## Enums  

<a name="System"></a>
```lua
Particle.System = {
    ABOVE           = 0  
    BELOW           = 1  
    MIDDLE          = 2  
    BACKGROUND      = 3  
    VERYABOVE       = 4  
    DAMAGE          = 5  
    DAMAGE_ABOVE    = 6  
}
```

<a name="Shape"></a>
```lua
Particle.Shape = {
    PIXEL        = 0  
    DISK         = 1  
    SQUARE       = 2  
    LINE         = 3  
    STAR         = 4  
    CIRCLE       = 5  
    RING         = 6  
    SPHERE       = 7  
    FLARE        = 8  
    SPARK        = 9  
    EXPLOSION    = 10  
    CLOUD        = 11  
    SMOKE        = 12  
    SNOW         = 13  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The particle ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace the particle is in.  
`identifier` | string | *Read-only.* The identifier for the particle within the namespace.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Particle.new(identifier) -> Particle  
```

Creates a new particle type with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the particle type.

<br><br>

<a name="find"></a>
```lua
Particle.find(identifier, [namespace]) -> Particle or nil  
```

Searches for the specified particle and returns it.  
If no namespace is provided, searches in your mod's namespace first, and "ror" second.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier to search for.
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="find_all"></a>
```lua
Particle.find_all([namespace]) -> table  
```

Returns a table of all particles in the specified namespace.  
If no namespace is provided, retrieves from both your mod's namespace and "ror".  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[namespace]` | string | *Optional.* The namespace to check.

<br><br>

<a name="wrap"></a>
```lua
Particle.wrap(particle) -> Particle  
```

Returns a Particle wrapper containing the provided particle type.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`particle` | number | The particle type to wrap.

<br><br>

---

## Instance Methods  

<a name="create"></a>
```lua
particle:create(x, y, [count], [system]) -> nil  
```

Spawns particles at the specified location.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate to spawn at.
`y` | number | The y coordinate to spawn at.
`[count]` | number | *Optional.* The number of particles to spawn. <br>`1` by default.
`[system]` | number | *Optional.* The [particle system](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#System) to use. <br>`Particle.System.ABOVE` by default.

<br><br>

<a name="create_color"></a>
```lua
particle:create_color(x, y, [color], [count], [system]) -> nil  
particle:create_colour(x, y, [color], [count], [system]) -> nil  
```

Spawns colored particles at the specified location.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate to spawn at.
`y` | number | The y coordinate to spawn at.
`[color]` | color | *Optional.* The color to blend. <br>`Color.WHITE` by default.
`[count]` | number | *Optional.* The number of particles to spawn. <br>`1` by default.
`[system]` | number | *Optional.* The [particle system](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#System) to use. <br>`Particle.System.ABOVE` by default.

Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate to spawn at.
`y` | number | The y coordinate to spawn at.
`[color]` | color | *Optional.* The color to blend. <br>`Color.WHITE` by default.
`[count]` | number | *Optional.* The number of particles to spawn. <br>`1` by default.
`[system]` | number | *Optional.* The [particle system](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#System) to use. <br>`Particle.System.ABOVE` by default.

<br><br>

<a name="get_identifier"></a>
```lua
particle:get_identifier() -> string  
```

Returns the identifier of the particle.  

**Parameters**  
None

<br><br>

<a name="}"></a>
```lua
particle:}(x, y, [count], [system]) -> nil  
```

Spawns particles at the specified location.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate to spawn at.
`y` | number | The y coordinate to spawn at.
`[count]` | number | *Optional.* The number of particles to spawn. <br>`1` by default.
`[system]` | number | *Optional.* The [particle system](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Particle#System) to use. <br>`Particle.System.ABOVE` by default.

<br><br>

---

## Particle Property Setters  

See the relevant [GameMaker documentation page](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/Particle_Types.htm) for more info.  
  
```lua  
particle:set_shape  
particle:set_sprite  
particle:set_subimage  
  
particle:set_size  
particle:set_size_x  
particle:set_size_y  
particle:set_scale  
  
particle:set_speed  
particle:set_direction  
particle:set_gravity  
particle:set_orientation  
  
particle:set_color_mix  
particle:set_color_rgb  
particle:set_color_hsv  
particle:set_color1  
particle:set_color2  
particle:set_color3  
particle:set_alpha1  
particle:set_alpha2  
particle:set_alpha3  
particle:set_blend  
  
particle:set_life  
particle:set_step  
particle:set_death  
```  