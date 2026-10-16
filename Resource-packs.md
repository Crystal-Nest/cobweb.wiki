## Static & Dynamic resource packs

What are static and dynamic resource packs?  
Resource packs are either texture packs or data packs.  
**Static** and **Dynamic** refer to the way they are defined, either via files (_can't change at runtime, static_) or via code (_can change at runtime, dynamic_).

Here is a table for an easy comparison between different types of resource packs:

|                            |    Mod resource pack     |                          Static resource pack                          |       Dynamic resource pack       | External resource pack |
|----------------------------|:------------------------:|:----------------------------------------------------------------------:|:---------------------------------:|:----------------------:|
| **Shipped with your mod**  |          ✔️ Yes          |                                 ✔️ Yes                                 |              ✔️ Yes               |          ❌ No          |
| **Toggleable by the user** |           ❌ No           |                 Customizable <br/> (_default_ ✔️ Yes)                  | Customizable<br/>(_default_ ❌ No) |         ✔️ Yes         |
| **Definition**             | 📁 `resources` directory | 📁 `resources` directory and <br/> 👨‍💻 single line code registration |            👨‍💻 Code             |      📦 External      |
| **Can change at runtime**  |           ❌ No           |                                  ❌ No                                  |              ✔️ Yes               |          ❌ No          |

"Mod resource packs" here refers to the assets typically stored in a mod's `resources` directory.  
"External resource packs", instead, denote the traditional, standalone packs that are installed separately from the mod.

### Static resource packs

There is a dedicated API to add static resource packs within your mod.  
To use it, simply do the following steps:

0. As you would for an external resource pack, create all the files and put them under a single directory.   
   Make sure the name of this directory conforms to Minecraft `Identifier` standards.
1. In your `pack.mcmeta`, make sure to define the `"description"` field as a [translatable text](https://minecraft.wiki/w/Raw_JSON_text_format#Translated_Text).  
   The translation key can be whatever you want, but it's recommended to use `datapack.mod_id.custom_data_pack.description` or `texturepack.mod_id.custom_texture_pack.description`, depending on your resource pack type.
2. Put your resource pack under either `resources/datapack/` or `resources/texturepack/`, depending on your resource pack type.
3. Register your resource pack as follows:  
   ```java
     import net.minecraft.resources.Identifier;
     import it.crystalnest.cobweb.api.pack.fixed.StaticDataPack;
     import it.crystalnest.cobweb.api.pack.fixed.StaticTexturePack;
     import net.minecraft.server.packs.repository.PackSource;
     import net.minecraft.server.packs.repository.Pack;

     public final class CommonModLoader {
       private CommonModLoader() {}

       public static void init() {
         // Register your static data pack.
         new StaticDataPack(
           Identifier.fromNamespaceAndPath(Constants.MOD_ID, "custom_data_pack"), // Use your mod ID and the correct directory name.
           PackSource.FEATURE, // Resource pack source type, defaults to BUILT_IN if omitted.
           Pack.Position.TOP, // Resource pack default position, either TOP (highest priority) or BOTTOM (lowest priority).
           false // Whether the resource pack is always active (can't be toggled on or off). Defaults to false (toggleable) if omitted.
         ).register();

         // Register your static texture pack.
         new StaticTexturePack(
           Identifier.fromNamespaceAndPath(Constants.MOD_ID, "custom_texture_pack"), // Use your mod ID and the correct directory name.
           PackSource.FEATURE, // Resource pack source type, defaults to BUILT_IN if omitted.
           Pack.Position.TOP, // Resource pack default position, either TOP (highest priority) or BOTTOM (lowest priority).
           false // Whether the resource pack is always active (can't be toggled on or off). Defaults to false (toggleable) if omitted.
         ).register();
       }
     }
   ```
4. Add the localization for your resource pack name and description:
   ```jsonc
   {
     "datapack.mod_id.custom_data_pack": "Custom data pack",
     "datapack.mod_id.custom_data_pack.description": "Custom data pack description",
     "texturepack.mod_id.custom_texture_pack": "Custom texture pack",
     "texturepack.mod_id.custom_texture_pack.description": "Custom texture pack description"
   }
   ```

That's it! Now, if you open the data pack or texture pack selection menu, you'll see your resource pack there as if it was an external one!

### Dynamic resource packs

The API for dynamic resource packs is currently unstable and subject to breaking changes.  
The feature offered is currently incomplete, allowing to define dynamic data packs that contain tags only.  
More will come in the future, including support for dynamic resource packs, and many more features, but there is no ETA at the moment.
