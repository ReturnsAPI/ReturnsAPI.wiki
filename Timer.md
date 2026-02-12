A native implementation of RoRR's `stopwatch` system.  
Does not run while paused in a singleplayer run.  

```lua
local timer  = Timer(60)         -- Create a new timer that has a "last set duration" of 60 frames
local timer2 = Timer(60, true)   -- If second arg is `true`, autostarts the timer on creation

timer:start()             -- Start the timer at last set duration (in this case, 60 frames)
timer:start(30)           -- Start the timer at 30 frames; overwrites last set duration

timer:stop()              -- Stop the timer

timer.duration            -- Last set duration
timer.time_left           -- (Read-only) Time left in frames; can be a negative value (which means "time elapsed since end time")
timer.finished            -- (Read-only) `true` if timer is finished
```
  
<br><br>

---