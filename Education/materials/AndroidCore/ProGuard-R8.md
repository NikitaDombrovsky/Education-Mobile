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

# ProGuard / R8 — минификация и обфускация

**Concept:**
R8 — замена ProGuard, включён по умолчанию с AGP 3.4+. Три задачи: **Shrinking** (удаление неиспользуемого кода/ресурсов) + **Obfuscation** (переименование) + **Optimization** (оптимизация байткода). Применяется только в `release`-сборке.

**Mechanism:**
- **Shrinking** — удаляет классы/методы/поля, не достижимые из Entry Points
- **Obfuscation** — переименовывает в короткие имена (`a`, `b`, `c`)
- **Optimization** — inline, constant folding, dead code elimination
- `proguard-rules.pro` — правила исключений из обфускации
- `mapping.txt` — файл для дешифровки stack traces (хранить для каждого релиза!)

**Code Snippet:**
```kotlin
// build.gradle.kts
android {
    buildTypes {
        release {
            isMinifyEnabled = true        // shrinking + obfuscation
            isShrinkResources = true      // удаление неиспользуемых ресурсов
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
        debug {
            isMinifyEnabled = false       // отключено для отладки
        }
    }
}
```

```proguard
# proguard-rules.pro

# Сохранить data classes для Gson/Moshi/Retrofit
-keep class com.example.myapp.data.model.** { *; }
-keepclassmembers class com.example.myapp.data.model.** { *; }

# Retrofit — сохранить интерфейсы и аннотации
-keep class retrofit2.** { *; }
-keepclasseswithmembers class * {
    @retrofit2.http.* <methods>;
}
-keepattributes Signature, Exceptions

# Сохранить метаданные Kotlin (важно для корутин и reflection)
-keepattributes *Annotation*, EnclosingMethod, InnerClasses, Signature
-keepclassmembers class kotlin.Metadata { *; }

# Gson
-keepattributes Signature
-keep class com.google.gson.** { *; }
-keep class * implements com.google.gson.TypeAdapterFactory { *; }

# Enum
-keepclassmembers enum * {
    public static **[] values();
    public static ** valueOf(java.lang.String);
}

# Serializable
-keepclassmembers class * implements java.io.Serializable {
    static final long serialVersionUID;
    private static final java.io.ObjectStreamField[] serialPersistentFields;
    private void writeObject(java.io.ObjectOutputStream);
    private void readObject(java.io.ObjectInputStream);
    java.lang.Object writeReplace();
    java.lang.Object readResolve();
}

# Подавить предупреждения для отдельных библиотек
-dontwarn okhttp3.**
-dontwarn org.conscrypt.**
```

**Дешифровка stack trace (mapping.txt):**
```bash
# Через retrace инструмент
retrace.bat -verbose mapping.txt obfuscated-trace.txt

# Или через Firebase Crashlytics (автоматически, если загрузить mapping.txt)
```

**Часто встречаемые проблемы:**
| Симптом | Причина | Решение |
|---|---|---|
| `NullPointerException` в release | Поля data class переименованы | `-keep class ... { *; }` |
| Пустые объекты после JSON парсинга | То же | `-keepclassmembers` |
| Crash в Retrofit | Аннотации удалены | `-keepclasseswithmembers` |
| Kotlin metadata errors | Метаданные удалены | `-keepattributes Signature` |

**Pitfalls:**
- Всегда тестировать **release-сборку** перед публикацией
- `mapping.txt` — сохранять для каждого релиза (нужен для дешифровки crash reports)
- `isShrinkResources = true` работает только вместе с `isMinifyEnabled = true`
- `@Keep` аннотация — альтернатива правилам в `.pro` файле

**Connections:**
- [[Baseline-Profiles]] — R8 обязателен для Baseline Profiles
- [[Firebase-Crashlytics-Analytics]] — mapping.txt для автодешифровки крашей
