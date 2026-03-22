`.auto()` and `.setup()` have optional properties you can pass in a table.

<br>

### `.auto()`  
```lua
mods["ReturnsAPI-ReturnsAPI"].auto{
    namespace   = "myMod",  -- The namespace by which your mod is identified for custom content, etc.
    mp          = true      -- Mark your mod as safe to use online
}
```

<br>

### `.setup([env], [namespace]) -> table, string`  
Returns a table containing the API, and the namespace used.  
Property | Type | Description
| - | - | -
`[env]` | table | The ENV table of your mod. <br>Used to get and store `"!guid"` and `"!plugins_mod_folder_path"` values. <br>If `nil`, autogets your ENV.  
`[namespace]` | string | The namespace by which your mod is identified for custom content, etc.