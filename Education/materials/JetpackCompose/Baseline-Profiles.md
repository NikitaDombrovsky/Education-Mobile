---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Baseline Profiles — ускорение старта приложения

**Concept:**
Baseline Profile — файл с указанием критических путей кода для AOT-компиляции (Ahead-of-Time). При установке ART компилирует эти пути в нативный код заранее — холодный старт и первые взаимодействия быстрее без JIT-прогрева.

**Mechanism:**
- Без профиля: JVM интерпретирует байткод → постепенный JIT-прогрев (медленный старт)
- С профилем: ART компилирует в нативный код при установке → мгновенная работа с первого запуска
- **Cloud Profiles** — Google Play собирает JIT-данные от пользователей и рассылает обновлённые профили
- Загружается вместе с APK/AAB в Google Play

**Ускорение достигается для:**
- Startup time (холодный старт)
- Плавность при первых взаимодействиях (scroll, анимации)
- Jetpack Compose — Compose Runtime — большой объём кода для AOT

**Code Snippet:**
```kotlin
// build.gradle.kts (app)
plugins {
    id("androidx.baselineprofile")
}

// build.gradle.kts (:baselineprofile module)
plugins {
    id("androidx.test.screenshot.ValidationPlugin")
    id("androidx.baselineprofile")
}

dependencies {
    implementation("androidx.test.uiautomator:uiautomator:2.x.x")
    implementation("androidx.benchmark:benchmark-macro-junit4:1.x.x")
}

// Baseline Profile Generator
@OptIn(ExperimentalBaselineProfilesApi::class)
class BaselineProfileGenerator {
    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generate() = rule.collect(
        packageName = "com.example.myapp"
    ) {
        // Описываем критические user journeys
        pressHome()
        startActivityAndWait() // холодный старт

        // Сценарий: главный экран
        device.findObject(By.res("home_list")).also { list ->
            list.wait(Until.hasObject(By.res("list_item")), 3_000)
            list.fling(Direction.DOWN)
            list.fling(Direction.UP)
        }
    }
}

// Macrobenchmark — измерение производительности
class StartupBenchmark {
    @get:Rule
    val benchmarkRule = MacrobenchmarkRule()

    @Test
    fun startup() = benchmarkRule.measureRepeated(
        packageName = "com.example.myapp",
        metrics = listOf(StartupTimingMetric()),
        iterations = 5,
        startupMode = StartupMode.COLD
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

**Gradle setup:**
```kotlin
// app/build.gradle.kts
dependencies {
    baselineProfile(project(":baselineprofile"))
}

android {
    buildTypes {
        release {
            isMinifyEnabled = true  // R8 обязателен для Baseline Profiles
        }
    }
}
```

**[TODO: Требуется уточнение]**
- Конкретный синтаксис `BaselineProfileRule` для Compose Navigation (исходники мало освещают)
- Интеграция с CI/CD для автоматической генерации

**Pitfalls:**
- Без `isMinifyEnabled = true` (R8) профиль не применяется корректно
- Профиль нужно обновлять при значительных изменениях в critical path
- `BaselineProfileGenerator` запускается на реальном устройстве/эмуляторе, не на JVM
- Cloud Profiles работают только для приложений из Google Play (не для sideload)

**Connections:**
- [[Compose-Performance]] — что именно ускоряет профиль в Compose
- [[ProGuard-R8]] — R8 обязателен для работы профилей
