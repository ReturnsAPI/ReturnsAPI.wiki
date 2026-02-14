Buffer wrappers are used internally by [Packet](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet).  
  
<br><br>

---

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Buffer#instance-methods)  

<br><br>

---

## Instance Methods  

```lua  
-- Each take a single argument corresponding  
-- to the type of value they write  
buffer:write_instance  
buffer:write_bool  
buffer:write_byte  
buffer:write_int  
buffer:write_uint  
buffer:write_uint_packed  
buffer:write_short  
buffer:write_ushort  
buffer:write_half  
buffer:write_float  
buffer:write_double  
buffer:write_string  
buffer:write_color  
  
-- These take no arguments  
buffer:read_instance  
buffer:read_bool  
buffer:read_byte  
buffer:read_int  
buffer:read_uint  
buffer:read_uint_packed  
buffer:read_short  
buffer:read_ushort  
buffer:read_half  
buffer:read_float  
buffer:read_double  
buffer:read_string  
buffer:read_color  
```  