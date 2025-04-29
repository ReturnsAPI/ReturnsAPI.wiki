* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#enums)  
  * [`Draw.Mode`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#Mode)  
  * [`Draw.ModeExt`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#ModeExt)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#static-methods)  
  * [`Draw.rectangle`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#rectangle)  
  * [`Draw.circle`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#circle)  
  * [`Draw.ellipse`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#ellipse)  
  * [`Draw.triangle`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#triangle)  
  * [`Draw.line`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#line)  
  * [`Draw.point`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#point)  
  * [`Draw.color`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#color)  
  * [`Draw.alpha`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#alpha)  
  * [`Draw.mode`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#mode)  
  * [`Draw.mode_ext`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#mode_ext)  
  * [`Draw.circle_precision`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#circle_precision)  

<br><br>

---

## Enums  

<a name="Mode"></a>
```lua
Draw.Mode = {
    NORMAL      = 0  
    ADDITIVE    = 1  
    MAX         = 2  
    SUBTRACT    = 3  
}
```

<a name="ModeExt"></a>
```lua
Draw.ModeExt = {
    ZERO                       = 1  
    ONE                        = 2  
    SOURCE_COLOR               = 3  
    SOURCE_COLOR_INV           = 4  
    SOURCE_ALPHA               = 5  
    SOURCE_ALPHA_INV           = 6  
    DEST_COLOR                 = 9  
    DEST_COLOR_INV             = 10  
    DEST_ALPHA                 = 7  
    DEST_ALPHA_INV             = 8  
    SOURCE_ALPHA_SATURATION    = 11  
}
```

<br><br>

---

## Static Methods  

<a name="rectangle"></a>
```lua
Draw.rectangle(x1, y1, x2, y2, [outline], [color]) -> nil  
```

Draws a rectangle.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x1` | number | The left coordinate.
`y1` | number | The top coordinate.
`x2` | number | The right coordinate.
`y2` | number | The bottom coordinate.
`[outline]` | bool | *Optional.* If `true`, the shape is drawn as an outline. <br>`false` by default.
`[color]` | color | *Optional.* The color of the shape. <br>Uses the current draw color by default.

<br><br>

<a name="circle"></a>
```lua
Draw.circle(x, y, r, [outline], [color]) -> nil  
```

Draws a circle.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate of the center.
`y` | number | The y coordinate of the center.
`r` | number | The radius of the circle.
`[outline]` | bool | *Optional.* If `true`, the shape is drawn as an outline. <br>`false` by default.
`[color]` | color | *Optional.* The color of the shape. <br>Uses the current draw color by default.

<br><br>

<a name="ellipse"></a>
```lua
Draw.ellipse(x1, y1, x2, y2, [outline], [color]) -> nil  
```

Draws an ellipse.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x1` | number | The left coordinate.
`y1` | number | The top coordinate.
`x2` | number | The right coordinate.
`y2` | number | The bottom coordinate.
`[outline]` | bool | *Optional.* If `true`, the shape is drawn as an outline. <br>`false` by default.
`[color]` | color | *Optional.* The color of the shape. <br>Uses the current draw color by default.

<br><br>

<a name="triangle"></a>
```lua
Draw.triangle(x1, y1, x2, y2, x3, y3, [outline], [color]) -> nil  
```

Draws a triangle.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x1` | number | The x coordinate of corner 1.
`y1` | number | The y coordinate of corner 1.
`x2` | number | The x coordinate of corner 2.
`y2` | number | The y coordinate of corner 2.
`x3` | number | The x coordinate of corner 3.
`y3` | number | The y coordinate of corner 3.
`[outline]` | bool | *Optional.* If `true`, the shape is drawn as an outline. <br>`false` by default.
`[color]` | color | *Optional.* The color of the shape. <br>Uses the current draw color by default.

<br><br>

<a name="line"></a>
```lua
Draw.line(x1, y1, x2, y2, [width], [color]) -> nil  
```

Draws a line.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x1` | number | The x coordinate of end 1.
`y1` | number | The y coordinate of end 1.
`x2` | number | The x coordinate of end 2.
`y2` | number | The y coordinate of end 2.
`[width]` | number | *Optional.* The width of the line. <br>`1` by default.
`[color]` | color | *Optional.* The color of the shape. <br>Uses the current draw color by default.

<br><br>

<a name="point"></a>
```lua
Draw.point(x, y, [color]) -> nil  
```

Draws a single pixel.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate.
`y` | number | The y coordinate.
`[color]` | color | *Optional.* The color of the shape. <br>Uses the current draw color by default.

<br><br>

<a name="color"></a>
```lua
Draw.color([color]) -> color or nil  
```

Returns the current draw color, or sets a new one.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[color]` | color | *Optional.* The new draw color to set.

<br><br>

<a name="alpha"></a>
```lua
Draw.alpha([alpha]) -> number or nil  
```

Returns the current draw alpha, or sets a new one.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[alpha]` | number | *Optional.* The new draw alpha to set.

<br><br>

<a name="mode"></a>
```lua
Draw.mode([mode]) -> number or nil  
```

Returns the current draw mode, or sets a new one.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[mode]` | number | *Optional.* The [draw mode](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#Mode) to use.

<br><br>

<a name="mode_ext"></a>
```lua
Draw.mode_ext([src_mode], [dst_mode]) -> number, number or nil  
```

Returns the current extended draw mode, or sets a new one.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[src_mode]` | number | *Optional.* The [extended draw mode](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#ModeExt) to use for the source (what's being drawn).
`[dst_mode]` | number | *Optional.* The [extended draw mode](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Draw#ModeExt) to use for the destination (the background pixels).

<br><br>

<a name="circle_precision"></a>
```lua
Draw.circle_precision([prec]) -> nil  
```

Sets the circle precision (number of sides) for subsequently drawn circles.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[prec]` | number | *Optional.* The new precision. <br>Must be *divisible by 4*, between `4` and `64`. <br>`24` by default.