---
created_by: Nikita Dombrosky
sources:
  - Material/components/NavigationRail.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — NavigationRail

**Concept:**
Вертикальная навигационная панель для планшетов и десктопных устройств. Располагается сбоку экрана и обеспечивает доступ к 3–7 основным разделам приложения. Каждый элемент — иконка с опциональной меткой.

**Mechanism:**

| Свойство | Значение |
|---|---|
| Ширина контейнера | 80dp по умолчанию |
| Количество элементов | от 3 до 7 |
| Цвет контейнера | `colorSurface` |
| Активный индикатор | `colorSecondaryContainer` |
| Активная иконка | `colorOnSecondaryContainer` |
| Неактивная иконка/текст | `colorOnSurfaceVariant` |

Режимы отображения меток:
- `AUTO` — метки при 3 элементах, только у активного при 4+
- `SELECTED` — только у выбранного
- `LABELED` — у всех
- `UNLABELED` — скрыты

Поддерживает: header (FAB или логотип сверху), badges на иконках.

**Code Snippet:**
```kotlin
var selectedItem by remember { mutableStateOf(0) }
val items = listOf("Главная", "Поиск", "Профиль")
val icons = listOf(Icons.Default.Home, Icons.Default.Search, Icons.Default.Person)

Row(modifier = Modifier.fillMaxSize()) {
    NavigationRail(
        header = {
            // Опциональный FAB в шапке Rail
            FloatingActionButton(
                onClick = { /* действие */ },
                modifier = Modifier.padding(bottom = 8.dp)
            ) {
                Icon(Icons.Default.Add, contentDescription = "Создать")
            }
        }
    ) {
        items.forEachIndexed { index, item ->
            NavigationRailItem(
                selected = selectedItem == index,
                onClick = { selectedItem = index },
                icon = { Icon(icons[index], contentDescription = item) },
                label = { Text(item) }
            )
        }
    }

    // Основной контент справа от Rail
    Box(modifier = Modifier.fillMaxSize()) {
        // экранный контент
    }
}
```

**Pitfalls:**
- `NavigationRail` предназначен для широких экранов (планшеты/десктоп) — на смартфонах используй `NavigationBar` (BottomNavigation).
- Для badge на элементе используй `BadgedBox` внутри `icon` параметра `NavigationRailItem`.
- Не используй `NavigationRail` совместно с `BottomNavigation` на одном экране — выбери один паттерн.
- Header должен быть логически связан с навигацией (FAB для создания, логотип).

**Connections:**
- [[Bottom-Navigation-Drawer]] — BottomNavigation для мобильных устройств
- [[Material-NavigationDrawer]] — NavigationDrawer для планшетов
- [[Navigation-NavController-NavHost]] — навигация между разделами
