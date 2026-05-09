---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
  - Kotlin
  - Тестирование
created_at: 2026-04-23
updated_at: 2026-04-23
---

# UI Testing в Compose

**Concept:**
Compose UI-тесты работают через **семантическое дерево** — параллельную структуру, описывающую элементы UI для сервисов доступности и тестов. Тест находит узел по матчеру → выполняет действие → проверяет состояние. Без `ViewPager` и `Espresso` — всё через `ComposeTestRule`.

**Mechanism:**
- **Семантическое дерево** строится параллельно дереву composition и содержит: текст, роли, теги, contentDescription, действия
- `Modifier.semantics { }` — добавляет/расширяет семантику вручную
- `Modifier.testTag("tag")` — вешает тег для поиска в тестах
- `ComposeTestRule` — точка входа: находит узлы, выполняет действия, проверяет состояния
- Тесты выполняются на реальном или эмулируемом устройстве (instrumented tests)

**Code Snippet:**
```kotlin
// Зависимости
// androidTestImplementation("androidx.compose.ui:ui-test-junit4")
// debugImplementation("androidx.compose.ui:ui-test-manifest")

// Объявление TestRule
class MyScreenTest {

    @get:Rule
    val composeTestRule = createComposeRule()
    // createAndroidComposeRule<MainActivity>() — если нужна реальная Activity

    @Test
    fun loginButton_isDisabled_whenFieldsEmpty() {
        composeTestRule.setContent {
            LoginScreen()
        }

        // Поиск узлов
        composeTestRule
            .onNodeWithText("Войти")       // по тексту
            .assertIsNotEnabled()          // проверка состояния

        composeTestRule
            .onNodeWithContentDescription("Логотип")
            .assertIsDisplayed()

        composeTestRule
            .onNodeWithTag("email_field")  // по testTag
            .performTextInput("user@example.com")

        composeTestRule
            .onNodeWithTag("password_field")
            .performTextInput("secret123")

        composeTestRule
            .onNodeWithText("Войти")
            .assertIsEnabled()
            .performClick()

        // Проверка навигации / результата
        composeTestRule
            .onNodeWithText("Главная")
            .assertIsDisplayed()
    }

    @Test
    fun errorMessage_appearsOnInvalidEmail() {
        composeTestRule.setContent { RegistrationScreen() }

        composeTestRule
            .onNodeWithTag("email_field")
            .performTextInput("not-an-email")

        composeTestRule
            .onNodeWithTag("submit_button")
            .performClick()

        composeTestRule
            .onNodeWithText("Некорректный email")
            .assertIsDisplayed()
    }
}

// Разметка для тестов — добавляй testTag
OutlinedTextField(
    modifier = Modifier.testTag("email_field"),
    ...
)

// Полный список действий (perform*)
// performClick()
// performTextInput("text")
// performTextClearance()
// performScrollTo()
// performScrollToIndex(5)
// performTouchInput { swipeLeft() }

// Полный список проверок (assert*)
// assertIsDisplayed()
// assertDoesNotExist()
// assertIsEnabled() / assertIsNotEnabled()
// assertIsSelected() / assertIsNotSelected()
// assertTextEquals("text")
// assertContentDescriptionEquals("desc")
// assert(hasText("partial")) — кастомный матчер

// Поиск множества узлов
composeTestRule.onAllNodesWithTag("list_item").assertCountEquals(5)
```

**Pitfalls:**
- Семантическое дерево может **объединять** дочерние узлы (`mergeDescendants`) — используй `useUnmergedTree = true` если нужен доступ к вложенным узлам
- `onNodeWithText` чувствителен к регистру по умолчанию. Используй `ignoreCase = true` при необходимости
- Тест упадёт если найдено **несколько** узлов по матчеру — уточни матчер или используй `onAllNodes`
- Для тестирования DiepLink/навигации нужен `createAndroidComposeRule<MainActivity>()`
- `testTag` лучше вынести в константы — избегай «магических строк» в тестах

**Connections:**
- [[Accessibility-в-Compose]] — семантическое дерево используется и для TalkBack, и для тестов
- [[Валидация-форм]] — типичный сценарий для UI-тестов
- [[Navigation-NavController-NavHost]] — тестирование переходов между экранами
