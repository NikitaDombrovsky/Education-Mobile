---
created_by: Nikita Dombrosky
sources:
  - Material/components/Button.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Button

**Concept:**
Кнопки в M3 — это иерархия из 5 типов с убывающей визуальной весомостью. Выбор типа определяет акцент действия на экране.

**Mechanism:**

| Тип | Compose API | Использование |
|---|---|---|
| Filled | `Button` | Главное действие (одно на экран) |
| Filled Tonal | `FilledTonalButton` | Вторичное важное действие |
| Elevated | `ElevatedButton` | Действие на сложном фоне |
| Outlined | `OutlinedButton` | Альтернативное / отмена |
| Text | `TextButton` | Малозаметное действие, ссылки |
| Icon | `IconButton`, `FilledIconButton`, `OutlinedIconButton`, `FilledTonalIconButton` | Компактные действия без текста |

UX-правила:
- Не более одной `Button` (Filled) на экран — это самый акцентный элемент
- `TextButton` внутри диалогов и карточек
- Иконка в кнопке — только если она добавляет смысл, не декоративная

**Code Snippet:**
```kotlin
// Filled (основное действие)
Button(onClick = { /* действие */ }) {
    Text("Подтвердить")
}

// Filled с иконкой
Button(onClick = {}) {
    Icon(Icons.Default.Check, contentDescription = null)
    Spacer(Modifier.size(ButtonDefaults.IconSpacing))
    Text("Сохранить")
}

// FilledTonal
FilledTonalButton(onClick = {}) {
    Text("Продолжить")
}

// Elevated
ElevatedButton(onClick = {}) {
    Text("Elevated")
}

// Outlined
OutlinedButton(onClick = {}) {
    Text("Отмена")
}

// Text
TextButton(onClick = {}) {
    Text("Подробнее")
}

// Icon Button (варианты)
IconButton(onClick = {}) {
    Icon(Icons.Default.Favorite, contentDescription = "Избранное")
}

FilledIconButton(onClick = {}) {
    Icon(Icons.Default.Add, contentDescription = "Добавить")
}

FilledTonalIconButton(onClick = {}) {
    Icon(Icons.Default.Edit, contentDescription = "Редактировать")
}

OutlinedIconButton(onClick = {}) {
    Icon(Icons.Default.Share, contentDescription = "Поделиться")
}

// Segmented Button (ToggleButton group — аналог MaterialButtonToggleGroup)
var selectedIndex by remember { mutableStateOf(0) }
SingleChoiceSegmentedButtonRow {
    listOf("День", "Неделя", "Месяц").forEachIndexed { index, label ->
        SegmentedButton(
            selected = selectedIndex == index,
            onClick = { selectedIndex = index },
            shape = SegmentedButtonDefaults.itemShape(index, 3)
        ) {
            Text(label)
        }
    }
}
```

**Pitfalls:**
- В Compose нет отдельного `UnelevatedButton` — `Button` является filled по умолчанию
- `IconButton` не имеет собственного фона — для фона использовать `FilledIconButton`
- `Spacer(Modifier.size(ButtonDefaults.IconSpacing))` между иконкой и текстом — стандартный отступ 8dp

**Connections:**
- [[Button-кликабельные]] — расширенная заметка по кликабельным элементам
- [[MaterialTheme]] — цвета кнопок берутся из `colorScheme.primary`
- [[TextField-CheckBox-RadioButton-Switch]] — другие интерактивные элементы формы
