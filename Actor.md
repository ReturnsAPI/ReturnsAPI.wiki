Actor wrappers are "children" of [`Instance`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Instance) , and can use its properties and instance methods.  
  
<br><br>

---

* [**Enums**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#enums)  
  * [`Actor.KnockbackKind`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#KnockbackKind)  

* [**Properties**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#properties)  

* [**Instance Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#instance-methods)  
  * [`actor:is_grounded`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#is_grounded)  
  * [`actor:is_climbing`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#is_climbing)  
  * [`actor:kill`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#kill)  
  * [`actor:apply_knockback`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#apply_knockback)  
  * [`actor:apply_dot`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#apply_dot)  
  * [`actor:heal`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#heal)  
  * [`actor:heal_barrier`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#heal_barrier)  
  * [`actor:queue_recalculate_stats`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#queue_recalculate_stats)  
  * [`actor:set_state`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#set_state)  
  * [`actor:set_state_networked`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#set_state_networked)  
  * [`actor:set_activity`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#set_activity)  

* [**Instance Methods (`fire_*`)**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#instance-methods-fire_*)  
  * [`actor:fire_bullet`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#fire_bullet)  
  * [`actor:fire_explosion`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#fire_explosion)  
  * [`actor:fire_explosion_local`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#fire_explosion_local)  
  * [`actor:fire_direct`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#fire_direct)  

* [**Instance Methods (Item and Buff)**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#instance-methods-item-and-buff)  
  * [`actor:item_give`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#item_give)  
  * [`actor:item_take`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#item_take)  
  * [`actor:item_count`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#item_count)  
  * [`actor:buff_apply`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#buff_apply)  
  * [`actor:buff_apply_local`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#buff_apply_local)  
  * [`actor:buff_remove`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#buff_remove)  
  * [`actor:buff_remove_local`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#buff_remove_local)  
  * [`actor:buff_count`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#buff_count)  
  * [`actor:buff_get_time`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#buff_get_time)  
  * [`actor:buff_set_time`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#buff_set_time)  
  * [`actor:buff_set_time_local`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#buff_set_time_local)  
  * [`actor:equipment_get`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#equipment_get)  
  * [`actor:equipment_set`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#equipment_set)  

* [**Instance Methods (ActorSkill)**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#instance-methods-actorskill)  
  * [`actor:get_active_skill`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#get_active_skill)  
  * [`actor:get_default_skill`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#get_default_skill)  
  * [`actor:set_default_skill`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#set_default_skill)  
  * [`actor:add_skill_override`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#add_skill_override)  
  * [`actor:remove_skill_override`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#remove_skill_override)  
  * [`actor:get_all_skills`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#get_all_skills)  

* [**Skill/State-related game functions for actors**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#skill/state-related-game-functions-for-actors)  
  * [`actor:skill_util_fix_hspeed`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#skill_util_fix_hspeed)  
  * [`actor:skill_util_apply_friction`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#skill_util_apply_friction)  
  * [`actor:skill_util_exit_state_on_anim_end`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#skill_util_exit_state_on_anim_end)  

<br><br>

---

## Enums  

<a name="KnockbackKind"></a>
```lua
Actor.KnockbackKind = {
    NONE          = 0,    -- Does nothing; do not use  
    STANDARD      = 1,    -- Applies stun; actor cannot move horizontally or act, but can jump  
    FREEZE        = 2,    -- Frozen color shader vfx; actor cannot move horizontally, but can jump and attack; actor also slides with less friction  
    DEEPFREEZE    = 3,    -- Ice cube vfx; actor cannot move horizontally, but can jump and attack; actor also slides with less friction  
    PULL          = 4     -- STANDARD, but in the opposite direction  
}
```

<br><br>

---

## Properties  

**Wrapper**  
Property | Type | Description  
| - | - | -  
`value`/`cinstance` | CInstance | *Read-only.* The `sol.CInstance*` of the Actor.  
`RAPI` | string | *Read-only.* The wrapper name.  
`id` | number | *Read-only.* The instance ID of the Actor.  
  
<br>  
  
Notable variables belonging to actors.  
TODO populate with more  
  
Variable | Type | Description  
| --------------------- | ------------- | -----------  
`hp` | number | The current health of the actor.  
`maxhp` | number | The maximum health of the actor.  
`maxhp_base` | number | The starting maximum health of the actor.  
`maxhp_level` | number | The maximum health gained from each level up.  
`maxhp_cap` | number | The cap for maximum health. <br>`9999` by default.  
`infusion_hp` | number | The amount of maximum health this actor has gained from Infusion.  
`shield` | number | The current shield of the actor.  
`maxshield` | number | The maximum shield of the actor.  
`barrier` | number | The barrier of the actor.  
`maxbarrier` | number | The maximum barrier of the actor.  
`armor` | number | The armor of the actor.  
`armor_base` | number | The starting armor of the actor.  
`armor_level` | number | The armor gained from each level up.  
`damage` | number | The damage of the actor.  
`damage_base` | number | The starting damage of the actor.  
`damage_level` | number | The damage gained from each level up.  
`critical_chance` | number | The critical chance of the actor. <br>E.g., `7` = 7% critical chance  
`critical_chance_base` | number | The starting critical chance of the actor.  
`critical_chance_level` | number | The critical chance gained from each level up.  
`attack_speed` | number | The attack speed of the actor. <br>E.g., `1.4` = +40% attack speed from base  
`attack_speed_base` | number | The starting attack speed of the actor.  
`attack_speed_level` | number | The attack speed gained from each level up.  
`pHspeed` | number | The horizontal velocity of the actor.  
`pHmax` | number | The maximum horizontal velocity of the actor.  
`pVspeed` | number | The vertical velocity of the actor.  
`pVmax` | number | The maximum vertical velocity of the actor.  
`pGravity1` | number | Gravity applied to the actor's `pVspeed`.  
`pGravity1_base` | number | The starting `pGravity1`.  
`pGravity2` | number | Gravity applied to the actor's `pGravity1`.  
`pGravity2_base` | number | The starting `pGravity2`.  
`pAccel` | number | The acceleration of the actor.  
`pAccel_base` | number | The starting acceleration of the actor.  
`pFriction` | number | The friction of the actor. <br>Affects `pHspeed`.  
`level` | number | The level of the actor.  
`free` | bool | `false` if the actor is grounded, and <br>`true` otherwise (in the air, climbing, etc.)  
`team` | number | The team the actor is on.  
`invincible` | number | If more than `0`, the actor is "IMMUNE". <br>If more than `1000`, the actor is "INVINCIBLE". <br>Ticks down by `1` per frame. <br><br>This is a bool value when set by <br>Commando's roll for some reason.  
`still_timer` | number | The amount of time the actor has been still (in frames) <br>(i.e., no moving, attacking, etc.) <br>Resets to `0` on acting.  
`stunned` | bool | `true` if the actor is stunned.  

<br><br>

---

## Instance Methods  

<a name="is_grounded"></a>
```lua
actor:is_grounded() -> bool  
```

Returns `true` if the actor is on the ground.  

**Parameters**  
None

<br><br>

<a name="is_climbing"></a>
```lua
actor:is_climbing() -> bool  
```

Returns `true` if the actor is climbing on a rope.  

**Parameters**  
None

<br><br>

<a name="kill"></a>
```lua
actor:kill() -> nil  
```

Kills the actor (synced).  
  
**Must be called offline or as host.**  

**Parameters**  
None

<br><br>

<a name="apply_knockback"></a>
```lua
actor:apply_knockback(direction, [duration], [force], [kind]) -> nil  
```

Applies knockback/stun to the actor (synced).  
  
**Must be called offline or as host.**  
  
**Additional note**  
Seems to stack effects when called multiple times with different `kind`s.  
(Although they must be called in numerical order? Some combinations seem to not work either.)  

**Parameters**  
Parameter | Type | Description
| - | - | -
`direction` | number | The direction of knockback. <br>A negative value is left, and a positive value is right <br>(actual value doesn't matter; just use `-1` and `1`).
`[duration]` | number | *Optional.* The duration of knockback (in frames). <br>`20` by default.
`[force]` | number | *Optional.* The force of knockback (in some unknown metric). <br>`3` by default.
`[kind]` | number | *Optional.* The [kind](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Actor#KnockbackKind) of knockback. <br>`Actor.KnockbackKind.STANDARD` (`1`) by default.

<br><br>

<a name="apply_dot"></a>
```lua
actor:apply_dot(damage, ticks, rate, [source], [color], [use_raw_damage]) -> Instance  
```

Applies DoT (damage over time) to the actor (synced).  
Returns the DoT instance.  
  
**Must be called offline or as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`damage` | number | The damage dealt per tick. <br>This parameter will be treated as a damage coefficient if `source` is provided.
`ticks` | number | The total number of damage ticks.
`rate` | number | The number of frames between ticks. <br>(E.g., `6` = 10 ticks per second)
`[source]` | Actor | *Optional.* The inflictor of the damage.
`[color]` | color | *Optional.* The color of the damage number. <br>`Color.WHITE` by default.
`[use_raw_damage]` | bool | *Optional.* If `true`, damage will *not* be treated as a damage coefficient if `source` is provided. <br>`false` by default.

<br><br>

<a name="heal"></a>
```lua
actor:heal(amount, [raw]) -> nil  
```

Heals the actor (synced).  
  
**Must be called offline or as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`amount` | number | The amount to heal.
`[raw]` | bool | *Optional.* If `true`, no HUD health bar flash appears (if healing the local <br>player), and Aegis does not proc on overheal. <br>`false` by default.

<br><br>

<a name="heal_barrier"></a>
```lua
actor:heal_barrier(amount) -> nil  
```

Heals the actor's barrier (synced).  
  
**Must be called offline or as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`amount` | number | The amount to heal.

<br><br>

<a name="queue_recalculate_stats"></a>
```lua
actor:queue_recalculate_stats() -> nil  
```

Queues the actor's stats to be recalculated next frame.  
Prevents running `recalculate_stats` more than once per frame, so it's preferable over calling `recalculate_stats` directly.  

**Parameters**  
None

<br><br>

<a name="set_state"></a>
```lua
actor:set_state(state) -> nil  
```

Sets a new state for the actor.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`state` | ActorState | The state to enter.

<br><br>

<a name="set_state_networked"></a>
```lua
actor:set_state_networked(state) -> nil  
```

Sets a new state for the actor (synced).  
  
**Must be called as the [local player](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Player#get_local) .**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`state` | ActorState | The state to enter.

<br><br>

<a name="set_activity"></a>
```lua
actor:set_activity(activity, activity_type) -> nil  
```

Sets activity values for the actor.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`activity` | number | The activity to set.
`activity_type` | number | `0` by default.

<br><br>

---

## Instance Methods (`fire_*`)  

<a name="fire_bullet"></a>
```lua
actor:fire_bullet(x, y, range, direction, damage, [pierce_multiplier], [hit_sprite], [tracer], [can_proc]) -> Instance  
```

Fires a bullet attack from the actor, and returns the attack instance.  
`.attack_info` will return an AttackInfo.  
  
This can be called from host or client, and automatically syncs.  
The attack info can be modified before DamageCalculate callbacks run.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate of the origin.
`y` | number | The y coordinate of the origin.
`range` | number | The range of the bullet (in pixels).
`direction` | number | The angle to fire the bullet (in degrees).
`damage` | number | The damage coefficient of the attack, <br>scaled off of the `actor`'s base damage. <br>`1` is 100% damage.
`[pierce_multiplier]` | number | *Optional.* Remaining damage is multiplied by this value per pierce. <br>If `nil` or `0`, no piercing happens.
`[hit_sprite]` | sprite | *Optional.* The sprite to draw on collision with an actor or wall. <br>`nil` by default (no sprite).
`[tracer]` | Tracer | *Optional.* The bullet tracer to use. <br>[`Tracer.NONE`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Tracer#constants) by default.
`[can_proc]` | bool | *Optional.* If `false` the attack will not proc. <br>`true` by default.

<br><br>

<a name="fire_explosion"></a>
```lua
actor:fire_explosion(x, y, width, height, damage, [explosion_sprite], [sparks_sprite], [can_proc]) -> Instance  
```

Fires an explosion attack from the actor, and returns the attack instance.  
`.attack_info` will return an AttackInfo.  
  
This can be called from host or client, and automatically syncs.  
The attack info can be modified before DamageCalculate callbacks run.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate of the origin.
`y` | number | The y coordinate of the origin.
`width` | number | The width of the explosion, centered at `x` (in pixels).
`height` | number | The height of the explosion, centered at `y` (in pixels).
`damage` | number | The damage coefficient of the attack, <br>scaled off of the `actor`'s base damage. <br>`1` is 100% damage.
`[explosion_sprite]` | sprite | *Optional.* The sprite to use for the explosion. <br>`nil` by default (no sprite).
`[sparks_sprite]` | sprite | *Optional.* The sprite to draw on hit actors. <br>`nil` by default (no sprite).
`[can_proc]` | bool | *Optional.* If `false` the attack will not proc. <br>`true` by default.

<br><br>

<a name="fire_explosion_local"></a>
```lua
actor:fire_explosion_local(x, y, width, height, damage, [explosion_sprite], [sparks_sprite], [can_proc]) -> Instance  
```

Fires an explosion attack from the actor, and returns the attack instance.  
`.attack_info` will return an AttackInfo.  
  
This attack is not synced.  
The attack info can be modified before DamageCalculate callbacks run.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`x` | number | The x coordinate of the origin.
`y` | number | The y coordinate of the origin.
`width` | number | The width of the explosion, centered at `x` (in pixels).
`height` | number | The height of the explosion, centered at `y` (in pixels).
`damage` | number | The damage coefficient of the attack, <br>scaled off of the `actor`'s base damage. <br>`1` is 100% damage.
`[explosion_sprite]` | sprite | *Optional.* The sprite to use for the explosion. <br>`nil` by default (no sprite).
`[sparks_sprite]` | sprite | *Optional.* The sprite to draw on hit actors. <br>`nil` by default (no sprite).
`[can_proc]` | bool | *Optional.* If `false` the attack will not proc. <br>`true` by default.

<br><br>

<a name="fire_direct"></a>
```lua
actor:fire_direct(target, damage, [direction], [x], [y], [hit_sprite], [can_proc]) -> Instance  
```

Fires a direct attack from the actor, and returns the attack instance.  
`.attack_info` will return an AttackInfo.  
  
This can be called from host or client, and automatically syncs.  
The attack info can be modified before DamageCalculate callbacks run.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`target` | Instance | The target instance of the attack.
`damage` | number | The damage coefficient of the attack, <br>scaled off of the `actor`'s base damage. <br>`1` is 100% damage.
`[direction]` | number | *Optional.* The angle of the attack (in degrees). <br>`0` by default.
`[x]` | number | *Optional.* The x coordinate. <br>`target.x` by default.
`[y]` | number | *Optional.* The y coordinate. <br>`target.y` by default.
`[hit_sprite]` | sprite | *Optional.* The sprite to draw on collision with an actor or wall. <br>`nil` by default (no sprite).
`[can_proc]` | bool | *Optional.* If `false` the attack will not proc. <br>`true` by default.

<br><br>

---

## Instance Methods (Item and Buff)  

<a name="item_give"></a>
```lua
actor:item_give(item, [count], [kind]) -> nil  
```

Gives stacks of the specified item to the actor.  
  
**Must be called offline or as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`item` | Item | The item to give.
`[count]` | number | *Optional.* The amount of stacks to give. <br>`1` by default.
`[kind]` | number | *Optional.* The [kind](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#StackKind) of item. <br>`Item.StackKind.NORMAL` by default.

<br><br>

<a name="item_take"></a>
```lua
actor:item_take(item, [count], [kind]) -> nil  
```

Takes (removes) stacks of the specified item from the actor.  
  
**Must be called offline or as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`item` | Item | The item to take.
`[count]` | number | *Optional.* The amount of stacks to take. <br>`1` by default.
`[kind]` | number | *Optional.* The [kind](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#StackKind) of item. <br>`Item.StackKind.NORMAL` by default.

<br><br>

<a name="item_count"></a>
```lua
actor:item_count(item, [kind]) -> number  
```

Returns the number of stacks of the specified item the actor has.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`item` | Item | The item to check.
`[kind]` | number | *Optional.* The [kind](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Item#StackKind) of item. <br>`Item.StackKind.NORMAL` by default.

<br><br>

<a name="buff_apply"></a>
```lua
actor:buff_apply(buff, duration, [count]) -> nil  
```

Applies stacks of the specified buff to the actor.  
  
**Must be called offline or as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`buff` | Buff | The buff to apply.
`duration` | number | The duration of the buff (in frames).
`[count]` | number | *Optional.* The amount of stacks to apply. <br>`1` by default.

<br><br>

<a name="buff_apply_local"></a>
```lua
actor:buff_apply_local(buff, duration, [count]) -> nil  
```

Applies stacks of the specified buff to the actor.  
  
Application is not synced, and should be used for  
buffs that have `client_handles_removal` as `true`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`buff` | Buff | The buff to apply.
`duration` | number | The duration of the buff (in frames).
`[count]` | number | *Optional.* The amount of stacks to apply. <br>`1` by default.

<br><br>

<a name="buff_remove"></a>
```lua
actor:buff_remove(buff, [count]) -> nil  
```

Removes stacks of the specified buff from the actor.  
  
Removal is *not* synced if the buff's `client_handles_removal` is `true`.  
  
**Must be called offline or as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`buff` | Buff | The buff to remove.
`[count]` | number | *Optional.* The amount of stacks to remove. <br>`1` by default.

<br><br>

<a name="buff_remove_local"></a>
```lua
actor:buff_remove_local(buff, [count]) -> nil  
```

Removes stacks of the specified buff from the actor.  
  
Removal is not synced, and should be used for  
buffs that have `client_handles_removal` as `true`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`buff` | Buff | The buff to remove.
`[count]` | number | *Optional.* The amount of stacks to remove. <br>`1` by default.

<br><br>

<a name="buff_count"></a>
```lua
actor:buff_count(buff) -> number  
```

Returns the number of stacks of the specified buff the actor has.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`buff` | Buff | The buff to check.

<br><br>

<a name="buff_get_time"></a>
```lua
actor:buff_get_time(buff) -> number  
```

Returns the remaining duration (in frames) of the specified buff the actor has.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`buff` | Buff | The buff to check.

<br><br>

<a name="buff_set_time"></a>
```lua
actor:buff_set_time(buff, duration) -> number  
```

Sets the remaining duration (in frames) for a specified buff that the actor has.  
Does nothing if the actor does not have the buff.  
  
**Must be called offline or as host.**  

**Parameters**  
Parameter | Type | Description
| - | - | -
`buff` | Buff | The buff to set.
`duration` | number | The duration of the buff (in frames).

<br><br>

<a name="buff_set_time_local"></a>
```lua
actor:buff_set_time_local(buff, duration) -> number  
```

Sets the remaining duration (in frames) for a specified buff that the actor has.  
Does nothing if the actor does not have the buff.  
  
This is not synced, and should be used for  
buffs that have `client_handles_removal` as `true`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`buff` | Buff | The buff to set.
`duration` | number | The duration of the buff (in frames).

<br><br>

<a name="equipment_get"></a>
```lua
actor:equipment_get() -> Equipment or nil  
```

Returns the actor's current equipment.  

**Parameters**  
None

<br><br>

<a name="equipment_set"></a>
```lua
actor:equipment_set(equip) -> nil  
```

Sets the actor's equipment.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`equip` | Equipment | The equipment to set. <br>If `-1`, removes equipment.

<br><br>

---

## Instance Methods (ActorSkill)  

<a name="get_active_skill"></a>
```lua
actor:get_active_skill(slot) -> ActorSkill  
```

Returns the active [ActorSkill](https://github.com/ReturnsAPI/ReturnsAPI/wiki/ActorSkill) in the specified slot.  
This will be the same as `get_default_skill` if there are currently no overrides.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to get from.

<br><br>

<a name="get_default_skill"></a>
```lua
actor:get_default_skill(slot) -> ActorSkill  
```

Returns the default ActorSkill in the specified slot.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to get from.

<br><br>

<a name="set_default_skill"></a>
```lua
actor:set_default_skill(slot, skill) -> nil  
```

Sets the default skill for the specified slot.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to set to.
`skill` | Skill | The skill to set.

<br><br>

<a name="add_skill_override"></a>
```lua
actor:add_skill_override(slot, skill, [priority]) -> nil  
```

Adds an overriding ActorSkill with the Skill `skill` to the specified slot.  
  
If there are multiple active overrides, the one with the highest  
priority (and most recently added) will become the new active skill.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to add to.
`skill` | Skill | The skill to add.
`[priority]` | number | *Optional.* The priority value of the override. <br>`-1` by default.

<br><br>

<a name="remove_skill_override"></a>
```lua
actor:remove_skill_override(slot, skill, [priority]) -> nil  
```

Removes an overriding ActorSkill with the Skill `skill` from the specified slot.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to remove from.
`skill` | Skill | The skill to remove.
`[priority]` | number | *Optional.* The priority value of the override. <br>If given, the ActorSkill must have the same priority to be removed.

<br><br>

<a name="get_all_skills"></a>
```lua
actor:get_all_skills(slot) -> table  
```

Returns a table of all ActorSkills in the specified slot.  
The first element will always be `default_skill`.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`slot` | number | The [slot](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Skill#slot) to remove from.

<br><br>

---

## Skill/State-related game functions for actors  

TODO desc.  

<br><br>

<a name="skill_util_fix_hspeed"></a>
```lua
actor:skill_util_fix_hspeed() -> nil  
```

desc.  

**Parameters**  
None

<br><br>

<a name="skill_util_apply_friction"></a>
```lua
actor:skill_util_apply_friction() -> nil  
```

desc.  

**Parameters**  
None

<br><br>

<a name="skill_util_exit_state_on_anim_end"></a>
```lua
actor:skill_util_exit_state_on_anim_end() -> nil  
```

Exits the current state once `image_index` reaches the last frame of the current animation.  

**Parameters**  
None