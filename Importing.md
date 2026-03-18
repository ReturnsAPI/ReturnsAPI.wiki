`.auto()` and `.setup()` have optional properties you can pass in a table.

<br>

### `.auto()`  
```lua
mods["ReturnsAPI-ReturnsAPI"].auto{
    namespace   = "myMod",  -- Required. The namespace by which your mod is identified for custom content, etc.
    mp          = true      -- Optional. Mark your mod as safe to use online
}
```

<br>

### `.setup(env, namespace)`  
Property | Type | Description
| - | - | -
`env` | table | The ENV table of your mod. <br>Used to get and store `"!guid"` and `"!plugins_mod_folder_path"` values. <br>Pass `nil` to autoget your ENV.  
`namespace` | string | The namespace by which your mod is identified for custom content, etc.