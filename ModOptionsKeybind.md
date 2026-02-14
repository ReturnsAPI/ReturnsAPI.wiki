**Input Checking**  
Function | Description  
| - | -  
`gm.input_check( verb )` | Returns `true` if the verb input is being held.  
`gm.input_check_pressed( verb )` | Returns `true` if the verb input was just pressed.  
`gm.input_check_released( verb )` | Returns `true` if the verb input was just released.  
  
Player also has a [`control`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#control) instance method, which is more restrictive.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsKeybind#properties)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace of the ModOptions the element is in.  
`identifier` | string | *Read-only.* The identifier of the element.  
`verb` | string | *Read-only.* The verb name for the keybind. <br>Equal to `"<namespace>.<identifier>"`.  