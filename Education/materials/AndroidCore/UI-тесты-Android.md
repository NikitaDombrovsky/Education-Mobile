---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Testing/UI Tests.md
tags:
  - Тестирование
  - Kotlin
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# UI-тесты Android

**Concept:**
UI-тесты проверяют корректность пользовательского интерфейса: отображение данных и реакцию на ввод. Самые медленные и дорогие тесты — также называются **large tests**.

**Mechanism:**
- Эмулируют действия пользователя и проверяют результаты в UI.
- **Android instrumentation tests** — запускаются на реальном устройстве или эмуляторе.
- **Espresso** — основной инструмент, рекомендованный Google для UI-тестирования Android.
- **Robolectric** (с версии 4.0) — позволяет запускать UI-тесты без эмулятора (на JVM).
- **UI Automator** — только для кросс-приложенческого тестирования (взаимодействие между приложениями и системными UI).

**Code Snippet:**
```kotlin
import androidx.test.espresso.Espresso.onView
import androidx.test.espresso.action.ViewActions.click
import androidx.test.espresso.action.ViewActions.typeText
import androidx.test.espresso.assertion.ViewAssertions.matches
import androidx.test.espresso.matcher.ViewMatchers.*
import androidx.test.ext.junit.rules.ActivityScenarioRule
import org.junit.Rule
import org.junit.Test

class LoginActivityTest {

    @get:Rule
    val activityRule = ActivityScenarioRule(LoginActivity::class.java)

    @Test
    fun enterCredentialsAndLogin() {
        onView(withId(R.id.etEmail))
            .perform(typeText("user@example.com"))

        onView(withId(R.id.etPassword))
            .perform(typeText("secret123"))

        onView(withId(R.id.btnLogin))
            .perform(click())

        onView(withId(R.id.tvWelcome))
            .check(matches(isDisplayed()))
    }
}
```

**Pitfalls:**
- UI-тесты хрупкие: ломаются при изменении layout даже без изменения логики
- Медленный запуск на эмуляторе делает CI дорогим
- UI Automator применять только для кросс-приложенческих сценариев — не для обычных UI-тестов

**Connections:**
- [[Пирамида-тестирования]] — верхний уровень, самый узкий
- [[Интеграционные-тесты]] — промежуточный уровень, иногда пересекается с UI-тестами
- [[Robolectric]] — позволяет запускать UI-тесты на JVM без эмулятора
- [[UI-Testing-в-Compose]] — UI-тесты для Jetpack Compose
