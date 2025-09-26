You can create a folder called `language` (case-insensitive) containing  
Lua files that will automatically be loaded in with the base language file.  
  
A file should return a translation token table,  
and should either be named `<language>.lua` or in a folder/subfolder `<language>`.  
  
Example:  
```lua  
-- Example paths:  
-- language/english.lua  
-- language/english/myTranslations.lua  
-- language/english/subfolder/myTranslations.lua  
-- language/folder/subfolder/english/myTranslations.lua  
  
return {  
    item = {  
        myItem = {  
            name        = "My Item",  
            pickup      = "A cool item!",  
            description = "Does something really cool.",  
            destination = "A place",  
            date        = "A time",  
            story       = "I found it on the ground.",  
            priority    = "Standard"  
        }  
    },  
  
    skill = {  
        mySkill = {  
            name        = "My Skill",  
            description = "Pew pew"  
        }  
    }  
}  
```  
  
<br><br>

---

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Language#static-methods)  
  * [`Language.translate_token`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Language#translate_token)  
  * [`Language.register_autoload`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Language#register_autoload)  

<br><br>

---

## Static Methods  

<a name="translate_token"></a>
```lua
Language.translate_token(token) -> string  
```

Returns the actual text of the localization token in the current language,  
or `token` if none is found.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`token` | string | The localization token (e.g., `item.barbedWire.name`)

<br><br>

<a name="register_autoload"></a>
```lua
Language.register_autoload(env) -> string  
```

Registers a mod to autoload language files in a `language` (case-insensitive) folder.  
  
Automatically called on `.auto()` import.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`env` | table | The environment table of the mod to register.