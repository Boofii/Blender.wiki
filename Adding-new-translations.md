To add your own translations, you need to create a new file inside of your mod's directory, the file's extension has to be .json

The method: `LocalizationPatcher.RegisterLocalization(new Identifier("ModName", "Path\\To\\File.json"));` will register your localization file.

After calling that method in your mod initializer, create the actual file in the path determined by your Identifier.
Here is an example of how that file should look like:
```
[
   {
      "key":"charm_float_name",
      "category":"EquipCategoryBackTitle",
      "translations":{
         "English":{
            "text":"FLOAT"
         },
         "SpanishSpain":{
            "text":"FLOTE"
         },
         "Russian":{
            "text":"поплавок"
         }
      }
   },
   {
      "key":"charm_float_subtext",
      "category":"EquipCategoryBackSubtitle",
      "translations":{
         "English":{
            "text":"Fall Slowly"
         },
         "SpanishSpain":{
            "text":"Caer Lentamente"
         },
         "Russian":{
            "text":"Медленное падение"
         }
      }
   },
   {
      "key":"charm_float_description",
      "category":"EquipCategoryBackDescription",
      "translations":{
         "English":{
            "text":"Allows you to fall much slower when holding jump."
         },
         "SpanishSpain":{
            "text":"Te deja caer muy lento mientras pulsas saltar."
         },
         "Russian":{
            "text":"Вы падаете гораздо медленнее когда удерживаете прыжок."
         }
      }
   }
]
```
The structure should be a json array that contains object, those objects must contain a key field, a category field and a translations dictionary.
Here is a list of languages you can use taken from the `Localization.Languages` enum:
```
		English,
		French,
		Italian,
		German,
		SpanishSpain,
		SpanishAmerica,
		Korean,
		Russian,
		Polish,
		PortugueseBrazil,
		Japanese,
		SimplifiedChinese
```

Now when Cuphead's Localization initializes, you should be able to use your new localization by calling for `Localization.Translate("your_key");`
If you need to translate custom charms, the keys have to be the same as above with the correct charm id. The game will not detect them as charm translations otherwise.