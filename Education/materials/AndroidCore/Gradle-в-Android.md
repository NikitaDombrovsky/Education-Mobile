---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Gradle в Android

**Concept:**
Gradle — система автоматизации сборки Android-проектов на базе JVM. Android Gradle Plugin (AGP) расширяет Gradle задачами для компиляции, подписи и упаковки APK/AAB. Современные проекты используют **Kotlin DSL** (`.kts`) вместо Groovy.

**Mechanism:**
3 фазы каждой сборки:
1. **Инициализация** — читает `settings.gradle.kts`, определяет состав модулей
2. **Конфигурация** — строит DAG (граф задач) по всем `build.gradle.kts`
3. **Выполнение** — запускает нужные задачи из графа

Gradle Daemon — фоновый JVM-процесс, кэширует граф задач между запусками, ускоряет повторные сборки.

**Code Snippet:**
```kotlin
// settings.gradle.kts — состав проекта
pluginManagement {
    repositories {
        google(); mavenCentral()
    }
}

dependencyResolutionManagement {
    repositories {
        google(); mavenCentral()
    }
    versionCatalogs {
        create("libs") { from(files("gradle/libs.versions.toml")) }
    }
}

include(":app", ":feature:home", ":core:network")

// build.gradle.kts (app-модуль)
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.dagger.hilt.android")
    id("com.google.devtools.ksp")
}

android {
    namespace = "com.example.app"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.app"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0.0"
    }

    buildTypes {
        debug {
            applicationIdSuffix = ".debug"
            isDebuggable = true
            buildConfigField("String", "BASE_URL", "\"https://dev.api.com/\"")
        }
        release {
            isMinifyEnabled = true       // включает R8 (обфускация + оптимизация)
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"))
            buildConfigField("String", "BASE_URL", "\"https://api.com/\"")
        }
    }

    buildFeatures {
        compose = true
        buildConfig = true  // включает генерацию BuildConfig
    }
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.compose.ui)
    ksp(libs.hilt.compiler)           // процессор аннотаций
    testImplementation(libs.junit)
    androidTestImplementation(libs.compose.ui.test)
}

// gradle/libs.versions.toml — централизованное управление версиями
// [versions]
// kotlin = "2.0.0"
// compose = "1.7.0"
//
// [libraries]
// compose-ui = { group = "androidx.compose.ui", name = "ui", version.ref = "compose" }
//
// [plugins]
// android-application = { id = "com.android.application", version = "8.5.0" }
```

**Pitfalls:**
- `versionCode` всегда должен быть больше предыдущего при публикации в Play Store
- `targetSdk` ≠ `compileSdk`: target — поведение системы; compile — версия для компиляции
- `ksp` предпочтительнее `kapt` — работает быстрее, поддерживает инкрементальную обработку
- `api()` vs `implementation()`: `api` пробрасывает зависимость транзитивно — используй только когда потребители модуля должны видеть эту зависимость
- `isMinifyEnabled = true` без правил ProGuard может сломать Retrofit, Room, Hilt

**Connections:**
- [[Мультимодульная-архитектура]] — `include()`, `implementation(project(...))`, `api()`
- [[MVVM-Hilt-в-Compose]] — подключение Hilt через Gradle
