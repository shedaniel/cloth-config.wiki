It is common practice to create a new config screen builder every time you open the config menu.

Call `ConfigBuilder.create()` to create a new config builder, from there you can set the background, create new categories, disable smooth scrolling and much more.

***

```java
ConfigBuilder builder = ConfigBuilder.create()
        .setParentScreen(parent)
        .setTitle("title.examplemod.config");
```

Parent Screen is the screen when the user clicks done or cancel, you should put the current screen as the parent screen.

The title will be automatically translated to the language the user selects, make sure you localize the language in the language file.

### Setting the saving runnable
You should save the config to the config file here.
```java
[...]
builder.setSavingRunnable(() -> {
    // Serialise the config into the config file. This will be called last after all variables are updated.
});
```

### Adding a category
**NOTE: Category Tabs are shown ONLY when you have more than 1 category.**

You can create a new category by calling `getOrCreateCategory` with the builder:
```java
[...]
ConfigCategory general = builder.getOrCreateCategory("category.examplemod.general");
```
The category key will be ignored if you only have 1 category created, so you can choose to put a dummy placeholder into the category key instead of giving the category a name.

### Adding an option into the category
You can create options easily with the help of `ConfigEntryBuilder`, firstly create a new `ConfigEntryBuilder`:
```java
[...]
ConfigEntryBuilder entryBuilder = builder.entryBuilder();
```

***

There is a lot of default provided option types that you can choose from, here is an example of adding a new String text field.
```java
[...]
general.addEntry(entryBuilder.startStrField("option.examplemod.optionA", currentValue)
        .setDefaultValue("This is the default value") // Recommended: Used when user click "Reset"
        .setTooltip("This option is awesome!") // Optional: Shown when the user hover over this option
        .setSaveConsumer(newValue -> currentValue = newValue) // Recommended: Called when user save the config
        .build()); // Builds the option entry for cloth config
```
`currentValue` should be the field holding the value of the option, and the save consumer will save it back when the config is saved.

### Building the end product and showing it to the world!
Here is how you can get the finished screen from the builder.
```java
[...]
Screen screen = builder.build();
```

***

And you can show it to the player like this:
```java
[...]
MinecraftClient.getInstance().openScreen(screen);
```