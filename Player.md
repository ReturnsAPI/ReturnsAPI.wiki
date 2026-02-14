Player wrappers are "children" of both [`Instance`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance) and [`Actor`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor) , and can use their properties and instance methods.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#static-methods)  
  * [`Player.get_local`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#get_local)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#instance-methods)  
  * [`player:control`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#control)  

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

<br><br>

---

## Instance Methods  

<a name="control"></a>
```lua
player:control(verb, [type]) -> bool  
```

Returns the input status for a verb.  
Only returns `true` for the local player.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`verb` | string | The verb to check.
`[type]` | number | *Optional.* `0` - Returns `true` if input is being held. <br>`1` - Returns `true` if input was just pressed. <br>`2` - Returns `true` if input was just released. <br><br>`0` by default.