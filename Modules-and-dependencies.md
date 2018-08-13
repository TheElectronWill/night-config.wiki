# The modules
Night-Config is divided into several gradle modules: the core modules, plus one module per configuration language.

If you only work in memory, you only need the `core` module. However, if you want to read and write config files, you also need the module(s) corresponding to your config language: `json`, `toml`, `hocon`, `yaml`. Note that those modules automatically include the core.

# Configure your build tool
Simply add the module(s) you need, for instance `toml`, as a dependency from Maven Central.

## Gradle
```groovy
repositories {
    mavenCentral()
}

dependencies {
    compile 'com.electronwill.night-config:toml:3.4.0'
}
```

## Maven
```xml
<dependency>
    <groupId>com.electronwill.night-config</groupId>
    <artifactId>toml</artifactId>
    <version>3.4.0</version>
</dependency>
```

## [Mill](https://github.com/lihaoyi/mill/blob/master/readme.md)
```scala
object yourModule extends ScalaModule {
  def ivyDeps = Agg(ivy"com.electronwill.night-config:toml:3.4.0")
}
```