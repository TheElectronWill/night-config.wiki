# FileConfig
NightConfig offers you the powerful class `FileConfig` that represents one configuration file.

## Initialization
The easiest way to get an instance of `FileConfig` is to use the static method `FileConfig.of(file)`:
```java
File configFile = new File("path/to/config.json");
FileConfig config = FileConfig.of(configFile);

// Shortcut:
FileConfig config = FileConfig.of("path/to/config.json");
```

## Reading
For now, your FileConfig is empty. To read the file, simply call `load()`:
```java
config.load(); // Reads the config file into the FileConfig object
```
You can also use `load()` to **re**load the configuration later.

## Writing
You can request your configuration to be written with `save()`. By default, it only **requests** the writing, which is done in the background. Therefore, the `save()` method doesn't block.

To ensure that no data is lost, you should `close()` the FileConfig before stopping your program. This ensures that all loading operations have completed, and release the resources associated with the configuration (ie the opened file).
```java
config.save(); // Saves in the background, doesn't block (by default - this can be changed)

// When you don't need the configuration anymore:
config.close();
```

 