* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#static-methods)  
  * [`Sound.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#new)  
  * [`Sound.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#find)  
  * [`Sound.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#find_all)  
  * [`Sound.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#instance-methods)  
  * [`sound:play`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#play)  
  * [`sound:play_synced`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Sound#play_synced)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The sound ID being wrapped.  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace the sound is in.  
`identifier` | string | *Read-only.* The identifier for the sound within the namespace.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Sound.new(identifier, path) -> Sound  
```

Creates a new sound with the given identifier if it does not already exist,  
or returns the existing one if it does.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the sound.
`path` | string | The file path to the sound. <br>`~` expands to your mod folder.

<br><br>

<a name="find"></a>
```lua
Sound.find(identifier, [namespace]) -> Sound or nil  
```

Searches for the specified sound and returns it.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier to search for.
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="find_all"></a>
```lua
Sound.find_all([namespace]) -> table  
```

Returns a table of all sounds in the specified namespace.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[namespace]` | string | *Optional.* The namespace to search in.

<br><br>

<a name="wrap"></a>
```lua
Sound.wrap(sound) -> Sound  
```

Returns a Sound wrapper containing the provided sound ID.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`sound` | number | The sound ID to wrap.

<br><br>

---

## Instance Methods  

<a name="play"></a>
```lua
sound:play(x, y, [volume], [pitch]) -> nil  
```

Plays the sound at the specified location.  
  
This does not sync with other players online.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate to play at.
`y` | number | The y coordinate to play at.
`[volume]` | number | *Optional.* The volume of the sound. <br>`1` by default.
`[pitch]` | number | *Optional.* The pitch of the sound. <br>`1` by default.

<br><br>

<a name="play_synced"></a>
```lua
sound:play_synced(x, y, [volume], [pitch]) -> nil  
```

Plays the sound at the specified location.  
  
This syncs with other players online, but  
having every client call {`sound:play` | Sound#play} themselves  
is preferable since that has no packet latency.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate to play at.
`y` | number | The y coordinate to play at.
`[volume]` | number | *Optional.* The volume of the sound. <br>`1` by default.
`[pitch]` | number | *Optional.* The pitch of the sound. <br>`1` by default.