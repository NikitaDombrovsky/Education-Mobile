---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Архитектура
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Navigation — NavController и NavHost

**Concept:**
Навигация в Compose — декларативный навигационный граф: экраны — **узлы**, переходы — **рёбра**. `NavController` управляет стеком экранов, `NavHost` отрисовывает текущий узел. UI — это функция от состояния навигации: при смене маршрута происходит рекомпозиция.

**Mechanism:**
Концепция **Single Activity**: вся навигация внутри одной Activity, без фрагментов. Каждый экран — `composable`-функция, зарегистрированная в графе. `NavController` доступен через `rememberNavController()` и может пробрасываться через параметры или `CompositionLocal`.

**Code Snippet:**
```kotlin
// Зависимость
// implementation("androidx.navigation:navigation-compose:x.x.x")

@Composable
fun AppNavigation() {
    val navController = rememberNavController()

    NavHost(
        navController = navController,
        startDestination = "home"
    ) {
        composable("home") {
            HomeScreen(
                onNavigateToDetail = { id ->
                    navController.navigate("detail/$id")
                }
            )
        }

        composable("detail/{itemId}") { backStackEntry ->
            val itemId = backStackEntry.arguments?.getString("itemId")
            DetailScreen(itemId = itemId)
        }

        composable("settings") {
            SettingsScreen()
        }
    }
}

// Переход на новый экран
navController.navigate("settings")

// Возврат назад
navController.popBackStack()

// Переход с очисткой стека (например, после логина)
navController.navigate("home") {
    popUpTo("login") { inclusive = true }
}

// Избегание дублирующихся экранов при повторном нажатии
navController.navigate("profile") {
    launchSingleTop = true
}
```

**Pitfalls:**
- Не передавай `navController` глубоко в дерево — передавай лямбды (`onNavigate: () -> Unit`) или используй `CompositionLocal`
- `navigate()` вызывается из UI-событий, не напрямую из ViewModel — иначе нарушается UDF
- Для событий навигации из ViewModel используй `SharedFlow` + `LaunchedEffect` на стороне UI
- При использовании KMP — стандартный `androidx.navigation` не подходит, смотри Voyager / Decompose

**Connections:**
- [[Navigation-аргументы-вложенные-графы]] — передача данных между экранами
- [[Bottom-Navigation-Drawer]] — интеграция NavController с нижней навигацией
- [[Deep-Linking]] — обработка внешних ссылок через навигационный граф
- [[ViewModel-в-Compose]] — события навигации из ViewModel через SharedFlow
