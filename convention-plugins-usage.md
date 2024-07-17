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
- use plugin in module
  ```kotlin
  plugins {
      id("foodiestudio.android.application.compose") // for example
  }
  ```