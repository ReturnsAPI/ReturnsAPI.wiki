HitInfo wrappers are "children" of [`Struct`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Struct) and [`AttackInfo`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/AttackInfo) , and can use their properties and instance methods.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/HitInfo#properties)  

<br><br>

---

## Properties  

Property | Type | Description  
| - | - | -  
`value` | Struct |  
`RAPI` | string | The wrapper name.  
`attack_info` | AttackInfo | The attack_info struct of the HitInfo. <br>Comes automatically wrapped.  
  
  
  
-- ========== Static Methods ==========  
  
--@section Static Methods  
  
--@static  
--@return HitInfo  
--@param hit_info | Struct | The `hit_info` struct to wrap.  
@mlstart  
Returns a HitInfo wrapper containing the provided `hit_info` struct.  