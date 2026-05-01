Hopplet features a developer API to extend filtering functionality.
***
## Adding Hopplet as a Dependency
Add JitPack's repository to your project
```gradle
repositories {
    maven("https://jitpack.io")
}
```

Get a Hopplet jar [here](https://jitpack.io/#jwkerr/Hopplet), use tag `-SNAPSHOT` for the latest Hopplet version.
```gradle
dependencies {
    compileOnly("com.github.jwkerr:Hopplet:-SNAPSHOT")
}
```