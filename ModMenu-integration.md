Now, you've created your config screen, you may want to add it to [modmenu](https://www.curseforge.com/minecraft/mc-mods/modmenu).

### Adding modmenu with Gradle
```groovy
dependencies {
    [...]
    modImplementation 'io.github.prospector:modmenu:ABC'
}
```
Replace ABC with the version of Cloth Config desired, the versions of Cloth Config can be found at [CurseForge](https://www.curseforge.com/minecraft/mc-mods/modmenu/files) or [Maven](https://maven.fabricmc.net/io/github/prospector/modmenu/).

### Creating the modmenu entrypoint
Create a class that is implementing `ModMenuApi`
```java
public class ExampleModMenuIntegration implements ModMenuApi {
    @Override
    public String getModId() {
        return "examplemod";
    }
}
```

***

Override the config screen method to provide our screen.
```java
public class ExampleModMenuIntegration implements ModMenuApi {
    @Override
    public Function<Screen, ? extends Screen> getConfigScreenFactory() {
        return parent -> {
            // Return the screen here with the one you created from Cloth Config Builder
        };
    }
}
```

***

Add your entrypoint to `fabric.mod.json`.
```json
"entrypoints": {
    "modmenu": [
        "full.path.to.ExampleModMenuIntegration"
    ]
}
```

***

Tada! Launch minecraft and see your config screen in action!