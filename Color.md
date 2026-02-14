The GameMaker engine uses BGR colors.  
  
Alias: `Colour`  
  
<br><br>

---

* [**Constants**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#constants)  

* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#enums)  
  * [`Color.Item`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#Item)  
  * [`Color.Text`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#Text)  
  * [`Color.Console`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#Console)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#static-methods)  
  * [`Color.from_hex`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#from_hex)  
  * [`Color.to_hex`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#to_hex)  
  * [`Color.from_rgb`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#from_rgb)  
  * [`Color.to_rgb`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#to_rgb)  
  * [`Color.from_hsv`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#from_hsv)  
  * [`Color.to_hsv`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#to_hsv)  
  * [`Color.hsv_to_rgb`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#hsv_to_rgb)  
  * [`Color.rgb_to_hsv`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#rgb_to_hsv)  

<br><br>

---

## Constants  

```lua
Color.AQUA       = 0xffff00  
Color.BLACK      = 0x000000  
Color.BLUE       = 0xff0000  
Color.DKGRAY     = 0x404040  
Color.DKGREY     = 0x404040  
Color.FUCHSIA    = 0xff00ff  
Color.GRAY       = 0x808080  
Color.GREEN      = 0x008000  
Color.LIME       = 0x00ff00  
Color.LTGRAY     = 0xc0c0c0  
Color.LTGREY     = 0xc0c0c0  
Color.MAROON     = 0x000080  
Color.NAVY       = 0x800000  
Color.OLIVE      = 0x008080  
Color.ORANGE     = 0x40a0ff  
Color.PURPLE     = 0x800080  
Color.RED        = 0x0000ff  
Color.SILVER     = 0xc0c0c0  
Color.TEAL       = 0x808000  
Color.WHITE      = 0xffffff  
Color.YELLOW     = 0x00ffff  
```

```lua
Color.WHITE_ALMOST    = 0xfffffe  
```

<br><br>

---

## Enums  

<a name="Item"></a>
```lua
Color.Item = {
    WHITE     = 0xffffff  
    GREEN     = 0x58b475  
    RED       = 0x3d27c9  
    YELLOW    = 0x41cdda  
    ORANGE    = 0x3566d9  
    PURPLE    = 0xc76aab  
    GRAY      = 0x555555  
    GREY      = 0x555555  
}
```

<a name="Text"></a>
```lua
Color.Text = {
    YELLOW    = 0x7bd2ef  
    BLUE      = 0xd29a31  
    GREEN     = 0x86b67e  
    RED       = 0x6666cf  
    ORANGE    = 0x5673f9  
    LTGRAY    = 0xc0c0c0  
    LTGREY    = 0xc0c0c0  
    DKGRAY    = 0x808080  
    DKGREY    = 0x808080  
}
```

<a name="Console"></a>
```lua
Color.Console = {
    WHITE     = 0x9b938c, -- Input  
    RED       = 0x3d33cc  
    GREEN     = 0x54ad48  
    BLUE      = 0xcc9b5f, -- Response  
    PINK      = 0xb563af  
    PURPLE    = 0xb55174  
    BLACK     = 0x564e4b  
}
```

<br><br>

---

## Static Methods  

<a name="from_hex"></a>
```lua
Color.from_hex(hex) -> number  
```

Returns a BGR value from an RGB value.  
Can also be called via `Color(<hex>)`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`hex` | number | The hex value of the color (in RGB).

<br><br>

<a name="to_hex"></a>
```lua
Color.to_hex(col) -> number  
```

Returns an RGB value from a BGR value.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`col` | number | The value of the color (in BGR).

<br><br>

<a name="from_rgb"></a>
```lua
Color.from_rgb(r, g, b) -> number  
```

Returns a BGR value from the specified (R, G, B) components.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`r` | number | The red component of the color (0 to 255).
`g` | number | The green component of the color (0 to 255).
`b` | number | The blue component of the color (0 to 255).

<br><br>

<a name="to_rgb"></a>
```lua
Color.to_rgb(col) -> number, number, number  
```

Returns the (R, G, B) components from a BGR value.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`col` | number | The value of the color (in BGR).

<br><br>

<a name="from_hsv"></a>
```lua
Color.from_hsv(h, s, v) -> number  
```

Returns a BGR value from the specified (H, S, V) components.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`h` | number | The hue component of the color (0 to 360).
`s` | number | The saturation component of the color (0 to 100).
`v` | number | The value component of the color (0 to 100).

<br><br>

<a name="to_hsv"></a>
```lua
Color.to_hsv(col) -> number, number, number  
```

Returns the (H, S, V) components from a BGR value.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`col` | number | The value of the color (in BGR).

<br><br>

<a name="hsv_to_rgb"></a>
```lua
Color.hsv_to_rgb(h, s, v) -> number, number, number  
```

Returns (R, G, B) components from (H, S, V) components.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`h` | number | The hue component of the color (0 to 360).
`s` | number | The saturation component of the color (0 to 100).
`v` | number | The value component of the color (0 to 100).

<br><br>

<a name="rgb_to_hsv"></a>
```lua
Color.rgb_to_hsv(r, g, b) -> number, number, number  
```

Returns (H, S, V) components from (R, G, B) components.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`r` | number | The red component of the color (0 to 255).
`g` | number | The green component of the color (0 to 255).
`b` | number | The blue component of the color (0 to 255).

<br><br>

---  
  
### Notes from the original author ([@LoveBetween](https://github.com/LoveBetween))  
  
All functions from and to hsv will not be exact because of the way it's calculated. Gamemaker has an implementation of hsv but it uses a `0 to 255` range for the Hue, Saturation, and Value fields which I didn't like.  
  
Gamemaker colors are `24bit unsigned integers` (values from 0 to 16777216) with each portion of 8bits (0 to 255) respectively coding the the Blue, Green and Red components of the color.  
  
All of these functions are defined entirely in lua, with the purpose of reducing the number of gm calls (and also it was fun).  