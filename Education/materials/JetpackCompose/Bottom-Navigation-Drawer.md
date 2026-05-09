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

# Bottom Navigation и Navigation Drawer

**Concept:**
`NavigationBar` (нижняя панель) и `NavigationDrawer` (боковое меню) — компоненты Material 3 для переключения между основными разделами приложения. Интегрируются с `NavController` через `currentBackStackEntryAsState()` для отслеживания активного маршрута.

**Mechanism:**
Оба компонента располагаются внутри `Scaffold` — он предоставляет слоты `bottomBar` и `drawerContent`. Активный элемент определяется через `navBackStackEntry?.destination?.route` — UI автоматически обновляется при смене экрана. Выбор элемента — это State Hoisting: состояние `selectedItem` поднято до уровня, где доступен `navController`.

Темы (цвета, иконки выбранного состояния) пробрасываются через `CompositionLocal` Material 3 — компоненты автоматически поддерживают Dark/Light Theme.

**Code Snippet:**
```kotlin
// Модель пункта навигации
sealed class BottomNavItem(
    val route: String,
    val label: String,
    val icon: ImageVector
) {
    object Home : BottomNavItem("home", "Главная", Icons.Default.Home)
    object Search : BottomNavItem("search", "Поиск", Icons.Default.Search)
    object Profile : BottomNavItem("profile", "Профиль", Icons.Default.Person)
}

val navItems = listOf(
    BottomNavItem.Home,
    BottomNavItem.Search,
    BottomNavItem.Profile
)

@Composable
fun MainScreen() {
    val navController = rememberNavController()
    val navBackStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = navBackStackEntry?.destination?.route

    Scaffold(
        bottomBar = {
            NavigationBar {
                navItems.forEach { item ->
                    NavigationBarItem(
                        selected = currentRoute == item.route,
                        onClick = {
                            navController.navigate(item.route) {
                                // Возврат к startDestination вместо накопления стека
                                popUpTo(navController.graph.startDestinationId) {
                                    saveState = true
                                }
                                launchSingleTop = true
                                restoreState = true
                            }
                        },
                        icon = { Icon(item.icon, contentDescription = item.label) },
                        label = { Text(item.label) }
                    )
                }
            }
        }
    ) { paddingValues ->
        NavHost(
            navController = navController,
            startDestination = BottomNavItem.Home.route,
            modifier = Modifier.padding(paddingValues)
        ) {
            composable(BottomNavItem.Home.route) { HomeScreen() }
            composable(BottomNavItem.Search.route) { SearchScreen() }
            composable(BottomNavItem.Profile.route) { ProfileScreen() }
        }
    }
}

// Navigation Drawer (боковое меню)
@Composable
fun DrawerScreen() {
    val drawerState = rememberDrawerState(DrawerValue.Closed)
    val scope = rememberCoroutineScope()

    ModalNavigationDrawer(
        drawerState = drawerState,
        drawerContent = {
            ModalDrawerSheet {
                Text("Меню", modifier = Modifier.padding(16.dp))
                HorizontalDivider()
                NavigationDrawerItem(
                    label = { Text("Главная") },
                    selected = false,
                    onClick = { scope.launch { drawerState.close() } }
                )
            }
        }
    ) {
        // Основной контент
        Scaffold(
            topBar = {
                TopAppBar(
                    title = { Text("App") },
                    navigationIcon = {
                        IconButton(onClick = { scope.launch { drawerState.open() } }) {
                            Icon(Icons.Default.Menu, contentDescription = "Меню")
                        }
                    }
                )
            }
        ) { padding ->
            // NavHost или контент экрана
        }
    }
}
```

**Pitfalls:**
- Без `saveState = true` / `restoreState = true` — при возврате на вкладку состояние (scroll, данные) сбрасывается
- Без `launchSingleTop = true` — повторный клик по текущей вкладке создаёт дубликат в стеке
- Без `popUpTo(startDestinationId)` — стек растёт бесконтрольно при переключении вкладок
- `currentBackStackEntryAsState()` — единственный реактивный способ получить текущий маршрут в Compose
- Bottom Sheet (`ModalBottomSheet`) — альтернатива Drawer для быстрых действий без полноценной навигации

**Connections:**
- [[Navigation-NavController-NavHost]] — NavController и NavHost
- [[Navigation-аргументы-вложенные-графы]] — вложенные графы для каждой вкладки
- [[Scaffold-TopBar]] — Scaffold как основной контейнер макета
- [[MaterialTheme]] — автоматическая стилизация компонентов навигации
