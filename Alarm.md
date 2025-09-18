Custom alarm system separate from GameMaker's alarms.  
These alarms will automatically pause if the game is paused while in a run.  
  
<br><br>

---

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#static-methods)  
  * [`Alarm.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#new)  
  * [`Alarm.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#remove)  
  * [`Alarm.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#remove_all)  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Alarm.new(time, fn, [...]) -> number  
```

Creates a new alarm which calls the provided function  
with passed args after the specified amount of time.  
Returns the unique ID of the alarm.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`time` | number | The number of frames before the function is called.
`fn` | function | The function to call.
`[...]` |  | *Optional.* A variable number of arguments to pass to the function.

<br><br>

<a name="remove"></a>
```lua
Alarm.remove(id) -> nil  
```

Removes an existing alarm.  
The ID is the one from [`Alarm.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#new).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`id` | number | The unique ID of the alarm to remove.

<br><br>

<a name="remove_all"></a>
```lua
Alarm.remove_all() -> nil  
```

Removes all alarms from your namespace.  
  
Automatically called when you hotload your mod.  

**Parameters**  
None