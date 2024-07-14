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
### :app
```java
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
```

### :auth:data
```java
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
```

### :auth:domain
```java
```

### :auth:presentation
```java
```

### :core:data
```java
```

### :core:domain
```java
```

### :core:database
```java
```

### :core:presentation
```java
```


```java
   
      

   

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

   :core:data
      plugins {
         alias(libs.plugins.runique.android.library)
         alias(libs.plugins.runique.jvm.ktor)
      }

     dependencies {
        implementation(libs.timber)
        implementation(libs.bundles.koin)

        implementation(projects.core.domain)
        implementation(projects.core.database)
    }
   :core:database
      plugins {
         alias(libs.plugins.runique.android.library)
         alias(libs.plugins.runique.android.room)
      }

     dependencies {
        implementation(libs.bundles.koin)

        implementation(projects.core.domain)
        implementation(libs.org.mongodb.bson)
    }
   :auth:domain
      plugins {
         alias(libs.plugins.runique.jvm.library)
      }

     dependencies {

        implementation(libs.kotlinx.coroutines.core)

    }
   :core:presentation:designsystem
      plugins {
         alias(libs.plugins.runique.android.library.compose)
      }

     dependencies {

        implementation(libs.androidx.core.ktx)
        implementation(libs.androidx.compose.ui)
        implementation(libs.androidx.compose.ui.graphics)
        implementation(libs.androidx.compose.ui.tooling.preview)
        debugImplementation(libs.androidx.compose.ui.tooling)
        api(libs.androidx.compose.material3)

    }
   :core:presentation:designsystem
      plugins {
         alias(libs.plugins.runique.android.library.compose)
      }

     dependencies {

        implementation(libs.androidx.compose.ui)
        implementation(libs.androidx.compose.ui.graphics)
        implementation(libs.androidx.lifecycle.runtime.compose)
        implementation(libs.androidx.lifecycle.viewmodel.compose)
        implementation(libs.androidx.compose.ui.tooling.preview)
        implementation(libs.androidx.compose.material3)

        implementation(projects.core.domain)
        implementation(projects.core.presentation.designsystem)

    }
   :run:data
      plugins {
         alias(libs.plugins.runique.android.library)
      }

     dependencies {

        implementation(libs.kotlinx.coroutines.core)
        implementation(libs.google.android.gms.play.services.location)
        implementation(libs.androidx.work)
        implementation(libs.koin.android.workmanager)
        implementation(libs.kotlinx.serialization.json)

        implementation(projects.core.domain)
        implementation(projects.core.database)
        implementation(projects.run.domain)

    }
   :run:domain
      plugins {
         alias(libs.plugins.runique.jvm.library)
      }

     dependencies {

         implementation(libs.kotlinx.coroutines.core)

         implementation(projects.core.domain)

    }
   :run:location
      plugins {
         alias(libs.plugins.runique.android.library)
      }

     dependencies {

         implementation(libs.androidx.core.ktx)

         implementation(libs.bundles.koin)
         implementation(libs.kotlinx.coroutines.core)
         implementation(libs.google.android.gms.play.services.location)

         implementation(projects.core.domain)
         implementation(projects.run.domain)

    }
   :run:network
      plugins {
         alias(libs.plugins.runique.android.library)
         alias(libs.plugins.runique.jvm.ktor)
      }

     dependencies {

        implementation(libs.bundles.koin)

        implementation(projects.core.domain)
        implementation(projects.core.data)

    }
  ** :run:presentation**
      plugins {
         alias(libs.plugins.runique.android.feature.ui)
      }

     dependencies {

        implementation(libs.coil.compose)
        implementation(libs.google.maps.android.compose)
        implementation(libs.androidx.activity.compose)
        implementation(libs.timber)

        implementation(projects.core.domain)
        implementation(projects.run.domain)

    }

```



