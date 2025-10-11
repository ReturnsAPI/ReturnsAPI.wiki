Player wrappers are "children" of both [`Instance`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance) and [`Actor`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor) , and can use their properties and instance methods.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#static-methods)  
  * [`Player.get_local`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#get_local)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value`/`cinstance` | CInstance | *Read-only.* The `sol.CInstance*` of the Actor.  
`RAPI` | string | *Read-only.* The wrapper name.  
`id` | number | *Read-only.* The instance ID of the Actor.  

<br><br>

---

## Static Methods  

<a name="get_local"></a>
```lua
Player.get_local() -> Player or Instance  
```

Returns the Player instance of this game client,  
or an invalid Instance if they do not exist.  
  
On the character select screen in online multiplayer,  
this will return the local `oPrePlayer`.  

**Parameters**  
None