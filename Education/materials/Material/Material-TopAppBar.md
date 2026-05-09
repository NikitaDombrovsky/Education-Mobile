---
created_by: Nikita Dombrosky
sources:
  - Material/components/TopAppBar.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — TopAppBar

**Concept:**
TopAppBar — заголовок экрана с навигацией и действиями. M3 предлагает 4 варианта, отличающихся размером и поведением при прокрутке.

**Mechanism:**
| Вариант | Размер | Когда использовать |
|---|---|---|
| `TopAppBar` | Small (64dp) | Стандартный экран без акцента на заголовке |
| `CenterAlignedTopAppBar` | Small, заголовок по центру | Простые экраны, симметричный дизайн |
| `MediumTopAppBar` | Medium (112dp) | Контентные экраны, заголовок важен |
| `LargeTopAppBar` | Large (152dp) | Главный экран, заголовок — основной акцент |

Medium и Large поддерживают `scrollBehavior` — сворачиваются при прокрутке контента.

**Code Snippet:**
```kotlin
// Простой TopAppBar
TopAppBar(
    title = { Text("Настройки") },
    navigationIcon = {
        IconButton(onClick = { navController.popBackStack() }) {
            Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Назад")
        }
    },
    actions = {
        IconButton(onClick = { }) {
            Icon(Icons.Default.Search, contentDescription = "Поиск")
        }
        IconButton(onClick = { }) {
            Icon(Icons.Default.MoreVert, contentDescription = "Меню")
        }
    }
)

// LargeTopAppBar со scroll behavior в Scaffold
val scrollBehavior = TopAppBarDefaults.exitUntilCollapsedScrollBehavior()

Scaffold(
    topBar = {
        LargeTopAppBar(
            title = { Text("Главная") },
            scrollBehavior = scrollBehavior
        )
    },
    modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection)
) { padding ->
    LazyColumn(contentPadding = padding) {
        items(100) { Text("Элемент $it") }
    }
}
```

**Pitfalls:**
- `nestedScroll(scrollBehavior.nestedScrollConnection)` обязателен для работы scroll behavior
- Не помещай длинный текст в `TopAppBar` (Small) — он обрезается. Используй Medium/Large
- `CenterAlignedTopAppBar` с `navigationIcon` и двумя `actions` — заголовок может не поместиться по центру
- Не смешивай разные варианты TopAppBar в одном потоке экранов

**Connections:**
- [[Scaffold-TopBar]] — интеграция TopAppBar в Scaffold
- [[Navigation-NavController-NavHost]] — navigationIcon для кнопки "Назад"
- [[Material-Button]] — кнопки в actions
