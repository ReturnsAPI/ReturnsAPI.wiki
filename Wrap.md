* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Wrap#static-methods)  
  * [`Wrap.unwrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Wrap#unwrap)  
  * [`Wrap.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Wrap#wrap)  

<br><br>

---

## Static Methods  

<a name="unwrap"></a>
```lua
Wrap.unwrap(value, [use_CInstance]) -> any  
```

Returns the unwrapped value of a RAPI wrapper,  
or `value` if it is not a wrapper.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to unwrap (if applicable).
`[use_CInstance]` | bool | *Optional.* If `true`, Instance wrappers will return their `sol.CInstance*`. <br>`false` by default.

<br><br>

<a name="wrap"></a>
```lua
Wrap.wrap(value) -> any  
```

Wraps the value with the appropriate RAPI wrapper (if applicable).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`value` |  | The value to wrap.