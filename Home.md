# Plugin Gradle
### settings.gradle.kts
```groovy
settings.gradle.kts

pluginManagement {
    includeBuild("build-logic")
}
dependencyResolutionManagement {
    
}

rootProject.name = "Runique"

enableFeaturePreview("TYPESAFE_PROJECT_ACCESSORS") // প্রজেক্ট গুলো কে globaly projects নামে খুঁজে পাবে। 
```
