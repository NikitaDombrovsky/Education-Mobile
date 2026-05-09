---
created_by: Nikita Dombrosky
sources:
  - Material/components/Chip.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Chip

**Concept:**
Chip — компактный интерактивный элемент для представления тега, фильтра, действия или введённых данных. Четыре типа с разным UX-назначением.

**Mechanism:**

| Тип | Compose API | Назначение |
|---|---|---|
| Assist | `AssistChip` | Умное действие / ярлык (не выбирается) |
| Filter | `FilterChip` | Фильтрация, может быть выбран |
| Input | `InputChip` | Введённые данные (email, тег), может быть удалён |
| Suggestion | `SuggestionChip` | Предложенный вариант (не выбирается) |

UX-правила:
- Chips всегда идут группой — одиночный chip смотрится странно
- `FilterChip` — единственный, у которого есть визуально выраженное состояние `selected`
- `InputChip` часто содержит крестик для удаления
- Группу chips размещать в `FlowRow` (перенос строк) или `LazyRow` (горизонтальный скролл)

**Code Snippet:**
```kotlin
// AssistChip
AssistChip(
    onClick = { /* вызвать действие */ },
    label = { Text("Добавить в календарь") },
    leadingIcon = {
        Icon(Icons.Default.CalendarToday, contentDescription = null)
    }
)

// FilterChip
var selected by remember { mutableStateOf(false) }
FilterChip(
    selected = selected,
    onClick = { selected = !selected },
    label = { Text("Бесплатно") },
    leadingIcon = if (selected) {
        { Icon(Icons.Default.Check, contentDescription = null) }
    } else null
)

// InputChip (с удалением)
var showChip by remember { mutableStateOf(true) }
if (showChip) {
    InputChip(
        selected = false,
        onClick = {},
        label = { Text("user@example.com") },
        trailingIcon = {
            Icon(
                Icons.Default.Close,
                contentDescription = "Удалить",
                modifier = Modifier.clickable { showChip = false }
            )
        }
    )
}

// SuggestionChip
SuggestionChip(
    onClick = { /* применить предложение */ },
    label = { Text("Кофе без сахара") }
)

// Группа FilterChip в FlowRow
val filters = listOf("Новые", "Популярные", "Бесплатные")
val selected = remember { mutableStateListOf(true, false, false) }

FlowRow(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
    filters.forEachIndexed { index, label ->
        FilterChip(
            selected = selected[index],
            onClick = { selected[index] = !selected[index] },
            label = { Text(label) }
        )
    }
}
```

**Pitfalls:**
- `AssistChip` и `SuggestionChip` не имеют состояния `selected` — не пытаться его эмулировать
- `FlowRow` доступен из `androidx.compose.foundation.layout` (экспериментальный API)
- Не вкладывать chips в `Column` вертикально — это не соответствует UX-паттерну

**Connections:**
- [[remember-mutableStateOf]] — управление состоянием FilterChip
- [[LazyColumn-LazyRow]] — горизонтальная прокрутка группы chips
- [[TextField-CheckBox-RadioButton-Switch]] — chips как альтернатива checkboxes в фильтрах
