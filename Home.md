# Plugin Gradle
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
