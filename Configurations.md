# Concepts
A configuration is a data structure that maps keys to values. Each key is unique and associated to zero or one value. In essence, a configuration is a `Map<String, Object>`.

Configurations can be nested to create any structure you want.

## Keys
Keys are strings that represent the path of a value. It can be a simple name, or a compound path in the case of nested configurations. Compound paths are expressed with dots, like `a.b.c`.

For instance, take the following json document:
```json
{
    "a": "something",
    "b": {
        "c": 123
    },
    "key.with.dots": true
}
```
- `something` is accessible with the key `a`
- `{"c": 123}` is accessible with the key `b`
- `123` is accessible with the compound key `b.c`. Here we say that `b` is a sub-configuration.
- `true` is accessible with the simple key `key.with.dots`, which is not a compound path despite having dots. We'll see later how to tell NightConfig that such a key isn't compound.

## Values
Values can be anything... until you write them with a particular format, for instance JSON. At this moment, you have to be sure that all the values are supported by the configuration format, typically:
- Standard numbers (int, long, float, etc.)
- Strings
- Booleans
- Sub-configurations
- Lists of such values (Java `Collection`)

`Map<String, Object>` should be avoided and replaced by proper configuration objects.

# In practice
## Config types
**Todo: uml diagram to visualize the class hierarchy**

## Creating a config in memory

## Manipulating values

## 