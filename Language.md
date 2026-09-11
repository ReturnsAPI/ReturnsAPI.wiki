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
  
---  
  
`gm.translate(token, ...)` will return the actual text of the localization token in the current language.  
If the token's actual text has instances of `%s`, they will be replaced with the variable arguments in order.  
  
E.g.,  
```lua  
-- "foo.bar.baz" maps to "Hello %s!" in the language file.  
  
gm.translate("foo.bar.baz", "world")    --> "Hello world!"  
```  
  
<br><br>

---

* [**Static Methods**](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Language#static-methods)  
  * [`Language.register_autoload`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Language#register_autoload)  
  * [`Language.load_from_folder`](https://github.com/ReturnsAPI/ReturnsAPI/wiki/Language#load_from_folder)  

<br><br>

---

## Static Methods  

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

<br><br>

<a name="load_from_folder"></a>
```lua
Language.load_from_folder(folder_path) -> nil  
```

Loads language files from the specified folder  
  
Use this when language needs to be applied to content which is generated post initilization.  

**Parameters**  
Parameter | Type | Description
| - | - | -
`folder_path` | string | The language folder to load.