* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#properties)  

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#static-methods)  
  * [`Packet.new`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#new)  
  * [`Packet.find`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#find)  
  * [`Packet.find_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#find_all)  
  * [`Packet.wrap`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#wrap)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#instance-methods)  
  * [`packet:set_serializers`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#set_serializers)  
  * [`packet:send_to_all`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#send_to_all)  
  * [`packet:send_direct`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#send_direct)  
  * [`packet:send_exclude`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#send_exclude)  
  * [`packet:send_to_host`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Packet#send_to_host)  

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value`/`nsid` | string | *Read-only.* The namespace-identifier of the packet.  
`RAPI` | string | *Read-only.* The wrapper name.  
`namespace` | string | *Read-only.* The namespace the packet is in.  
`identifier` | string | *Read-only.* The identifier for the packet within the namespace.  
`id` | number | *Read-only.* The numerical ID of the packet.  

<br><br>

---

## Static Methods  

<a name="new"></a>
```lua
Packet.new(identifier) -> Packet  
```

Creates a new Packet and returns it.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`identifier` | string | The identifier for the packet.

<br><br>

<a name="find"></a>
```lua
Packet.find(identifier, [namespace]) -> Packet or nil  
```

Searches for the specified packet and returns it.  
  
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
Packet.find_all([namespace]) -> table  
```

Returns a table of all packets in the specified namespace.  
  
If no namespace is provided, searches globally in a non-deterministic* order.  
\* Guaranteed to check in your mod's namespace first.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[namespace]` | string | *Optional.* The namespace to check.

<br><br>

<a name="wrap"></a>
```lua
Packet.wrap(packet_id) -> Packet or nil  
```

Returns a Packet wrapper containing the provided packet ID,  
or `nil` if the packet ID is not in use.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`packet_id` | number | The packet ID to wrap.

<br><br>

---

## Instance Methods  

<a name="set_serializers"></a>
```lua
packet:set_serializers(serializer, deserializer) -> nil  
```

Set the serialization and deserialization functions for the packet.  
The arguments for the serializer are `buffer, <variable number of arguments>`.  
The arguments for the deserializer are `buffer, player` (i.e., the game client who sent the packet).  

**Parameters**  
Parameter | Type | Description
| - | - | -
`serializer` | function | The serialization function.
`deserializer` | function | The deserialization function.

<br><br>

<a name="send_to_all"></a>
```lua
packet:send_to_all([...]) -> nil  
```

Sends a packet message to all clients.  
  
**Can be called as host or client.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[...]` |  | *Optional.* A variable number of arguments to pass to the serialization function.

<br><br>

<a name="send_direct"></a>
```lua
packet:send_direct(target, [...]) -> nil  
```

Sends a packet message to a specific client.  
  
**Must be called as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`target` |  | The target player to send to.
`[...]` |  | *Optional.* A variable number of arguments to pass to the serialization function.

<br><br>

<a name="send_exclude"></a>
```lua
packet:send_exclude(target, [...]) -> nil  
```

Sends a packet message all clients *except* a specific one.  
Usually called by the host in the deserializer by passing `player` as `target`.  
  
**Must be called as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`target` |  | The target player to exclude.
`[...]` |  | *Optional.* A variable number of arguments to pass to the serialization function.

<br><br>

<a name="send_to_host"></a>
```lua
packet:send_to_host([...]) -> nil  
```

Sends a packet message to the host.  
  
**Must be called as client.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`[...]` |  | *Optional.* A variable number of arguments to pass to the serialization function.