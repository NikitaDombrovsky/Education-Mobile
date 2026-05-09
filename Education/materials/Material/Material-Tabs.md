---
created_by: Nikita Dombrosky
sources:
  - Material/components/Tabs.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Tabs

**Concept:**
Tabs — навигация по вкладкам, организующая контент по категориям на одном экране. В M3 существуют Primary Tabs (под TopAppBar) и Secondary Tabs (внутри контента).

**Mechanism:**
| Вариант | Когда использовать |
|---|---|
| `PrimaryTabRow` / `PrimaryScrollableTabRow` | Основная навигация под TopAppBar |
| `SecondaryTabRow` / `SecondaryScrollableTabRow` | Фильтрация/сортировка внутри контента |

- Фиксированные табы — все вкладки видны одновременно, одинаковой ширины
- Scrollable табы — вкладок больше чем помещается на экране, можно прокручивать

**Code Snippet:**
```kotlin
var selectedTab by remember { mutableIntStateOf(0) }
val tabs = listOf("Рейсы", "Отели", "Машины")

// Primary фиксированные
PrimaryTabRow(selectedTabIndex = selectedTab) {
    tabs.forEachIndexed { index, title ->
        Tab(
            selected = selectedTab == index,
            onClick = { selectedTab = index },
            text = { Text(title) }
        )
    }
}

// Primary с иконками и текстом
PrimaryTabRow(selectedTabIndex = selectedTab) {
    tabs.forEachIndexed { index, title ->
        Tab(
            selected = selectedTab == index,
            onClick = { selectedTab = index },
            icon = { Icon(Icons.Default.Flight, contentDescription = null) },
            text = { Text(title) }
        )
    }
}

// Прокручиваемые
PrimaryScrollableTabRow(selectedTabIndex = selectedTab) {
    tabs.forEachIndexed { index, title ->
        Tab(
            selected = selectedTab == index,
            onClick = { selectedTab = index },
            text = { Text(title) }
        )
    }
}
```

**Pitfalls:**
- Не используй более 5-6 вкладок в фиксированном режиме — используй ScrollableTabRow
- Tabs не заменяют BottomNavigationBar — Tabs для контента на одном экране, BottomNav для разных экранов
- Secondary Tabs имеют меньший визуальный вес — не смешивай Primary и Secondary на одном экране

**Connections:**
- [[Bottom-Navigation-Drawer]] — альтернативный вид навигации
- [[Scaffold-TopBar]] — Tabs обычно располагают под TopAppBar
- [[Navigation-NavController-NavHost]] — интеграция с навигацией
