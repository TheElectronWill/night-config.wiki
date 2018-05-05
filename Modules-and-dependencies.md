# The modules
Night-Config is divided into several gradle modules: the core modules, plus one module per configuration language.

If you only work in memory, you only need the `core` module. However, if you want to read and write config files, you also need the module(s) corresponding to your config language: `json`, `toml`, `hocon`, `yaml`.

You can use multiple language modules at the same time.

# Gradle example
Here is an example of `build.gradle` with Night-Config downloaded from JitPack:
```groovy
apply plugin: 'java'
version: '1.0' // the version of your project

repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    compile 'com.github.TheElectronWill.Night-Config:core:3.1.0' // core module
    compile 'com.github.TheElectronWill.Night-Config:json:3.1.0' // JSON support
    compile 'com.github.TheElectronWill.Night-Config:hocon:3.1.0' // HOCON support
}
```

# Maven example
Add the JitPack repository:
```maven
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
And the language module(s) you need, for instance `json`:
```maven
<dependency>
    <groupId>com.github.TheElectronWill.Night-Config</groupId>
    <artifactId>json</artifactId>
    <version>3.1.0</version>
</dependency>
```

# Using the last commit
You can use the latest, unreleased version of NightConfig by setting `master-SNAPSHOT` as the version number.