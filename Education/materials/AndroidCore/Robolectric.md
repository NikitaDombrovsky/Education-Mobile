---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Testing/Robolectric.md
tags:
  - Тестирование
  - Kotlin
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Robolectric

**Concept:**
Robolectric симулирует Android runtime на обычной JVM, позволяя тестировать Android-зависимый код без устройства или эмулятора.

**Mechanism:**
- Выполняется на JVM компьютера — такая же скорость, как у JUnit/Mockito тестов.
- Позволяет использовать Android-классы (Context, Activity, View и т.д.) в локальных тестах.
- Google рекомендует Robolectric для локальных unit-тестов, требующих Android framework.
- С версии 4.0 поддерживает UI-тесты (без эмулятора).
- Считается инструментом на стыке unit и интеграционного тестирования — зависит от того, насколько глубоко тестируется взаимодействие с framework.

**Code Snippet:**
```kotlin
import android.content.Context
import androidx.test.core.app.ApplicationProvider
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.RobolectricTestRunner
import org.robolectric.annotation.Config
import kotlin.test.assertEquals

@RunWith(RobolectricTestRunner::class)
@Config(sdk = [33])
class SharedPreferencesHelperTest {

    private val context: Context = ApplicationProvider.getApplicationContext()

    @Test
    fun `saved value is retrieved correctly`() {
        val prefs = context.getSharedPreferences("test_prefs", Context.MODE_PRIVATE)
        prefs.edit().putString("key", "value").commit()

        val result = prefs.getString("key", null)
        assertEquals("value", result)
    }
}
```

**Pitfalls:**
- Не все Android API реализованы — некоторые вызовы могут бросать `UnsupportedOperationException`
- Симуляция runtime не идентична реальному устройству — критичные UI-тесты всё равно нужно прогонять на эмуляторе
- Требует аннотации `@RunWith(RobolectricTestRunner::class)` — без неё тесты не запустятся

**Connections:**
- [[Unit-тесты]] — Robolectric расширяет возможности unit-тестов на Android-зависимый код
- [[Интеграционные-тесты]] — в широком смысле также относится к этому уровню
- [[UI-тесты-Android]] — с версии 4.0 позволяет запускать UI-тесты без эмулятора
- [[Пирамида-тестирования]] — инструмент, позволяющий держать больше тестов на нижних уровнях пирамиды
