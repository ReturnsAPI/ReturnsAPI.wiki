A native implementation of RoRR's `stopwatch` system.  
Does not run while paused in a singleplayer run.  

```lua
local timer  = Timer(60)  -- Default duration of 0 frames
local timer2 = Timer()    -- Default duration of 60 frames

timer:start()             -- Start the timer at last set duration (in this case, 60 frames)
timer2:start(60)          -- Start the timer at 60 frames; overwrites last set duration

timer:stop()              -- Stop the timer

timer.duration            -- Last set duration
timer.time_left           -- (Read-only) Time left in frames; can be a negative value (which means "time elapsed since end time")
timer.finished            -- (Read-only) `true` if timer has finished
```
  
<br><br>

---