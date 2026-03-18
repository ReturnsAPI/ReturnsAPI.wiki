Documentation for ReturnsAPI.  

Include `ReturnsAPI-ReturnsAPI-0.1.51` as a dependency in `manifest.json`, and import it with:  
```lua
-- Automatically adds class references directly to your mod,
-- and performs other actions (such as autoregistering for language loading)
mods["ReturnsAPI-ReturnsAPI"].auto{
    namespace = "myMod"
}

-- or

-- Stores class references in a variable
local RAPI = mods["ReturnsAPI-ReturnsAPI"].setup(nil, "myMod")

-- See the Importing page for additional properties you can pass:
-- https://github.com/ReturnsAPI/ReturnsAPI/wiki/Importing
```

Changelog can be found [here](https://github.com/ReturnsAPI/ReturnsAPI/blob/main/CHANGELOG.md).

### For new modders  
- Check out this [guide](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Creating-a-mod)  
- Download and import both [GlobalExtensions and ObjectBrowser](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/tree/main/_ObjectBrowser) (by [AndreLouisIssa](https://github.com/AndreLouisIssa)) if you want to see variables, vanilla functions, etc.  
  - **Important**: The **Mod name**s *must* be `GlobalExtensions` and `ObjectBrowser`, and the **Author** *must* be `ReturnOfModding` for both.
- You can also view the source for the game itself via [UndertaleModTool](https://github.com/UnderminersTeam/UndertaleModTool).
  - The VM build needed for this can be accessed on its branch on Steam with the code `wvc3298vnv23871`.
    - Note that the modloader itself will not work with this build; you should copy the `data.win` from the branch and then switch back.
- Feel free to inspect the source code of existing mods to see how they do things.

---

Pages are generated using a custom docs parser, so do not edit them on GitHub manually; your changes will be replaced.  
(The exception of course are pages that don't have a Lua file, such as a general help page.)