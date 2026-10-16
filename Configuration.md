## Unified Configuration System

If you create your mod with our [Mod Generator](https://crystalnest.it/#/generator), a configuration example using Cobweb system will already be included!

Cobweb provides three different classes depending on the side you wish to register your configuration on: `CommonConfig`, `ClientConfig`, and `ServerConfig`. However, it's highly suggested that you only use the `CommonConfig`.

A simple configuration class looks like this:

<details>
  <summary>Simple configuration class</summary>

```java
import it.crystalnest.cobweb.api.config.CommonConfig;
import net.neoforged.neoforge.common.ModConfigSpec;

public final class ModConfig extends CommonConfig {
  /**
   * Register your configuration within Cobweb system.
   */
  public static final ModConfig CONFIG = register(Constants.MOD_ID, ModConfig::new);

  /**
   * Config example value.
   * Make it private but not final.
   */
  private ModConfigSpec.BooleanValue example;

  private ModConfig(ModConfigSpec.Builder builder) {
    super(builder);
  }

  /**
   * This is the way to read any configuration value you declared within your config.
   *
   * @return the value of {@link #example} as read from the configuration file.
   */
  public static Boolean getExample() {
    return CONFIG.example.get();
  }

  /**
   * Define all your configuration items here.
   * Make sure you define all of your configuration items declared above, otherwise you will get a NPE!
   */
  @Override
  protected void define(ModConfigSpec.Builder builder) {
    example = builder.comment(" Config example value").define("example", true);
  }
}
```
</details>

And then it needs to be registered within the game:

<details>
  <summary>Configuration registration</summary>

```java
public final class CommonModLoader {
  private CommonModLoader() {}

  /**
   * Register your configuration here.
   */
  public static void init() {
    ModConfig.CONFIG.register();
  }
}
```
</details>

That's it! You now have a working configuration for your end users to tweak!  
To learn how to define your configuration values, refer to the [NeoForge configuration documentation](https://docs.neoforged.net/docs/misc/config/#configvalue), as this system is built upon it.
