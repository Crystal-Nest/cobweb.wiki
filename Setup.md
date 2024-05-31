## Add as a dependency

Cobweb also supports a multiloader environment, such as [Cobweb Mod Template](https://github.com/crystal-nest/cobweb-mod-template) or [Jared's MultiLoaderTemplate](https://github.com/jaredlll08/MultiLoader-Template).  
If you're not using a multiloader environment, just follow the instructions for the root `build.gradle` and your specific loader.

To add this mod as a dependency, add the following to your root `build.gradle`:
```groovy
repositories {
  maven {
    name = "Crystal Nest"
    url = "https://maven.crystalnest.it"
  }
}
```

<details> 
  <summary>Title</summary>
  Content
</details>

```groovy
dependencies {
  // Common
  implementation "it.crystalnest:cobweb-common:${minecraft_version}-${cobweb_version}"
  // Fabric
  modImplementation "it.crystalnest:cobweb-fabric:${minecraft_version}-${cobweb_version}"
  // NeoForge
  implementation "it.crystalnest:cobweb-neoforge:${minecraft_version}-${cobweb_version}"
  // Forge
  implementation fg.deobf("it.crystalnest:cobweb-forge:${minecraft_version}-${cobweb_version}")
}
```