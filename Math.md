Extensions of Lua [`math`](https://www.tutorialspoint.com/lua/lua_math_library.htm) library.  
These are automatically added to `math` on `.auto()` import.  
  
<br><br>

---

* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#constants)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#static-methods)  
  * [`Math.randomf`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#randomf)  
  * [`Math.round`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#round)  
  * [`Math.sign`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#sign)  
  * [`Math.dcos`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#dcos)  
  * [`Math.dsin`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#dsin)  
  * [`Math.distance`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#distance)  
  * [`Math.direction`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#direction)  
  * [`Math.clamp`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#clamp)  
  * [`Math.easein`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#easein)  
  * [`Math.easeout`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#easeout)  
  * [`Math.lerp`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Math#lerp)  

<br><br>

---

## Constants  

```lua
Math.DEG2RAD    = math.pi  
Math.RAD2DEG    = 180  
```

<br><br>

---

## Static Methods  

<a name="randomf"></a>
```lua
Math.randomf(a, b) -> number  
```

Returns a random float between `a` (inclusive) and `b` (exclusive).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`a` | number | The lower bound (inclusive).
`b` | number | The upper bound (exclusive).

<br><br>

<a name="round"></a>
```lua
Math.round(n) -> number  
```

Returns `n` rounded to the nearest whole number.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`n` | number | The value to round.

<br><br>

<a name="sign"></a>
```lua
Math.sign(n) -> number  
```

Returns the sign of the value (either `1`, `-1`, or `0`).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`n` | number | The value to get the sign of.

<br><br>

<a name="dcos"></a>
```lua
Math.dcos(angle) -> number  
```

Returns the cosine of the angle (in degrees).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`angle` | number | The angle (in degrees).

<br><br>

<a name="dsin"></a>
```lua
Math.dsin(angle) -> number  
```

Returns the sine of the angle (in degrees).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`angle` | number | The angle (in degrees).

<br><br>

<a name="distance"></a>
```lua
Math.distance(x1, y1, x2, y2) -> number  
```

Returns the distance between two points.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x1` | number | The x coordinate of point 1.
`y1` | number | The y coordinate of point 1.
`x2` | number | The x coordinate of point 2.
`y2` | number | The y coordinate of point 2.

<br><br>

<a name="direction"></a>
```lua
Math.direction(x1, y1, x2, y2) -> number  
```

Returns the angle (in degrees) to face point 2 from point 1.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x1` | number | The x coordinate of point 1.
`y1` | number | The y coordinate of point 1.
`x2` | number | The x coordinate of point 2.
`y2` | number | The y coordinate of point 2.

<br><br>

<a name="clamp"></a>
```lua
Math.clamp(n, min, max) -> number  
```

Clamps the given value between two boundaries.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`n` | number | The number to clamp.
`min` | number | The minimum clamp value.
`max` | number | The maximum clamp value.

<br><br>

<a name="easein"></a>
```lua
Math.easein(x, [n]) -> number  
```

Returns an ease-in value for a given value `x` between `0` and `1`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The value to ease, between `0` and `1`.
`[n]` | number | *Optional.* The easing power. <br>`2` (quadratic) by default.

<br><br>

<a name="easeout"></a>
```lua
Math.easeout(x, [n]) -> number  
```

Returns an ease-out value for a given value `x` between `0` and `1`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The value to ease, between `0` and `1`.
`[n]` | number | *Optional.* The easing power. <br>`2` (quadratic) by default.

<br><br>

<a name="lerp"></a>
```lua
Math.lerp(a, b, n) -> number  
```

Returns the value between `a` and `b` at percentage `x`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`a` | number | The first value.
`b` | number | The second value.
`n` | number | The amount to interpolate, between `0` and `1`. <br>Values outside this range will extrapolate.