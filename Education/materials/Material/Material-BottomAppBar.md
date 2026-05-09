---
created_by: Nikita Dombrosky
sources:
  - Material/components/BottomAppBar.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — BottomAppBar

**Concept:**
`BottomAppBar` — нижняя панель приложения, размещаемая в слоте `bottomBar` у `Scaffold`. Предоставляет до 4 action-иконок и опциональный якорный FAB.

**Mechanism:**

| Элемент | Описание |
|---|---|
| Navigation icon | Опциональная иконка слева (например, меню) |
| Action items | До 3 иконок справа |
| FAB | Встраивается в `Scaffold` рядом с `BottomAppBar`, позиционируется через `floatingActionButtonPosition` |

UX-правила:
- Использовать, когда нужны сквозные действия, доступные с любого экрана
- Не дублировать `BottomNavigation` — либо одно, либо другое
- FAB при использовании с `BottomAppBar` — единственное основное действие

**Code Snippet:**
```kotlin
Scaffold(
    bottomBar = {
        BottomAppBar(
            actions = {
                IconButton(onClick = { /* меню */ }) {
                    Icon(Icons.Default.Menu, contentDescription = "Меню")
                }
                IconButton(onClick = { /* поиск */ }) {
                    Icon(Icons.Default.Search, contentDescription = "Поиск")
                }
                IconButton(onClick = { /* избранное */ }) {
                    Icon(Icons.Default.Favorite, contentDescription = "Избранное")
                }
            },
            floatingActionButton = {
                FloatingActionButton(
                    onClick = { /* главное действие */ },
                    containerColor = BottomAppBarDefaults.bottomAppBarFabColor,
                    elevation = FloatingActionButtonDefaults.bottomAppBarFabElevation()
                ) {
                    Icon(Icons.Default.Add, contentDescription = "Добавить")
                }
            }
        )
    }
) { paddingValues ->
    // Контент экрана
}
```

**Pitfalls:**
- FAB внутри `BottomAppBar` должен использовать `BottomAppBarDefaults.bottomAppBarFabColor` — иначе цвет не соответствует M3-спецификации
- `BottomAppBar` не предназначен для навигации между разделами — для этого есть `NavigationBar`
- Не более 4 action-иконок суммарно (включая navigation icon)

**Connections:**
- [[Scaffold-TopBar]] — `BottomAppBar` размещается в слоте `bottomBar` Scaffold
- [[Button-кликабельные]] — FAB как основное действие
- [[Bottom-Navigation-Drawer]] — альтернатива для навигационных сценариев
