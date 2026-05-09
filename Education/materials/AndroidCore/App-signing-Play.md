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

# App signing + Google Play — релизный процесс, AAB

**Concept:**
Подпись APK/AAB подтверждает авторство и целостность кода. Обновление работает только если новая версия подписана тем же ключом. AAB (Android App Bundle) — обязательный формат для Google Play: позволяет оптимизировать доставку для каждого устройства.

**Mechanism:**

**APK vs AAB:**
| | APK | AAB |
|---|---|---|
| Формат | Устанавливаемый пакет | Bundle для Play Store |
| Размер | Полный для всех устройств | Play генерирует оптимальный APK |
| Play Store | Устарел для новых приложений | **Обязателен** |

**Условия обновления:**
- Тот же `applicationId`
- Более высокий `versionCode`
- Та же подпись (signing key)

**Code Snippet:**
```bash
# Создание keystore
keytool -genkey -v \
  -keystore release.keystore \
  -alias my_key \
  -keyalg RSA \
  -keysize 2048 \
  -validity 25000
```

```kotlin
// build.gradle.kts — настройка подписи
android {
    signingConfigs {
        create("release") {
            // НЕ хардкодить! Читать из local.properties или env variables
            storeFile = file(project.property("KEYSTORE_PATH") as String)
            storePassword = project.property("KEYSTORE_PASSWORD") as String
            keyAlias = project.property("KEY_ALIAS") as String
            keyPassword = project.property("KEY_PASSWORD") as String
        }
    }

    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = true
            isShrinkResources = true
        }
    }
}
```

```properties
# local.properties (НЕ коммитить в git!)
KEYSTORE_PATH=/path/to/release.keystore
KEYSTORE_PASSWORD=your_password
KEY_ALIAS=my_key
KEY_PASSWORD=key_password
```

```kotlin
// Рекомендованный способ: из environment variables (для CI/CD)
android {
    signingConfigs {
        create("release") {
            storeFile = file(System.getenv("KEYSTORE_PATH") ?: "")
            storePassword = System.getenv("KEYSTORE_PASSWORD") ?: ""
            keyAlias = System.getenv("KEY_ALIAS") ?: ""
            keyPassword = System.getenv("KEY_PASSWORD") ?: ""
        }
    }
}
```

```bash
# Сборка
./gradlew bundleRelease          # AAB для Play Store
./gradlew assembleRelease        # APK для прямой установки

# Проверка подписи
apksigner verify --verbose app-release.apk
jarsigner -verify -verbose -certs app-release.apk

# ADB
adb install app-release.apk
adb uninstall com.example.myapp
```

**Play Store — этапы публикации:**
1. Internal Testing → Closed Testing → Open Testing → Production
2. Поэтапный выпуск: 5% → 25% → 50% → 100%
3. `targetSdkVersion` должен быть не ниже порога Google Play (обычно N-1 от текущей Android)

**Google Play App Signing:**
- Play Store может управлять ключами (App Signing by Google Play)
- Загружаешь upload key → Play переподписывает своим release key
- Безопаснее: даже при потере upload key — приложение восстановимо

**Pitfalls:**
- Потеря keystore = **невозможность выпустить обновление** (если не используешь Play App Signing)
- keystore в git → компрометация ключа → храни в секретах CI/CD
- `versionCode` должен быть строго больше при каждом релизе
- Debug подпись нельзя использовать для Play Store

**Connections:**
- [[Build-variants-flavors]] — signingConfig в buildTypes
- [[ProGuard-R8]] — R8 обязателен для release сборки
- [[Baseline-Profiles]] — загружается вместе с AAB
