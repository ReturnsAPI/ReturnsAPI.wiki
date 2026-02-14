Slightly easier syntax wrapper for `toml`.  
Files are stored in `paths.plugins_data()` (or `paths.config()` if `new_config()` is used).  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/TOML#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/TOML#static-methods)  
  * [`TOML.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/TOML#new)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/TOML#instance-methods)  
  * [`tOML:read`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/TOML#read)  
  * [`tOML:write`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/TOML#write)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value` | number | *Read-only.* The filename being used.  
`RAPI` | string | *Read-only.* The wrapper name.  
`path` | string | *Read-only.* The filepath being used.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
TOML.new([name], [directory]) -> TOML  
```

Creates a new TOML wrapper and returns it.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[name]` | string | *Optional.* The filename to use. <br>Automatically prepended with your namespace. <br>Adding an extension is *not* required; `".toml"` is automatically appended.
`[directory]` | string | *Optional.* The directory to create in. <br>`paths.plugins_data()` by default.

<br><br>

---

## Instance Methods  

<a name="read"></a>
```lua
tOML:read() -> table or nil  
```

Loads the stored data from the file.  
Returns `nil` if the file does not exist.  

**Parameters**  
None

<br><br>

<a name="write"></a>
```lua
tOML:write(table) -> nil  
```

Overwrites the file with a table.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | The table to write.