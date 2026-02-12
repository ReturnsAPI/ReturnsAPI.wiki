* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Console#static-methods)  
  * [`Console.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Console#new)  
  * [`Console.print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Console#print)  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Console.new(data) -> nil  
```

Creates a new console command.  
  
**Parameters**  
Parameter | Type | Description
| - | - | -
`data` | table | A table containing data about the command to add. <br>The signature should have the format `"command_name (required) [optional] ..."` <br>See example below.  
  
E.g.,  
```lua  
Console.new{  
    "my_command (some_parameter) [some_optional]",  
    {  
        "Does a thing.",  
        {"(some_parameter)", "number", "Some numerical value."},  
        {"[some_optional]",  "string", "Some optional string value."},  
    },  
    function(args)  
        if #args < 1 then  
            Console.print("Enter a valid number.")  
            return  
        end  
  
        -- Do something  
        -- ...  
    end  
}  
``` 

<br><br>

<a name="print"></a>
```lua
Console.print(message, [col]) -> nil  
```

Prints a message to the console.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`message` | string | The message to print to the console.
`[col]` | color | *Optional.* The color of the message. <br>[`Color.Console.BLUE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Color#Console) by default.