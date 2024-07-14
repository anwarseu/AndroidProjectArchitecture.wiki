# Gradle Management 
### settings.gradle.kts
```java
settings.gradle.kts

pluginManagement {
    includeBuild("build-logic")
}
dependencyResolutionManagement {
    
}

rootProject.name = "Runique"

enableFeaturePreview("TYPESAFE_PROJECT_ACCESSORS") // প্রজেক্ট গুলো কে globaly projects নামে খুঁজে পাবে। 
```

### Convention plugin
```java
:build-logic
  :convention
     * ProjectExt.kt - এখানে version catalog file টাকে চিনিয়ে দেওয়া হয়েছে। 
     * AndroidCompose.kt - এখানে একটা extention method তৈরী করে compose related সকল dependencies গুলো কে যুক্ত করা হয়েছে। 
     * ExtentionType.kt(Enum) - APPLICATION, LIBRARY, DYNAMIC_FEATURE
     * ComposeDependencies.kt -  Compose Dependencies
     * BuildType.kt - এখানে একটা extention method তৈরী করে release এবং debug build এর সকল config গুলো কে যুক্ত করা হয়েছে। 
     * Kotlin.kt - এখানে একটা extention method তৈরী করে project এর সকল global config যেমন: java version, minSdk version... গুলো কে catalog version থেকে এনে ব্যবহার করা হয়েছে। 
```

### Plugin: এখানে আমরা categorically কিছু plugin class বানাবো। 
```java
1. AndroidApplicationComposeConventionPlugin.kt 
2. AndroidApplicationConventionPlugin.kt
3. AndroidDynamicFeatureConventionPlugin.kt
4. AndroidFeatureUiConventionPlugin.kt
5. AndroidLibraryComposeConventionPlugin.kt
6. AndroidLibraryConventionPlugin.kt
7. AndroidRoomConventionPlugin.kt
8. JvmKtorConventionPlugin.kt
9. JvmLibraryConventionPlugin.kt
```

### Plugin গুলো কে resgistration করবো name, class, id দিয়ে এখানে build.gradle.kts 
```java
gradlePlugin {
    plugins {
        register("androidApplication") {
            id = "runique.android.application"
            implementationClass = "AndroidApplicationConventionPlugin"
        }

        register("androidApplicationCompose") {
            id = "runique.android.application.compose"
            implementationClass = "AndroidApplicationComposeConventionPlugin"
        }

        register("androidLibrary") {
            id = "runique.android.library"
            implementationClass = "AndroidLibraryConventionPlugin"
        }

        register("androidLibraryCompose") {
            id = "runique.android.library.compose"
            implementationClass = "AndroidLibraryComposeConventionPlugin"
        }

        register("androidFeatureUi") {
            id = "runique.android.feature.ui"
            implementationClass = "AndroidFeatureUiConventionPlugin"
        }

        register("androidRoom") {
            id = "runique.android.room"
            implementationClass = "AndroidRoomConventionPlugin"
        }

        register("androidDynamicFeature") {
            id = "runique.android.dynamic.feature"
            implementationClass = "AndroidDynamicFeatureConventionPlugin"
        }

        register("jvmLibrary") {
            id = "runique.jvm.library"
            implementationClass = "JvmLibraryConventionPlugin"
        }

        register("jvmKtor") {
            id = "runique.jvm.ktor"
            implementationClass = "JvmKtorConventionPlugin"
        }
    }
}
```
### 🥇 build-logic module এ settings.gradle.kts এবং gradle.properties file দুইটা বানাবো। 


# Project Structure - Module
```java
   :app
      plugins {
         alias(libs.plugins.runique.android.library)
         alias(libs.plugins.runique.jvm.ktor)
      }

     dependencies {
         implementation(libs.bundles.koin)

         implementation(projects.auth.domain)
         implementation(projects.core.domain)
         implementation(projects.core.data)
    }

***

   :auth:data
      plugins {
         alias(libs.plugins.runique.android.library)
         alias(libs.plugins.runique.jvm.ktor)
      }

     dependencies {
        implementation(libs.bundles.koin)

        implementation(projects.auth.domain)
        implementation(projects.core.domain)
        implementation(projects.core.data)
    }
   :auth:domain
      plugins {
         alias(libs.plugins.runique.jvm.library)
      }

     dependencies {

        implementation(projects.core.domain)

    }
   :auth:presentation
      plugins {
         alias(libs.plugins.runique.android.feature.ui)
      }

     dependencies {
        implementation(libs.bundles.koin)

        implementation(projects.auth.domain)
        implementation(projects.core.domain)
    }

***
   :auth:data
      plugins {
         alias(libs.plugins.runique.android.library)
         alias(libs.plugins.runique.jvm.ktor)
      }

     dependencies {
        implementation(libs.bundles.koin)

        implementation(projects.auth.domain)
        implementation(projects.core.domain)
        implementation(projects.core.data)
    }
   :auth:domain
      plugins {
         alias(libs.plugins.runique.jvm.library)
      }

     dependencies {

        implementation(projects.core.domain)

    }
   :auth:presentation
      plugins {
         alias(libs.plugins.runique.android.feature.ui)
      }

     dependencies {
        implementation(libs.bundles.koin)

        implementation(projects.auth.domain)
        implementation(projects.core.domain)
    }

```



