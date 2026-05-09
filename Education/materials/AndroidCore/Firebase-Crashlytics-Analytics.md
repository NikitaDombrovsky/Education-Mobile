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

# Firebase Crashlytics + Analytics

**Concept:**
Firebase Crashlytics — автоматический мониторинг крашей и ANR в production. Firebase Analytics — сбор продуктовых метрик о поведении пользователей. Оба сервиса бесплатны и интегрируются через google-services.json.

**Mechanism:**

**Crashlytics:**
- Автоматически перехватывает необработанные исключения и ANR
- Группирует по: версии приложения, модели устройства, версии Android
- Каждый краш → stack trace + custom keys + custom logs
- Для корутин нужен ручной CEH (CoroutineExceptionHandler)

**Analytics:**
- Предустановленные события (session_start, screen_view, etc.)
- Custom events — произвольные действия пользователя
- Используется для A/B-тестирования через Remote Config

**Code Snippet:**
```kotlin
// build.gradle.kts (project)
plugins {
    id("com.google.gms.google-services") version "4.x.x" apply false
    id("com.google.firebase.crashlytics") version "3.x.x" apply false
}

// build.gradle.kts (app)
plugins {
    id("com.google.gms.google-services")
    id("com.google.firebase.crashlytics")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.x.x"))
    implementation("com.google.firebase:firebase-crashlytics")
    implementation("com.google.firebase:firebase-analytics")
}

// Firebase Analytics — кастомные события
class AnalyticsManager @Inject constructor() {
    private val analytics = Firebase.analytics

    fun logPurchase(price: Double, currency: String, itemId: String) {
        analytics.logEvent(FirebaseAnalytics.Event.PURCHASE) {
            param(FirebaseAnalytics.Param.VALUE, price)
            param(FirebaseAnalytics.Param.CURRENCY, currency)
            param(FirebaseAnalytics.Param.ITEM_ID, itemId)
        }
    }

    fun logCustomEvent(eventName: String, params: Map<String, Any> = emptyMap()) {
        analytics.logEvent(eventName) {
            params.forEach { (key, value) ->
                when (value) {
                    is String -> param(key, value)
                    is Double -> param(key, value)
                    is Long -> param(key, value)
                }
            }
        }
    }

    fun setUserProperty(name: String, value: String) {
        analytics.setUserProperty(name, value)
    }
}

// Firebase Crashlytics — логирование
class CrashlyticsManager @Inject constructor() {
    private val crashlytics = Firebase.crashlytics

    // Custom keys — состояние приложения при краше
    fun setUserId(userId: String) {
        crashlytics.setUserId(userId)
    }

    fun setCustomKey(key: String, value: String) {
        crashlytics.setCustomKey(key, value)
    }

    // Custom log — цепочка событий для диагностики
    fun log(message: String) {
        crashlytics.log(message)
    }

    // Ручное логирование нефатальной ошибки
    fun recordException(throwable: Throwable) {
        crashlytics.recordException(throwable)
    }
}

// Интеграция с CoroutineExceptionHandler
val crashHandler = CoroutineExceptionHandler { _, throwable ->
    Firebase.crashlytics.recordException(throwable)
}

val appScope = CoroutineScope(SupervisorJob() + Dispatchers.Main + crashHandler)

// Отключение в debug-сборках
// firebase-crashlytics.properties или через manifest:
// В Application.onCreate():
Firebase.crashlytics.setCrashlyticsCollectionEnabled(!BuildConfig.DEBUG)
```

**Pitfalls:**
- `google-services.json` — не коммить в публичный репозиторий (содержит API ключи)
- Crashlytics собирает данные по умолчанию; GDPR требует согласия пользователя → `setCrashlyticsCollectionEnabled(false)` до получения согласия
- Краши в корутинах без CEH → Crashlytics не поймает (нет UncaughtExceptionHandler для coroutines)
- Custom event names: только `[a-zA-Z_]`, max 40 символов

**Connections:**
- [[Coroutines-exceptions]] — CEH для отправки ошибок корутин в Crashlytics
- [[Hilt-основы-DI]] — инъекция CrashlyticsManager/AnalyticsManager
