HitInfo wrappers are "children" of [`Struct`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct) and [`AttackInfo`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo) , and can use their properties and instance methods.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/HitInfo#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/HitInfo#static-methods)  
  * [`HitInfo.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/HitInfo#wrap)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | | *Read-only.* The `sol.YYObjectBase*` being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
`attack_info` | AttackInfo | *Read-only.* The attack_info struct of the HitInfo. <br>Comes automatically wrapped.  

<br><br>

---

## Static Methods  

<a name="wrap"></a>
```lua
HitInfo.wrap(hit_info) -> HitInfo  
```

Returns a HitInfo wrapper containing the provided `hit_info` struct.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`hit_info` | Struct | The `hit_info` struct to wrap.