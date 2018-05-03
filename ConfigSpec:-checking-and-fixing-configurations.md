## Principle
NightConfig's `ConfigSpec` allows you to defines how your configuration should be.

Instead of checking the config values by hand with a lot of conditions, you specify what the values must be like *before* reading the config, then check it and correct it *automatically*.

## Defining the spec
Create a `ConfigSpec` and use the `define` methods.
```java
ConfigSpec spec = new ConfigSpec();
// defines an entry "key" of type String with a default value
spec.define("key", "defaultValue");

// defines an integer in range [-1;1], default 0
spec.defineInRange("number", 0, -1, 1);

// defines an entry "letter" that must be either 'a', 'b' or 'c'; default 'a'
spec.defineInList("letter", 'a', Arrays.asList('a', 'b', 'c'));

// You can also use defineOfClass with an enum:
// This defines an entry "letter" that must be Letter.A, Letter.B or Letter.C, default A
spec.defineOfClass("letter", Letter.A, Letter.class);
```
You can also use list paths and provide a custom value checker. Please read [the documentation](https://jitpack.io/com/github/TheElectronWill/Night-Config/core/v3.0/javadoc/index.html) for a full list of methods.

## Using the spec
Once you've defined your `ConfigSpec`, you can check the configuration and replace incorrect values by the default ones.
```java
// Checks if the config respects the configuration:
boolean correct = spec.isCorrect(config);

// Corrects the configuration by using the default values where necessary:
spec.correct(config);
```
If you want to, for instance, print the corrections made by the spec, use `correct(config, listener)`:
```java
CorrectionListener listener = (action, path, incorrectValue, correctedValue) -> {
    String pathString = String.join(",", path);
    System.out.println("Corrected " + pathString + ": was " + incorrectValue + ", is now " + correctedValue);
};
int numberOfCorrections = correct(config, listener);
```