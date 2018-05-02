# FileConfig Basics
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
// Reads the config file into the FileConfig object
// By default, this replaces the content of the configuration
config.load(); 
```
You can also use `load()` to **re**load the configuration later.

## Writing
You can request your configuration to be written with `save()`. By default, it only **requests** the writing, which is done in the background. Therefore, the `save()` method doesn't block.

To ensure that no data is lost, you should `close()` the FileConfig before stopping your program. This ensures that all writing operations have completed, and release the resources associated with the configuration (in particular, it closes the file).
```java
// Saves in the background, returns immediately without blocking (by default - this can be changed):
config.save();

// When you don't need the configuration anymore:
config.close();
```

 # Parsers & Writers
A FileConfig is linked to one and only one configuration file. If you want more freedom, you can use `ConfigParser`s and `ConfigWriter`s to parse/write any configuration from/to any file.

## ConfigParser
### Parsing to a new configuration
Get a `ConfigParser` from a `ConfigFormat` and use the `parse(input)` method to create a new configuration with the read data. You can provide a String, a Reader, an InputStream, a File or an URL.
```java
ConfigFormat<?,?,?> jsonFormat = JsonFormat.fancyInstance();
ConfigParser<?,?> jsonParser = jsonFormat.createParser();
Config c = jsonParser.parse("{\"key\":\"value\", \"key2\":123}");
```

### Parsing to an existing configuration
Use the overloaded method `parse(input, destination, parsingMode)` to put the parsed data into an existing configuration.

The `parsingMode` parameter defines how the existing Config will be modified.
- **ParsingMode.REPLACE** erases the config and replaces all its content
- **ParsingMode.MERGE** puts all the parsed values into the config, but keeps the existing values that aren't present in the newly read data
- **ParsingMode.ADD** adds the values that aren't already in the config, and doesn't overwrite any existing data

```java
ConfigFormat<?,?,?> jsonFormat = JsonFormat.fancyInstance();
ConfigParser<?,?> jsonParser = jsonFormat.createParser();
Config c = Config.inMemory();
jsonParser.parse("{\"key\":\"value\", \"key2\":123}", c, ParsingMode.REPLACE);
```

## ConfigWriter
Get a `ConfigParser` from a `ConfigFormat` and use the `write(config, output)` method to create a new configuration with the read data. The output can be a Writer, an OutputStream, a File or an URL.

To produce a String, use `writeToString(config)`.
```java
ConfigFormat<?,?,?> jsonFormat = JsonFormat.fancyInstance();
ConfigWriter<?> jsonWriter = jsonFormat.createWriter();
Config c = Config.inMemory();
c.set("key", "value");
c.set("key2", 123);
String json = jsonWriter.writeToString(c);
System.out.println("JSON config: " + json);
```

Note: the default charset is UTF_8