---
created_by: Nikita Dombrosky
sources:
  - Мобилка (NotebookLM)
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23, среда, апрель 23-го 2026
updated_at: 2026-04-23, среда, апрель 23-го 2026
---

# Scaffold и TopAppBar

**Concept:**
`Scaffold` — основной контейнер-скелет экрана в Material 3. Предоставляет слоты для стандартных UI-элементов (topBar, bottomBar, FAB и др.) и автоматически управляет их расположением и отступами. `TopAppBar` — компонент верхней панели с заголовком, иконками навигации и действиями.

**Mechanism:**

### Scaffold

Scaffold принимает именованные слоты — composable-лямбды для каждой зоны экрана:

| Слот | Назначение |
|---|---|
| `topBar` | Верхняя панель (TopAppBar) |
| `bottomBar` | Нижняя панель навигации |
| `floatingActionButton` | FAB |
| `snackbarHost` | Хост для Snackbar |
| `content` | Основной контент — принимает `PaddingValues` |

> **Важно:** `content` лямбда получает `paddingValues` — их **обязательно** нужно применить к контенту через `Modifier.padding(paddingValues)`, иначе контент окажется под topBar/bottomBar.

### TopAppBar (Material 3)

Три варианта в зависимости от размера и расположения заголовка:

| Компонент | Заголовок | Применение |
|---|---|---|
| `CenterAlignedTopAppBar` | По центру | Простые экраны |
| `TopAppBar` | Слева | Стандартный экран |
| `MediumTopAppBar` | Снизу (средний) | Экраны с контентом |
| `LargeTopAppBar` | Снизу (большой) | Детальные экраны |

### scrollBehavior

Позволяет TopAppBar сворачиваться при скролле контента. Привязывается к `LazyColumn` через `nestedScroll`.

Типы поведения:
- `TopAppBarDefaults.pinnedScrollBehavior()` — панель остаётся, меняется только elevation
- `TopAppBarDefaults.enterAlwaysScrollBehavior()` — скрывается при скролле вниз, появляется при скролле вверх
- `TopAppBarDefaults.exitUntilCollapsedScrollBehavior()` — для Large/MediumTopAppBar, сворачивается до минимального размера

**Code Snippet:**
```kotlin
// Базовый Scaffold с CenterAlignedTopAppBar
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun MyScreen() {
    val scrollBehavior = TopAppBarDefaults.enterAlwaysScrollBehavior()

    Scaffold(
        modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
        topBar = {
            CenterAlignedTopAppBar(
                title = { Text("Заголовок") },
                navigationIcon = {
                    IconButton(onClick = { /* назад */ }) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Назад")
                    }
                },
                actions = {
                    IconButton(onClick = { /* действие */ }) {
                        Icon(Icons.Default.Settings, contentDescription = "Настройки")
                    }
                },
                scrollBehavior = scrollBehavior
            )
        },
        bottomBar = {
            // NavigationBar или BottomAppBar
        },
        floatingActionButton = {
            FloatingActionButton(onClick = { /* клик */ }) {
                Icon(Icons.Default.Add, contentDescription = "Добавить")
            }
        },
        snackbarHost = { SnackbarHost(it) }
    ) { paddingValues ->
        // Обязательно применяем paddingValues!
        LazyColumn(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues) // ← критично
        ) {
            items(100) { index ->
                Text("Элемент $index", modifier = Modifier.padding(16.dp))
            }
        }
    }
}

// LargeTopAppBar со scrollBehavior exitUntilCollapsed
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DetailScreen() {
    val scrollBehavior = TopAppBarDefaults.exitUntilCollapsedScrollBehavior()

    Scaffold(
        modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
        topBar = {
            LargeTopAppBar(
                title = { Text("Детальный экран") },
                scrollBehavior = scrollBehavior
            )
        }
    ) { paddingValues ->
        LazyColumn(
            contentPadding = paddingValues // альтернативный способ через contentPadding
        ) {
            // контент
        }
    }
}
```

**Pitfalls:**
- `paddingValues` из `content` лямбды **нельзя игнорировать** — контент уйдёт под системные бары и topBar
- `scrollBehavior` требует `Modifier.nestedScroll(scrollBehavior.nestedScrollConnection)` на `Scaffold`, иначе сворачивание не работает
- `LargeTopAppBar` и `MediumTopAppBar` используют только `exitUntilCollapsedScrollBehavior` — другие типы не дают эффекта сворачивания заголовка
- Большинство API `TopAppBar` помечены `@ExperimentalMaterial3Api` — нужна аннотация `@OptIn`
- Не создавай отдельный `SnackbarHostState` вручную если не нужен — используй `rememberScaffoldState` паттерн с `SnackbarHostState`

**Connections:**
- [[Bottom-Navigation-Drawer]] — нижняя панель навигации в слоте `bottomBar`
- [[MaterialTheme]] — цвета и типографика применяются к компонентам Scaffold автоматически
- [[LazyColumn-LazyRow]] — интеграция `scrollBehavior` через `nestedScroll` с `LazyColumn`
