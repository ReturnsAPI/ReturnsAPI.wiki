* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Console#static-methods)  
  * [`Console.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Console#new)  
  * [`Console.print`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Console#print)  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Console.new(signature, [fn]) -> nil  
```

Creates a new console command.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`signature` | string | The signature of the argument. <br>Format: `"command_name (required) [optional] ..."`
`[fn]` | function | *Optional.* The function to register. <br>The parameters for it is `args`. <br>If there is an existing function, this will replace it.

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