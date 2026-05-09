---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Тестирование
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Espresso — UI-тестирование View-based экранов

**Concept:**
Espresso — фреймворк для UI-тестирования View-based Android-приложений. Запускается на эмуляторе/устройстве (`src/androidTest/`). Паттерн: **найти View → выполнить действие → проверить результат**. Автоматическая синхронизация с основным потоком.

**Mechanism:**
- `onView(matcher)` → `ViewInteraction`
- `.perform(action)` — имитация действий пользователя
- `.check(assertion)` — проверка состояния View
- `IdlingResource` — синхронизация с асинхронными операциями
- Espresso НЕ требует `Thread.sleep()` — встроенная синхронизация с Main thread

**Code Snippet:**
```kotlin
// build.gradle.kts
androidTestImplementation("androidx.test.espresso:espresso-core:3.x.x")
androidTestImplementation("androidx.test:rules:1.x.x")
androidTestImplementation("androidx.test.ext:junit:1.x.x")

// Базовый тест
@RunWith(AndroidJUnit4::class)
class LoginActivityTest {

    @get:Rule
    val activityRule = ActivityScenarioRule(LoginActivity::class.java)

    @Test
    fun loginWithValidCredentials_navigatesToHome() {
        // Найти и заполнить поля
        onView(withId(R.id.etEmail))
            .perform(typeText("user@test.com"), closeSoftKeyboard())

        onView(withId(R.id.etPassword))
            .perform(typeText("password123"), closeSoftKeyboard())

        // Нажать кнопку
        onView(withId(R.id.btnLogin))
            .perform(click())

        // Проверить результат
        onView(withId(R.id.tvWelcome))
            .check(matches(isDisplayed()))
        onView(withId(R.id.tvWelcome))
            .check(matches(withText(containsString("Welcome"))))
    }

    @Test
    fun emptyEmail_showsError() {
        onView(withId(R.id.btnLogin)).perform(click())

        onView(withId(R.id.etEmail))
            .check(matches(hasErrorText("Email required")))
    }
}

// ViewMatcher — поиск элементов
onView(withId(R.id.my_view))              // по ID
onView(withText("Button Text"))           // по тексту
onView(withHint("Enter email"))           // по hint
onView(isDisplayed())                     // видимые
onView(allOf(withId(R.id.btn), isDisplayed())) // комбинация

// ViewAction — действия
.perform(click())
.perform(longClick())
.perform(typeText("text"))
.perform(replaceText("new text"))
.perform(clearText())
.perform(scrollTo())
.perform(pressBack())
.perform(closeSoftKeyboard())

// ViewAssertion — проверки
.check(matches(isDisplayed()))
.check(matches(isEnabled()))
.check(matches(withText("Expected")))
.check(matches(isChecked()))
.check(doesNotExist())

// RecyclerView — espresso-contrib
implementation("androidx.test.espresso:espresso-contrib:3.x.x")

onView(withId(R.id.recyclerView))
    .perform(RecyclerViewActions.scrollToPosition<RecyclerView.ViewHolder>(10))
    .perform(RecyclerViewActions.actionOnItemAtPosition<RecyclerView.ViewHolder>(
        0, click()
    ))

// IdlingResource — синхронизация с фоновыми операциями
class NetworkIdlingResource : IdlingResource {
    private var isIdle = true
    private var callback: IdlingResource.ResourceCallback? = null

    fun setIdle(idle: Boolean) {
        isIdle = idle
        if (idle) callback?.onTransitionToIdle()
    }

    override fun getName() = "NetworkIdlingResource"
    override fun isIdleNow() = isIdle
    override fun registerIdleTransitionCallback(callback: IdlingResource.ResourceCallback?) {
        this.callback = callback
    }
}

// Регистрация IdlingResource
@Before
fun setup() {
    IdlingRegistry.getInstance().register(networkIdlingResource)
}

@After
fun tearDown() {
    IdlingRegistry.getInstance().unregister(networkIdlingResource)
}
```

**Pitfalls:**
- Espresso только для View-based UI; для Compose — `createComposeRule()` из `compose-ui-test`
- Без `IdlingResource` → нестабильные (flaky) тесты при асинхронных операциях
- `Thread.sleep()` в тестах Espresso — антипаттерн (используй IdlingResource)
- `ActivityScenarioRule` заменяет устаревший `ActivityTestRule`

**Connections:**
- [[UI-тесты-Android]] — общая информация об UI-тестировании
- [[JUnit5-Mockk]] — JUnit интеграция
