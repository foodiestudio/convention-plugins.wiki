```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        //...
        maven("https://jitpack.io")
    }
    resolutionStrategy {
        eachPlugin {
            if (requested.id.id.startsWith("foodiestudio")) {
                useModule("com.github.foodiestudio:convention-plugins:$version")
            }
        }
    }
}
```

use plugin in module

```kotlin
plugins {
    id("foodiestudio.github.publish")
}
```

内置了 `maven-publish` 的依赖

```kotlin
githubPackage {
    owner = "foodiestudio"
    credentials {
        username = rootProject.findLocalProp("github.username") ?: System.getenv("USERNAME")
        password = rootProject.findLocalProp("github.classicToken") ?: System.getenv("TOKEN")
    }
    packages {
        repo("libs-versions") {
            includeVersion = all()
        }
        repo("public") {
            includeVersion = stableOnly()
        }
    }
}
```