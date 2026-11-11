## Resource packs

Use `DataPack` for server data and `AssetPack` for client assets. Both registrars are available in common code on Fabric and NeoForge. A registered pack has its own selection entry and can contain bundled files, generated files, or both.

Put bundled files under the pack's root:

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
These roots are fixed. Cobweb uses the native selection IDs `mod/<mod_id>:datapack/<pack_path>` and `mod/<mod_id>:texturepack/<pack_path>`, whether or not the pack has callbacks.

Register your packs during mod initialization:

```java
import it.crystalnest.cobweb.api.pack.PackActivation;
import it.crystalnest.cobweb.api.pack.AssetPack;
import it.crystalnest.cobweb.api.pack.DataPack;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.Identifier;
import net.minecraft.server.packs.repository.Pack;

DataPack.registrar(Identifier.fromNamespaceAndPath(Constants.MOD_ID, "extra_recipes"))
  .activation(PackActivation.DEFAULT_ENABLED)
  .register();

AssetPack.registrar(Identifier.fromNamespaceAndPath(Constants.MOD_ID, "alternative_assets"))
  .title(Component.literal("Alternative assets"))
  .position(Pack.Position.TOP)
  .fixedPosition(false)
  .register();
```

`register()` installs and returns the pack. If you want to generate files, add callbacks to that pack during initialization.

| Registrar option | Default | Meaning |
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

Supply a description and supported formats in `pack.mcmeta` or Java. Explicit `description(Component)` and `formats(...)` values replace the corresponding file fields. Use `currentFormat()` to declare the running game's format. `pack.mcmeta` can be omitted when Java supplies the required fields.
The bundled root can also provide `pack.png`, feature flags, filters, and overlay directories. Within one pack, generated files override bundled base files, then active overlays take precedence. Minecraft applies the same native priority between that pack and the rest of the selection. NeoForge's native conditional overlays remain available.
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

### Generating files

Generated files become available at their native loading boundary. Changes to callback inputs can affect the next applicable native load or reload.

```java
var generated = DataPack.registrar(Identifier.parse("example:generated"))
  .description(Component.literal("Generated data"))
  .currentFormat()
  .activation(PackActivation.ALWAYS_ACTIVE)
  .register();

generated.onGenerate(Inputs.NONE, Outputs.of(Output.TAGS), (context, output) -> {
  output.tags(Registries.ITEM).add(
    Identifier.parse("example:kindling"),
    TagEntry.element(Identifier.parse("minecraft:stick"))
  );
});
```

Use `output.registryEntries(definition).put(id, value)` to produce an entry for a [data-pack registry](Registration#data-pack-registries). For assets, `putTranslations` writes a complete language file. Raw text, JSON, binary streams, and codec-based writers let you submit other resources using their native paths. Call `namespaces(...)` on the registrar before generating into additional namespaces.

Use `ResourceKind.json(directory, codec, lifetime, deadline)` to reuse a custom JSON contract. Pass `kind.output()` to `Outputs.of(...)`, submit definitions with `output.put(kind, id, value)`, and read a winning definition with `context.resources().get(kind, id)`.
On the client, `AssetResourceKinds` provides contracts for blockstates, item definitions, particles, atlases, and fonts. It can also submit a model produced by Minecraft's model generation API.

Use `context.data()` for native registry lookups, tag membership, feature flags, structure NBT and completed recipe definitions. Use `context.assets()` for typed sprite and translation reads. A decoded sprite owns its native image and should be closed after use.

`AssetResourceKinds.putSprite` writes a PNG and its optional native animation metadata together. Replacing the sprite with a static one removes a previous helper-owned sidecar from this pack. A separately submitted raw sidecar retains its own precedence. Use `putSound` to include encoded Ogg audio and `putSoundDefinition` to contribute an event to the namespace's `sounds.json`. Each event is replaced as a complete definition, and different event names can be contributed independently.

Each phase runs Preparation, Generation, and Transformation in that order. Use `onPrepare`, `onGenerate`, and `onTransform` to select a stage. The phase can be supplied directly or inferred from declared inputs and outputs. Use `onStage` when Cobweb can also infer the stage. A synchronous callback completes on return. The `Async` methods wait for the returned `CompletionStage<Void>` before advancing beyond that stage.

| Phase | Runs on | Boundary |
| --- | --- | --- |
| `DATA_RESOURCES` | Server full load and reload | Before native tag preparation |
| `STATIC_TAGS_READY` | Server full load | After static tag preparation and before world registries |
| `WORLD_REGISTRIES_READY` | Server full load | After world registries and before dimension registries |
| `WORLD_CONTEXT_READY` | Server full load and reload | Before reloadable registries, with the world context available |
| `RELOADABLE_REGISTRIES_READY` | Server full load and reload | After reloadable registries and before ordinary reload listeners |
| `CLIENT_RESOURCES` | Client initial load and reload | Before native client resource preparation |

`context.resources()` reads the combined native resource view and completed generation visible to the callback. `before` and `after` order generation between packs that have callbacks. The native selected order determines which pack wins a file conflict. If two callbacks in one pack submit the same complete file, the last submission wins. Use explicit tag additions to aggregate tag members.
Full-load output remains available for the lifetime of that world. Deselecting an optional pack removes its files from resource resolution. Reselecting it during the same world restores its original full-load files.

### Dependencies and presentation

A pack's `pack.mcmeta` can declare a logical ID, a version, and requirements on selected packs of the same type or installed mods. A Cobweb registrar provides the logical ID. The registrar's version and requirement lists replace the corresponding file values, and an explicitly empty list clears the file list. Refer to a required pack using `id` or its exact `native_id`.

```json
{
  "pack": {
    "description": "Example add-on",
    "min_format": 121,
    "max_format": 121
  },
  "cobweb": {
    "id": "example:addon",
    "version": "1.0.0",
    "requires": {
      "packs": [
        {"id": "example:base", "version": {"min": "1.0.0", "max_exclusive": "2.0.0"}}
      ],
      "mods": [
        {"id": "cobweb"}
      ]
    }
  }
}
```

At the root of a mod's resources, use `cobweb.requires.data_packs` or `cobweb.requires.asset_packs` to declare what that mod needs. The mod loader supplies the mod's identity and version, so owner-level `id` and `version` are invalid in the mod-root Cobweb section. The Java equivalent is `ModPackRequirements.declare(modId, packType, requirements...)`. Cobweb checks these requirements when Minecraft loads the relevant packs. A required pack must already be selected. Between dynamic packs, a requirement also orders the requiring pack after its dependency during generation.

Registrars accept `presentation(context -> ...)` for a partial title, description, or icon override. Use `PackQuestion.EDITED_SELECTED` to check the editor's proposed selection. `PackIcon.modResource` can read an icon from ordinary mod assets even while the pack is unselected. A callback can leave fields unset to keep their base values. `PackPresentations.refresh()` refreshes the active client editor without a resource reload.

### Caching and export

Callbacks run on each applicable load by default. Call `.cache()` on the callback registration to request reuse when Cobweb can verify its inputs. A pack-local string key allows reuse across launches when the callback and environment can be verified. The cache overloads with a fingerprint function cover additional state that affects output. Cache entries represent the latest successful native load.

Use `PackExports.export(PackQueries.client(), PackReference.logical(id))` for applied assets and `PackQueries.forServer(server)` for applied data. The returned stage completes with the export folder under `cobweb/exports`. Export applied client assets with `/cobweb-export-assets <pack-id>`. The local world owner or a dedicated-server administrator can export an applied data pack with `/cobweb export <pack-id>`.
An export contains the resolved files of that pack, with its active overlays already applied.
