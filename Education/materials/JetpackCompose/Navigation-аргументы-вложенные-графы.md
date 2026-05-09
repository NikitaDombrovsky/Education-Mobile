---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Navigation — Аргументы и вложенные графы

## Аргументы

**Concept:**
Между экранами передаются данные через URL-подобные маршруты. Аргументы встраиваются прямо в route-строку: `"detail/{itemId}"`. Из `backStackEntry` извлекаются через `arguments?.getString("key")`.

> **Правило:** Передавай только **ID** объекта, а не сам объект — это предотвращает рассинхронизацию данных между экранами (например, если пользователь поставил лайк на одном экране, другой экран получит актуальные данные по ID из репозитория).

**Mechanism:**
- **Обязательный аргумент**: встроен в путь → `"screen/{arg}"` — если не передан, маршрут не совпадёт
- **Опциональный аргумент**: передаётся как query-параметр → `"screen?arg={arg}"`, имеет `defaultValue`
- **NavType** — тип аргумента (`StringType`, `IntType`, `BoolType`, `FloatType`, `LongType`)
- **Объекты**: передавать через Parcelable/Serializable или сериализовать в JSON-строку. Нативная передача объектов убрана в новых версиях — рекомендуется передача по ID

**Code Snippet:**
```kotlin
// Обязательный аргумент в маршруте
composable(
    route = "detail/{itemId}",
    arguments = listOf(
        navArgument("itemId") { type = NavType.IntType }
    )
) { backStackEntry ->
    val itemId = backStackEntry.arguments?.getInt("itemId") ?: return@composable
    DetailScreen(itemId = itemId)
}

// Переход с аргументом
navController.navigate("detail/42")

// Опциональный аргумент (query-param)
composable(
    route = "search?query={query}",
    arguments = listOf(
        navArgument("query") {
            type = NavType.StringType
            nullable = true
            defaultValue = null
        }
    )
) { backStackEntry ->
    val query = backStackEntry.arguments?.getString("query")
    SearchScreen(initialQuery = query)
}

// Переход — опциональный параметр можно опустить
navController.navigate("search")
navController.navigate("search?query=jetpack")

// Объект: сериализуй в строку (или передавай по ID!)
navController.navigate("profile/${Uri.encode(Json.encodeToString(user))}")
```

**Pitfalls:**
- Не передавай тяжёлые объекты напрямую — только примитивы или ID
- Parcelable-подход устарел в типобезопасной навигации (Navigation 2.8+)
- При `nullable = true` обязательно указывай `defaultValue = null`
- Аргумент в маршруте чувствителен к кодировке — используй `Uri.encode()` для строк со спецсимволами

---

## Вложенные графы

**Concept:**
Навигационный граф можно разбить на **субграфы** — вложенные блоки `navigation()` внутри `NavHost`. Каждый субграф имеет свой `startDestination` и route. Используется для группировки экранов одного потока (онбординг, авторизация, настройки с вкладками).

**Mechanism:**
Вложенный граф — это узел в главном графе. При навигации к его route — NavController входит в субграф и показывает его `startDestination`. Внутренние маршруты субграфа недоступны снаружи напрямую (инкапсуляция).

Побочные эффекты вложенного потока привязаны к жизненному циклу host-composable: если родительский экран уходит — вложенная навигация прекращается.

**Code Snippet:**
```kotlin
NavHost(
    navController = navController,
    startDestination = "auth"
) {
    // Вложенный граф авторизации
    navigation(
        startDestination = "login",
        route = "auth"
    ) {
        composable("login") { LoginScreen(navController) }
        composable("register") { RegisterScreen(navController) }
        composable("forgot_password") { ForgotPasswordScreen(navController) }
    }

    // Вложенный граф настроек
    navigation(
        startDestination = "settings_main",
        route = "settings"
    ) {
        composable("settings_main") { SettingsScreen(navController) }
        composable("settings_notifications") { NotificationsSettingsScreen() }
        composable("settings_theme") { ThemeSettingsScreen() }
    }

    // Обычный экран вне субграфов
    composable("home") { HomeScreen(navController) }
}

// Переход к субграфу (откроет его startDestination)
navController.navigate("auth")
navController.navigate("settings")

// Переход напрямую к экрану внутри субграфа
navController.navigate("settings_notifications")

// Выход из субграфа обратно на home, очистив стек авторизации
navController.navigate("home") {
    popUpTo("auth") { inclusive = true }
}
```

**Pitfalls:**
- Route субграфа и route его `startDestination` должны быть **разными** строками
- Вложенность более 2 уровней усложняет граф — рассмотри декомпозицию через отдельные `NavHost`
- Для навигации между субграфами из ViewModel — используй `SharedFlow` + `LaunchedEffect` на стороне UI

**Connections:**
- [[Navigation-NavController-NavHost]] — основы навигации, NavHost и NavController
- [[Bottom-Navigation-Drawer]] — интеграция нижней навигации с субграфами
- [[Deep-Linking]] — обработка внешних ссылок в навигационном графе
- [[ViewModel-в-Compose]] — события навигации из ViewModel через SharedFlow
