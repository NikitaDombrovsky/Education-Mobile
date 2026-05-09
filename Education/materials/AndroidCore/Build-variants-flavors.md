---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
  - Инструменты
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Build variants, flavors, BuildConfig — управление окружениями

**Concept:**
Build Variant = Build Type × Product Flavor. Build Types (debug/release) управляют оптимизацией. Product Flavors создают версии продукта (dev/staging/prod). BuildConfig — автогенерируемый класс с константами для текущей сборки.

**Mechanism:**
- `debug` — отладка: logging включён, без minification
- `release` — продакшн: minification, signing
- Product Flavors — отдельный `applicationId` → несколько версий на одном устройстве
- `BuildConfig.DEBUG` — условная логика в коде
- `buildConfigField` — добавить кастомное поле в BuildConfig

**Code Snippet:**
```kotlin
// build.gradle.kts
android {
    defaultConfig {
        applicationId = "com.example.myapp"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }

    buildTypes {
        debug {
            applicationIdSuffix = ".debug"   // com.example.myapp.debug
            versionNameSuffix = "-debug"
            isDebuggable = true
            buildConfigField("String", "API_URL", "\"https://dev.api.example.com\"")
            buildConfigField("Boolean", "ENABLE_LOGGING", "true")
        }
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            buildConfigField("String", "API_URL", "\"https://api.example.com\"")
            buildConfigField("Boolean", "ENABLE_LOGGING", "false")
            // signing config
            signingConfig = signingConfigs.getByName("release")
        }
    }

    // Product Flavors — версии продукта
    flavorDimensions += "environment"

    productFlavors {
        create("dev") {
            dimension = "environment"
            applicationIdSuffix = ".dev"
            versionNameSuffix = "-dev"
            buildConfigField("String", "BASE_URL", "\"https://dev.api.com/v1/\"")
        }
        create("staging") {
            dimension = "environment"
            applicationIdSuffix = ".staging"
            versionNameSuffix = "-staging"
            buildConfigField("String", "BASE_URL", "\"https://staging.api.com/v1/\"")
        }
        create("prod") {
            dimension = "environment"
            buildConfigField("String", "BASE_URL", "\"https://api.com/v1/\"")
        }
    }

    // Включить генерацию BuildConfig (AGP 8+)
    buildFeatures {
        buildConfig = true
    }
}

// Использование BuildConfig в коде
class NetworkModule {
    val baseUrl = BuildConfig.BASE_URL  // зависит от flavor

    fun createLoggingInterceptor() = HttpLoggingInterceptor().apply {
        level = if (BuildConfig.ENABLE_LOGGING)
            HttpLoggingInterceptor.Level.BODY
        else
            HttpLoggingInterceptor.Level.NONE
    }
}

// Условная логика
if (BuildConfig.DEBUG) {
    Timber.plant(Timber.DebugTree())
    // StrictMode для отладки
}
```

**Build Variants (результат):**
- `devDebug`, `devRelease`
- `stagingDebug`, `stagingRelease`
- `prodDebug`, `prodRelease`

**Gradle команды:**
```bash
./gradlew assembleProdRelease   # prod release APK
./gradlew installDevDebug       # dev debug на устройство
./gradlew bundleProdRelease     # prod release AAB (для Play Store)
```

**Pitfalls:**
- AGP 8+: нужно явно включить `buildConfig = true` в `buildFeatures`
- `buildConfigField` — значения в кавычках для String: `"\"value\""`
- Без `flavorDimensions` при наличии flavors → ошибка сборки
- `applicationIdSuffix` суммируется: `debug + .dev` → `.dev.debug` (порядок важен)

**Connections:**
- [[ProGuard-R8]] — minification в release buildType
- [[App-signing-Play]] — signingConfig в release buildType
