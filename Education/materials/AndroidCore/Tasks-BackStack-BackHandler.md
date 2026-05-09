---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
  - JetpackCompose
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Tasks & Back Stack + BackHandler в Compose

**Concept:**
Task — набор Activity (или Compose-экранов), сгруппированных в стек LIFO. Пользователь «идёт назад» через этот стек. В Compose — `NavController` управляет стеком; `BackHandler` перехватывает нажатие системной кнопки Back.

**Mechanism:**

**Tasks (Activity-уровень):**
- Task = стек Activity (LIFO)
- Нажатие Back → pop верхней Activity → отображение предыдущей
- На базовой Activity → задача завершается, возврат к launcher/предыдущей задаче
- `FLAG_ACTIVITY_NEW_TASK` — запустить в новой задаче

**Back Stack в Compose Navigation:**
- `NavController.navigate(route)` → push экрана на стек
- `navController.popBackStack()` → pop текущего экрана
- `popUpTo(route, inclusive)` — очистить до определённого маршрута

**BackHandler:**
- Composable-функция для перехвата системного Back
- `enabled = true` → лямбда вызывается вместо стандартного поведения
- `enabled = false` → стандартное поведение возобновляется

**Code Snippet:**
```kotlin
// BackHandler — перехват кнопки Back
@Composable
fun SearchScreen(onBack: () -> Unit) {
    var isSearchActive by remember { mutableStateOf(false) }

    // Перехватываем Back только когда поиск активен
    BackHandler(enabled = isSearchActive) {
        isSearchActive = false // закрываем поиск вместо выхода с экрана
    }

    // ... UI
}

// Подтверждение выхода
@Composable
fun EditScreen(hasUnsavedChanges: Boolean, onBack: () -> Unit) {
    var showDialog by remember { mutableStateOf(false) }

    BackHandler(enabled = hasUnsavedChanges) {
        showDialog = true
    }

    if (showDialog) {
        AlertDialog(
            onDismissRequest = { showDialog = false },
            confirmButton = {
                TextButton(onClick = { showDialog = false; onBack() }) {
                    Text("Выйти")
                }
            },
            dismissButton = {
                TextButton(onClick = { showDialog = false }) { Text("Остаться") }
            },
            text = { Text("Есть несохранённые изменения") }
        )
    }
}

// NavController Back Stack управление
@Composable
fun AppNavigation() {
    val navController = rememberNavController()
    val backStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = backStackEntry?.destination?.route

    NavHost(navController, startDestination = "home") {
        composable("home") { HomeScreen(
            onNavigate = { navController.navigate("detail") }
        ) }
        composable("detail") { DetailScreen(
            onBack = { navController.popBackStack() }
        ) }
        composable("profile") { ProfileScreen() }
    }
}

// popUpTo — очистка стека при логауте
navController.navigate("login") {
    popUpTo("home") { inclusive = true } // убираем home из стека
}

// launchSingleTop — не создавать дубликат
navController.navigate("home") {
    launchSingleTop = true
}

// FLAG_ACTIVITY_NEW_TASK — для запуска из не-Activity контекста
val intent = Intent(context, MainActivity::class.java).apply {
    flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
}
context.startActivity(intent)
```

**shouldShowArrowBack паттерн:**
```kotlin
class AppState(val navController: NavHostController) {
    private val screensWithArrowBack = listOf("detail", "profile", "settings")

    val shouldShowArrowBack: Boolean
        @Composable get() = navController
            .currentBackStackEntryAsState()
            .value?.destination?.route in screensWithArrowBack

    fun popUp() = navController.popBackStack()
}
```

**Pitfalls:**
- Несколько `BackHandler` на одном экране → работает только последний (по дереву composable)
- `BackHandler(enabled = false)` — не удаляет перехватчик, но пропускает стандартное поведение
- `popBackStack()` → `false` если стек пуст — обрабатывай возврат
- `popUpTo` без `inclusive = true` → destination остаётся в стеке

**Connections:**
- [[JetpackCompose-Navigation]] — полная навигация в Compose
- [[Activity-Lifecycle]] — lifecycle Activity при Back
