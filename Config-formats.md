You may have noticed a `configFormat()` method in `UnmodifiableConfig`, that "returns the config's format". So NightConfig associates each configuration with a `ConfigFormat<C>` object.

# Why?
In the previous versions of NightConfig, each configuration had a function to tell if it supported a given type of value or not. I realized that these values depended on the configuration format, and that creating a representation for the formats had several benefits, like easily changing the parser and writer used with a given configuration.

# ConfigFormat
ConfigFormat, formally defined as `ConfigFormat<C extends Config>`, represents a configuration format like JSON, TOML, etc.

C defines the type of configuration that this format can create. Any configuration can be populated and written by any format, with only one condition: the configuration's values must be compatible with this format (see below).

## Format characteristics
Each format can support different value types, for instance TOML supports `DateTime` and JSON doesn't. The method `ConfigFormat.supportsType(Class<?>)` checks if a given type of value is supported by the format.

Also, each format can, or not, support commented configurations. You can check this with the method `supportsComments()`.

```java
ConfigFormat<?> json = JsonFormat.fancyInstance();
ConfigFormat<?> toml = TomlFormat.instance();
boolean jsonHasComments = json.supportsComments(); // false
boolean tomlHasComments = toml.supportsComments(); // true
```

## Creating a configuration of a given format
Once you've got an instance of `ConfigFormat`, use its `createConfig()` or `createConcurrentConfig()` to create a new configuration with that format. You can also use the static method `Config.of(ConfigFormat)`.
```java
ConfigFormat<?> inMemoryFormat = InMemoryFormat.defaultInstance();
Config inMemoryConfig = inMemoryFormat.createConfig();
```
Note: `InMemoryFormat.defaultInstance().createConfig()` is equivalent to `Config.inMemory()`.

## Enforcing value types
By default, NightConfig let you put any value in your configurations. Sometimes it can be useful to enforce that a `Config` contains only supported values. This can be done by wrapping the configuration with `checked()`:
```java
Config unchecked = Config.inMemory(); // supports primitive types, strings, collections and configs
Config checked = unchecked.checked();

unchecked.set("a", BigInteger.ONE); // ok, type isn't checked
checked.set("b", BigInteger.ONE); // error: unsupported type
```

# The NightConfig formats

## In Memory
|                                  | Supported types | Supports comments | Can create parsers and writers |
|----------------------------------|-----------------|----------|--------------------------------|
| `InMemoryFormat.defaultInstance()` | standard:<br/><ul><li>Primitive types</li><li>Strings</li><li>java.util.Collection</li><li>com.electronwill.core.Config</li></ul>    | No | No |
| `InMemoryFormat.withUniversalSupport()` | all | No | No |
| `InMemoryFormat.withSupport(Predicate)` | defined by the predicate | No | No |
| `InMemoryCommentedFormat.defaultInstance()` | standard | Yes | No |
| `InMemoryCommentedFormat.withUniversalSupport()` | all | Yes | No |
| `InMemoryCommentedFormat.withSupport(Predicate)` | defined by the predicate | Yes | No |

## Files
|                                  | Supported types | Supports comments | Can create parsers and writers | Notes |
|----------------------------------|-----------------|----------|--------------------------------|-------|
| `JsonFormat.minimalInstance()` | standard | No | Yes | Creates minimal json writers that write no spaces nor newlines |
| `JsonFormat.fancyInstance()` | standard | No | Yes | Creates fancy, configurable json writers |
| `JsonFormat.emptyTolerantInstance()` | standard | No | Yes | Fancy json writer that supports empty input data |
| `JsonFormat.minimalEmptyTolerantInstance()` | standard | No | Yes | Minimal json writer that supports empty input data |
| `TomlFormat.instance()` | standard + java.time.Temporal (and subclasses such as LocalDateTime) | Yes | Yes | |
| `HoconFormat.instance()` | standard | Yes | Yes | |
| `YamlFormat.defaultInstance()` | <br/><ul><li>Primitive types</li><li>Strings</li><li>Set</li><li>List</li><li>Config</li><li>java.util.Date</li><li>java.sql.Date</li><li>java.sql.Timestamp</li></ul> | Yes | Yes | |
| `YamlFormat.configuredInstance(Yaml)` | same as `YamlFormat.defaultInstance()` | Yes | Yes | A YamlFormat with a special instance of `org.yaml.snakeyaml.Yaml` for additional settings |