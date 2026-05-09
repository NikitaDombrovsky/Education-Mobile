---
created_by: Nikita Dombrosky
sources:
  - Material/components/List.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — List / ListItem

**Concept:**
`ListItem` — стандартизированный элемент списка с поддержкой 1-3 строк текста, ведущего и завершающего контента. Обеспечивает единообразный вертикальный ритм.

**Mechanism:**

| Вариант | Слоты | Высота |
|---|---|---|
| One-line | `headlineContent` | 56dp |
| Two-line | `headlineContent` + `supportingContent` | 72dp |
| Three-line | `headlineContent` + `supportingContent` + `overlineContent` | 88dp |

Слоты компонента:
- `headlineContent` — основной текст (обязательный)
- `supportingContent` — вспомогательный текст
- `overlineContent` — надзаголовок (мелкий текст над headline)
- `leadingContent` — левый элемент (иконка, аватар, checkbox)
- `trailingContent` — правый элемент (иконка, текст, toggle)

**Code Snippet:**
```kotlin
// One-line ListItem
ListItem(
    headlineContent = { Text("Заголовок элемента") }
)

// Two-line с иконкой
ListItem(
    headlineContent = { Text("Заголовок") },
    supportingContent = { Text("Вспомогательный текст") },
    leadingContent = {
        Icon(Icons.Default.Person, contentDescription = null)
    }
)

// Three-line с аватаром и действием
ListItem(
    headlineContent = { Text("Пользователь") },
    supportingContent = { Text("Последнее сообщение здесь") },
    overlineContent = { Text("Вчера, 18:30") },
    leadingContent = {
        Image(
            painter = painterResource(R.drawable.avatar),
            contentDescription = null,
            modifier = Modifier
                .size(40.dp)
                .clip(CircleShape)
        )
    },
    trailingContent = {
        IconButton(onClick = {}) {
            Icon(Icons.Default.MoreVert, contentDescription = "Ещё")
        }
    }
)

// ListItem с Checkbox
var checked by remember { mutableStateOf(false) }
ListItem(
    headlineContent = { Text("Задача") },
    leadingContent = {
        Checkbox(checked = checked, onCheckedChange = { checked = it })
    },
    modifier = Modifier.clickable { checked = !checked }
)

// Список с divider
LazyColumn {
    items(items) { item ->
        ListItem(
            headlineContent = { Text(item.title) },
            supportingContent = { Text(item.subtitle) },
            leadingContent = {
                Icon(item.icon, contentDescription = null)
            }
        )
        HorizontalDivider(modifier = Modifier.padding(start = 72.dp))
    }
}
```

**Pitfalls:**
- `ListItem` сам по себе не кликабельный — добавлять `Modifier.clickable {}` на уровне компонента
- Не смешивать `leadingContent` разных размеров в одном списке — нарушается выравнивание
- `supportingContent` не переносится автоматически на несколько строк в режиме one-line — для этого нужен three-line режим

**Connections:**
- [[LazyColumn-LazyRow]] — вывод списка `ListItem`
- [[Material-Divider]] — разделители между элементами
- [[TextField-CheckBox-RadioButton-Switch]] — интерактивные элементы в `trailingContent`
- [[Image-Icon]] — иконки и аватары в `leadingContent`
