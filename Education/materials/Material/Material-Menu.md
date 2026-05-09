---
created_by: Nikita Dombrosky
sources:
  - Material/components/Menu.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Menu (DropdownMenu)

**Concept:**
Меню отображает список вариантов выбора на временной поверхности. Появляется при взаимодействии пользователя с кнопкой, иконкой или другим элементом управления.

**Mechanism:**

| Тип | Compose M3 | Описание |
|---|---|---|
| Dropdown menu | `DropdownMenu` | Всплывающий список вариантов |
| Exposed dropdown | `ExposedDropdownMenuBox` + `ExposedDropdownMenu` | Меню с видимым текущим значением в поле ввода |
| Overflow menu | `TopAppBar` actions + `DropdownMenu` | Меню переполнения в TopAppBar |

Правила:
- Dropdown menu используй для списка действий, не требующих постоянного отображения.
- Exposed dropdown используй, когда нужно показать текущий выбор внутри формы.
- Не более одного меню видимо одновременно.
- Фон контейнера: `colorSurfaceContainer`, elevation `3dp`.

**Code Snippet:**
```kotlin
// DropdownMenu — всплывающий список
var expanded by remember { mutableStateOf(false) }

Box {
    IconButton(onClick = { expanded = true }) {
        Icon(Icons.Default.MoreVert, contentDescription = "Меню")
    }
    DropdownMenu(
        expanded = expanded,
        onDismissRequest = { expanded = false }
    ) {
        DropdownMenuItem(
            text = { Text("Редактировать") },
            onClick = { expanded = false }
        )
        DropdownMenuItem(
            text = { Text("Удалить") },
            onClick = { expanded = false }
        )
    }
}

// ExposedDropdownMenu — выбор из списка в форме
var selectedItem by remember { mutableStateOf("Элемент 1") }
var menuExpanded by remember { mutableStateOf(false) }
val items = listOf("Элемент 1", "Элемент 2", "Элемент 3")

ExposedDropdownMenuBox(
    expanded = menuExpanded,
    onExpandedChange = { menuExpanded = it }
) {
    OutlinedTextField(
        value = selectedItem,
        onValueChange = {},
        readOnly = true,
        label = { Text("Выберите") },
        trailingIcon = { ExposedDropdownMenuDefaults.TrailingIcon(expanded = menuExpanded) },
        modifier = Modifier.menuAnchor()
    )
    ExposedDropdownMenu(
        expanded = menuExpanded,
        onDismissRequest = { menuExpanded = false }
    ) {
        items.forEach { item ->
            DropdownMenuItem(
                text = { Text(item) },
                onClick = {
                    selectedItem = item
                    menuExpanded = false
                },
                contentPadding = ExposedDropdownMenuDefaults.ItemContentPadding
            )
        }
    }
}
```

**Pitfalls:**
- `DropdownMenu` в Compose не привязан к `CoordinatorLayout` — позиционирование идёт относительно родительского `Box`.
- Для `ExposedDropdownMenuBox` обязательно добавляй `Modifier.menuAnchor()` к `TextField`, иначе меню появится в неверном месте.
- Не смешивай логику `DropdownMenu` и `ExposedDropdownMenu` — это два разных паттерна.
- `readOnly = true` на `TextField` внутри `ExposedDropdownMenuBox` предотвращает ввод текста пользователем.

**Connections:**
- [[Material-TextField]] — TextField, на базе которого строится ExposedDropdownMenu
- [[Scaffold-TopBar]] — TopAppBar с overflow menu
- [[Button-кликабельные]] — кнопки для триггера меню
