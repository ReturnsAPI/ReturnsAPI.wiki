* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsButton#properties)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsButton#instance-methods)  
  * [`modOptionsButton:add_callback`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ModOptionsButton#add_callback)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace of the ModOptions the element is in.  
`identifier` | string | *Read-only.* The identifier of the element.  

<br><br>

---

## Instance Methods  

<a name="add_callback"></a>
```lua
modOptionsButton:add_callback(...) -> nil  
```

Add a function(s) to call when the button is pressed.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`...` | function(s) | A variable amount of functions to call. <br>Alternatively, a table may be provided.