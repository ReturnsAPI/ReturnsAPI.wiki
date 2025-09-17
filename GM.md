This class is a version of `gm` that automatically  
wraps/unwraps values with ReturnsAPI wrappers.  
  
E.g.,  
```lua  
GM.instance_create(x, y, Object.find("lizard"))    --> returns an Actor wrapper  
```  
  
If you need to pass a struct/instance into `self`/`other`, use `GM.SO`.  
  
E.g.,  
```lua  
-- The first two arguments are `self, other`  
GM.SO.recalculate_stats(actor, actor)  
```  
  
<br><br>

---

* [**Notable Functions**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/GM#notable-functions)  

<br><br>

---

## Notable Functions  

**Actors**  
Function | Arguments | Description  
| - | - | -  
`actor_heal_barrier( actor, amount )` | `actor` - The actor to grant to. <br>`amount` - The amount of barrier to grant. | Grants barrier to the actor. <br>Automatically capped by the actor's `maxbarrier`.  