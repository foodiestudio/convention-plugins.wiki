- register plugin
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

The top-level build file

> compose 版本依赖 io.github.foodiestudio:libs-versions

```kotlin
plugins {
  id("foodiestudio.android.application.compose") apply false
  id("foodiestudio.android.library.compose") apply false
}
```

The module-level build file

```kotlin
plugins {
  id("foodiestudio.android.application.compose") 
  // or id("foodiestudio.android.library.compose") for library module
}
```