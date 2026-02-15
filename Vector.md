This is a simple implementation for 2D vectors.  

```lua
-- Some operations may not be exact due to floating-point errors.

-- New
local v1 = Vector()         -- Error; use Vector.ZERO for <0, 0>
local v2 = Vector(1, 1)     -- <1, 1>

-- Clone
local v3 = Vector(v2)       -- <1, 1>

-- x and y
print(v2.x, v2.y)           -- 1, 1
v2.x = 4
v2.y = 6
print(v2)                   -- <4, 6>

-- Length and direction
-- Setting these modifies the vector directly
print(v3.length)            -- 1.4142135623731
print(v3.direction)         -- 315  (degrees)
v3.length = 1               -- <0.70710678118655, 0.70710678118655>
v3.direction = 180          -- <-1, 0>

-- Operations
local v4 = Vector(1, 2)     -- <1, 2>
local v5 = Vector(3, 4)     -- <3, 4>
print(v4 == v5)             -- false
print(v4 + v5)              -- <4, 6>
print(v4 - v5)              -- <-2, -2>
print(v4 * v5)              -- 11  (dot product)

-- Scalar operations
print(v4 * 2)               -- <2, 4>
print(v4 / 2)               -- <0.5, 1>

-- Negation
print(-v4)                  -- <-1, -2>

-- Methods
local v6 = v2:normalized()  -- v6 = <0.55470019622523, 0.83205029433784>
local v7 = v3:rotated(180)  -- v7 = <1, 0>

-- Constants
print(Vector.ZERO)          -- <0, 0>
print(Vector.ONE)           -- <1, 1>
print(Vector.LEFT)          -- <-1, 0>
print(Vector.RIGHT)         -- <1, 0>
print(Vector.UP)            -- <0, -1>
print(Vector.DOWN)          -- <0, 1>
print(Vector.HUGE)          -- <inf, inf>
```  
  
<br><br>

---