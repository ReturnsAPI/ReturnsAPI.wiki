`.auto()` and `.setup()` have optional properties you can pass in a table.

<br>

### `.auto()`  
```lua
mods["ReturnsAPI-ReturnsAPI"].auto{
    namespace   = "myNamespace",  -- Use a custom namespace instead of "<modAuthor>-<modName>"
    mp          = true            -- Mark your mod as safe to use online
}
```

<br>

### `.setup([env], [namespace])`  
Property | Type | Description
| - | - | -
`[env]` | table | *Optional.* The ENV table of your mod. <br>Used to get and store `"!guid"` and `"!plugins_mod_folder_path"` values.
`[namespace]` | string | *Optional.* The namespace to use instead of `"<modAuthor>-<modName>"`.