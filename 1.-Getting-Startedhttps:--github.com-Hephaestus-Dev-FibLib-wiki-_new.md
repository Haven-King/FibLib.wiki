To install FibLib as a dependency, add the following to your build.gradle file:
```
repositories {
    ...
    maven {
        name = "JitPack"
        url = uri("https://jitpack.io")
    }
}

dependencies {
    ...
    modImplementation "dev.hephaestus:FibLib:${project.fiblib_version}"
    include "dev.hephaestus:FibLib:${project.fiblib_version}"
}
```

Add the `fiblib_version` property to your gradle.properties file. The latest release can be found [here](https://github.com/Hephaestus-Dev/FibLib/releases).