Slightly easier syntax wrapper for `toml`.  
Files are stored in `paths.plugins_data()`.  
  
<br><br>

---

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/File#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/File#static-methods)  
  * [`File.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/File#new)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/File#instance-methods)  
  * [`file:read`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/File#read)  
  * [`file:write`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/File#write)  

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
File.new([name]) -> File  
```

Creates a new File and returns it.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[name]` | string | *Optional.* The filename to use. <br>Automatically prepended with your namespace. <br>Adding an extension is *not* required; `".toml"` is automatically appended.

<br><br>

---

## Instance Methods  

<a name="read"></a>
```lua
file:read() -> table or nil  
```

Loads the stored data from the file.  
Returns `nil` if the file does not exist.  

**Parameters**  
None

<br><br>

<a name="write"></a>
```lua
file:write(table) -> nil  
```

Overwrites the file with a table.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`table` | table | The table to write.