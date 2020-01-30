## Gradle with Fabric
#### Adding it with Gradle
```groovy
dependencies {
    [...]
    modApi 'me.shedaniel.cloth:config-2:ABC'
}
```
Replace ABC with the version of Cloth Config desired, the versions of Cloth Config can be found at [CurseForge](https://www.curseforge.com/minecraft/mc-mods/cloth-config/files).

#### Jar In Jar Cloth Config
```groovy
dependencies {
    [...]
    include 'me.shedaniel.cloth:config-2:ABC'
}
```
This will tell Loom to add Cloth Config into the jar built so the users won't have to download Cloth Config to use your mod.
## Gradle with Forge
You will have to use [jitpack](https://jitpack.io/#shedaniel/ClothConfig)