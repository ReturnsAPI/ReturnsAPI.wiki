Custom alarm system separate from GameMaker's alarms.  
  
<br><br>

---

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#static-methods)  
  * [`Alarm.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#add)  
  * [`Alarm.add_nopause`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#add_nopause)  
  * [`Alarm.remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#remove)  
  * [`Alarm.remove_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#remove_all)  

<br><br>

---

## Static Methods  

<a name="add"></a>
```lua
Alarm.add(time, fn, [...]) -> number  
```

Adds a new alarm which calls the provided function  
with passed args after the specified amount of time.  
Returns the unique ID of the alarm.  
  
The alarms will automatically pause if the game is paused while in a run.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`time` | number | The number of frames before the function is called. <br>Fractional values are rounded to the nearest integer. <br>Minimum `1`.
`fn` | function | The function to call.
`[...]` |  | *Optional.* A variable number of arguments to pass to the function.

<br><br>

<a name="add_nopause"></a>
```lua
Alarm.add_nopause(time, fn, [...]) -> number  
```

Adds a new alarm which calls the provided function  
with passed args after the specified amount of time.  
Returns the unique ID of the alarm.  
  
The alarms will *not* pause at any point.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`time` | number | The number of frames before the function is called. <br>Fractional values are rounded to the nearest integer. <br>Minimum `1`.
`fn` | function | The function to call.
`[...]` |  | *Optional.* A variable number of arguments to pass to the function.

<br><br>

<a name="remove"></a>
```lua
Alarm.remove(id) -> function  
```

Removes and returns an existing alarm.  
The ID is the one from [`Alarm.add`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#add) / [`Alarm.add_nopause`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Alarm#add_nopause).  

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