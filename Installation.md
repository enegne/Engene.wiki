# Installation

Engene is distributed through **JitPack** as a Gradle dependency.

---

## ✅ Prerequisites

- Existing LibGDX project
- Gradle build system
- Java 17+

---

## 1️⃣ Add JitPack Repository

In your root `build.gradle`:

```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
```
Or in settings.gradle:
```gradle
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven { url "https://jitpack.io" }
    }
}
```

## 2️⃣ Add Engene Dependency

In your core module build.gradle:
```gradle 
implementation 'com.github.enegne:Engene:241ae81508'
```


## 3️⃣ Sync Project

After editing Gradle:

```bash
./gradle build
```
Or reload from your IDE.
