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

Static packs let a mod expose bundled data or client assets as separate packs in Minecraft's pack selection menus.
Use `StaticDataPack` for server data and `StaticAssetPack` for client assets, including textures, models, sounds, and translations.
Both builders are available in common code on Fabric and NeoForge.

Put a complete pack, including its `pack.mcmeta`, under the appropriate directory:

```text
resources/
  datapack/
    extra_recipes/
      pack.mcmeta
      data/...
  texturepack/
    alternative_assets/
      pack.mcmeta
      assets/...
```

The identifier namespace is the owning mod ID, and its path is the pack directory below `datapack/` or `texturepack/`.
These roots are fixed; the API does not accept custom resource paths.

Build and register your packs during mod initialization:

```java
import it.crystalnest.cobweb.api.pack.PackActivation;
import it.crystalnest.cobweb.api.pack.fixed.StaticAssetPack;
import it.crystalnest.cobweb.api.pack.fixed.StaticDataPack;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.Identifier;
import net.minecraft.server.packs.repository.Pack;

StaticDataPack.builder(Identifier.fromNamespaceAndPath(Constants.MOD_ID, "extra_recipes"))
  .activation(PackActivation.DEFAULT_ENABLED)
  .build()
  .register();

StaticAssetPack.builder(Identifier.fromNamespaceAndPath(Constants.MOD_ID, "alternative_assets"))
  .title(Component.literal("Alternative assets"))
  .position(Pack.Position.TOP)
  .fixedPosition(false)
  .build()
  .register();
```

`build()` creates an immutable definition without loading resources or registering the pack.
Call `register()` explicitly on the result. If registration should depend on another mod being installed, perform that check in your initialization code.

| Builder option | Default | Meaning |
| --- | --- | --- |
| `title(Component)` | Generated translatable title | Display title; pass `Component.literal(...)` for literal text. |
| `title(String)` | Generated translatable title | Treats the string as a translation key, using `Component.translatable(...)`. |
| `activation(PackActivation)` | `DEFAULT_DISABLED` | Initial optional selection or required activation. |
| `position(Pack.Position)` | `TOP` | Initial top/bottom placement, including automatic first-time enabling. |
| `fixedPosition(boolean)` | `false` | Anchors the pack in the native top/bottom group in the selection UI. |
| `source(PackSource)` | `BUILT_IN` | Native source label and behavior, independently of initial activation. |

The default title keys are `datapack.<mod_id>.<pack_path>` and `texturepack.<mod_id>.<pack_path>`.
For example, `example:extra_recipes` produces `datapack.example.extra_recipes`:

```json
{
  "datapack.example.extra_recipes": "Extra recipes",
  "texturepack.example.alternative_assets": "Alternative assets"
}
```

Descriptions, supported formats, overlays, and other metadata stay in `pack.mcmeta` and use Minecraft's native rules.
Descriptions may be literal or translatable components. Vanilla overlays are supported on both loaders; NeoForge's metadata extensions retain their native behavior.
Metadata is read during repository discovery; rejected metadata produces native diagnostics and the pack is omitted.

#### Activation and position

| Activation | Behavior |
| --- | --- |
| `DEFAULT_DISABLED` | Optional and initially disabled. |
| `DEFAULT_ENABLED` | Optional and initially enabled. Users can disable it. |
| `ALWAYS_ACTIVE` | Required. Users cannot disable it, including through `/datapack disable`. |

Activation and position are independent: an always-active pack can still be moved, and an optional pack can have a fixed position.
Fixed position means the top or bottom group, not an arbitrary numbered slot or a unique first/last position.
Explicit data-pack ordering commands retain their native behavior.

Optional defaults apply when a pack is first encountered; later launches preserve the user's selection and order.
Changing an optional default does not override that choice. A pack changed from always active to optional remains enabled until the user disables it.
If a pack disappears for a launch and is later added back, its declared default applies again.
Data-pack selections are saved per world, while asset-pack selections are saved in client options.
Native feature-flag requirements and compatibility handling remain in effect.

### Dynamic resource packs

The API for dynamic resource packs is currently unstable and subject to breaking changes.  
The feature offered is currently incomplete, allowing to define dynamic data packs that contain tags only.  
More will come in the future, including support for dynamic resource packs, and many more features, but there is no ETA at the moment.
