---
created_by: Nikita Dombrosky
sources:
  - Material/components/Search.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Search (SearchBar / SearchView)

**Concept:**
Поиск в M3 состоит из двух компонентов: `SearchBar` — плавающая строка поиска в виде pill-формы, и `SearchView` — полноэкранный режим ввода с историей и результатами. Вместе они создают анимированный UX-паттерн поиска.

**Mechanism:**

| Компонент | Compose M3 | Описание |
|---|---|---|
| SearchBar | `SearchBar` | Плавающая строка поиска (активная) |
| SearchView | `SearchBar` с `active = true` | Полноэкранный режим поиска |
| Режим фиксированный | SearchBar вне `AppBarLayout` | Строка остаётся на месте |
| Режим scroll-away | SearchBar в скроллируемом контенте | Строка скрывается при прокрутке |

Ключевые параметры `SearchBar`:
- `active` — переключает между compact (строка поиска) и expanded (полноэкранный) состоянием
- `query` / `onQueryChange` — текст запроса
- Цвет фона: `colorSurfaceContainerHigh`
- Поддерживает Predictive Back

**Code Snippet:**
```kotlin
var query by remember { mutableStateOf("") }
var active by remember { mutableStateOf(false) }

SearchBar(
    query = query,
    onQueryChange = { query = it },
    onSearch = {
        // Обработка подтверждённого поиска
        active = false
    },
    active = active,
    onActiveChange = { active = it },
    placeholder = { Text("Поиск...") },
    leadingIcon = {
        Icon(Icons.Default.Search, contentDescription = null)
    },
    trailingIcon = {
        if (active) {
            IconButton(onClick = {
                if (query.isNotEmpty()) query = "" else active = false
            }) {
                Icon(Icons.Default.Close, contentDescription = "Очистить")
            }
        }
    },
    modifier = Modifier
        .fillMaxWidth()
        .padding(horizontal = if (active) 0.dp else 16.dp)
) {
    // Контент внутри раскрытого SearchBar:
    // история поиска, подсказки, результаты
    LazyColumn {
        items(listOf("Результат 1", "Результат 2")) { result ->
            ListItem(
                headlineContent = { Text(result) },
                leadingContent = { Icon(Icons.Default.History, contentDescription = null) },
                modifier = Modifier.clickable { query = result; active = false }
            )
        }
    }
}
```

**Pitfalls:**
- При `active = true` `SearchBar` должен занимать весь экран — убирай горизонтальные отступы через условие `if (active) 0.dp else 16.dp`.
- Не используй `windowSoftInputMode = adjustResize` вместе с `SearchBar` — это вызывает глитчи в анимации. Используй `adjustNothing`.
- Иконку "крестика" (очистить/закрыть) добавляй вручную в `trailingIcon` — в M3 Compose она не добавляется автоматически.
- `SearchBar` в Compose M3 (начиная с 1.2.0) — нативный composable. В более ранних версиях использовался через `accompanist` или `TextField`.

**Connections:**
- [[Material-TextField]] — базовый TextField для простых поисковых полей
- [[Scaffold-TopBar]] — интеграция SearchBar в топ-бар
- [[LazyColumn-LazyRow]] — отображение результатов поиска
