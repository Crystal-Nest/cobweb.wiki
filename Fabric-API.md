## Registering system

WIP

Forge and NeoForge offer systems to simplify the registration of game objects like items, blocks, entity types, etc.  
Fabric lacks this functionality, so Cobweb aims to bridge this gap and provide feature parity.

### `RegisterProvider`

The RegisterProvider is the core of this system, as it allows you to create a Register instance for each different Minecraft `Registry`.

```java
public class ModLoader implements ModInitializer {
  /**
   * This is your unique Register Provider.
   * There must be only one per mod, and it must be created as a public static final property in your ModLoader class.
   */
  public static final RegisterProvider REGISTER_PROVIDER = new RegisterProvider(Constants.MOD_ID);

  @Override
  public void onInitialize() {
    CommonModLoader.init();
  }
}
```

### `Register`

Once you've setup your `RegisterProvider`, you can get a `Register` instance for any Minecraft `Registry` you need.  
The suggested convention is to create a `-Registry` class where you get the specific `Register` instance for the kind of objects you register there.  
This helps keep your code base organized and decoupled.

Below we provided an example for registering `Item`s, `ItemGroup`s (creative inventory tabs), and `EntityType`s.

```java
public final class EntityRegistry {
  /**
   * Get the Register for EntityTypes.
   */
  private static final Register<EntityType<?>> ENTITY_REGISTER = ModLoader.REGISTER_PROVIDER.of(BuiltInRegistries.ENTITY_TYPE);

  /**
   * Create the singleton instance for your custom EntityType.
   */
  public static final EntityType<MyEntity> MY_ENTITY = FabricEntityTypeBuilder.create(MobCategory.MONSTER, MyEntity::new).build();

  private EntityRegistry() {}

  public static void register() {
    ENTITY_REGISTER.apply("entity_id", MY_ENTITY);
  }
}
```

```java
public final class ItemRegistry {
  /**
   * Get the Register for Items.
   */
  private static final Register<Item> ITEM_REGISTER = ModLoader.REGISTER_PROVIDER.of(BuiltInRegistries.ITEM);
  /**
   * Get the Register for ItemGroups.
   */
  private static final Register<ItemGroup> GROUP_REGISTER = ModLoader.REGISTER_PROVIDER.of(BuiltInRegistries.ITEM_GROUP);

  /**
   * Create the singleton instance for your custom Item.
   */
  public static final MyItem MY_ITEM = new MyItem();
  /**
   * Create the singleton instance for your custom Entity spawn egg.
   */
  public static final Item MY_ENTITY_EGG = new SpawnEggItem(EntityRegistry.MY_ENTITY, 0xDD4477, 0x909733, new FabricItemSettings());

  /**
   * Create the singleton instance for your custom ItemGroup.
   */
  public static final ItemGroup MY_GROUP = FabricItemGroup.builder()
    .entries((features, output) -> {
      output.add(MY_ITEM);
      output.add(MY_ITEM);
    })
    .build();

  private ItemRegistry() {}

  public static void register() {
    ITEM_REGISTER.apply("item_id", MY_ITEM);
    GROUP_REGISTER.apply("group_id", MY_GROUP);
  }
}
```

```java
// In your ModLoader class...

@Override
public void onInitialize() {
  CommonModLoader.init();
  EntityRegistry.register();
  ItemRegistry.register();
}
```