---
created_by: Nikita Dombrosky
sources:
  - Material/components/BottomNavigation.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — NavigationBar (Bottom Navigation)

**Concept:**
`NavigationBar` — нижняя навигационная панель для переключения между 3–5 основными разделами приложения. В M3 это переименованный `BottomNavigationView`.

**Mechanism:**

| Свойство | Значение |
|---|---|
| Количество пунктов | 3–5 (меньше — лучше) |
| Активный индикатор | Закрашенный pill вокруг иконки |
| Метки | Всегда видны (M3 убрал режим "selected only") |
| Badge | Через `BadgedBox` внутри иконки |

UX-правила:
- Только для верхнеуровневой навигации — не для вложенных экранов
- Иконка + метка обязательны для accessibility
- Активный элемент получает `colorOnSecondaryContainer` на иконке и `colorSecondaryContainer` как фон индикатора

**Code Snippet:**
```kotlin
val items = listOf("Главная", "Поиск", "Профиль")
val icons = listOf(Icons.Default.Home, Icons.Default.Search, Icons.Default.Person)
var selectedItem by remember { mutableStateOf(0) }

NavigationBar {
    items.forEachIndexed { index, label ->
        NavigationBarItem(
            icon = {
                Icon(icons[index], contentDescription = label)
            },
            label = { Text(label) },
            selected = selectedItem == index,
            onClick = { selectedItem = index }
        )
    }
}

// С badge
NavigationBarItem(
    icon = {
        BadgedBox(badge = { Badge { Text("3") } }) {
            Icon(Icons.Default.Notifications, contentDescription = "Уведомления")
        }
    },
    label = { Text("Уведомления") },
    selected = false,
    onClick = {}
)
```

**Pitfalls:**
- Меньше 3 и больше 5 пунктов — нарушение M3-спецификации
- Не управлять навигацией вручную через индексы в продакшне — использовать `NavController` с `NavDestination`
- `NavigationBar` без меток (`label = null`) нарушает accessibility

**Connections:**
- [[Navigation-NavController-NavHost]] — интеграция с навигацией
- [[Bottom-Navigation-Drawer]] — альтернатива: боковой drawer
- [[Scaffold-TopBar]] — `NavigationBar` размещается в `bottomBar` Scaffold
- [[Material-Badge]] — badge на пунктах навигации
