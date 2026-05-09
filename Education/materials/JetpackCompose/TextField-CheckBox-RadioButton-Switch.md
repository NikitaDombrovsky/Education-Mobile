---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# TextField, CheckBox, RadioButton, Switch

**Concept:**
Компоненты ввода и выбора. Все следуют одному принципу: **не хранят состояние внутри** — текущее значение передаётся снаружи, изменение сообщается через коллбэк. Это stateless-подход и State Hoisting по умолчанию.

**Mechanism:**
Паттерн одинаков для всех:
- `value` / `checked` — текущее значение (данные текут вниз)
- `onValueChange` / `onCheckedChange` — событие при изменении (событие течёт вверх)

**Code Snippet:**
```kotlin
// TextField
var text by remember { mutableStateOf("") }

TextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("Имя") },
    placeholder = { Text("Введите имя") },
    leadingIcon = { Icon(Icons.Default.Person, contentDescription = null) },
    trailingIcon = {
        if (text.isNotEmpty()) {
            IconButton(onClick = { text = "" }) {
                Icon(Icons.Default.Clear, contentDescription = "Очистить")
            }
        }
    },
    singleLine = true,
    modifier = Modifier.fillMaxWidth()
)

// OutlinedTextField — с рамкой
OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("Email") },
    isError = !text.contains("@") && text.isNotEmpty(),
    supportingText = {
        if (!text.contains("@") && text.isNotEmpty()) {
            Text("Некорректный email", color = MaterialTheme.colorScheme.error)
        }
    },
    modifier = Modifier.fillMaxWidth()
)

// Checkbox
var checked by remember { mutableStateOf(false) }

Row(
    verticalAlignment = Alignment.CenterVertically,
    modifier = Modifier.clickable { checked = !checked }
) {
    Checkbox(
        checked = checked,
        onCheckedChange = { checked = it }
    )
    Text("Согласен с условиями")
}

// RadioButton — группа (только один выбран)
val options = listOf("Мужской", "Женский", "Не указан")
var selected by remember { mutableStateOf(options[0]) }

options.forEach { option ->
    Row(
        verticalAlignment = Alignment.CenterVertically,
        modifier = Modifier.clickable { selected = option }
    ) {
        RadioButton(
            selected = option == selected,
            onClick = { selected = option }
        )
        Text(option)
    }
}

// Switch
var enabled by remember { mutableStateOf(true) }

Row(
    verticalAlignment = Alignment.CenterVertically,
    horizontalArrangement = Arrangement.SpaceBetween,
    modifier = Modifier.fillMaxWidth()
) {
    Text("Уведомления")
    Switch(
        checked = enabled,
        onCheckedChange = { enabled = it }
    )
}
```

**Pitfalls:**
- `TextField` не хранит текст — если не обернуть `value` в `mutableStateOf`, поле не будет обновляться
- Для `RadioButton` группы логику «только один выбран» реализуешь сам — через общее состояние
- `Modifier.clickable` на `Row` вокруг `Checkbox` расширяет зону нажатия на весь ряд (лучше UX)
- `Switch` озвучивается TalkBack как «переключатель включён/выключен» — всегда добавляй смысловой контекст рядом
- `isError = true` в TextField меняет цвет рамки и label на `colorScheme.error`

**Connections:**
- [[State-Hoisting]] — все компоненты ввода — stateless по умолчанию
- [[remember-mutableStateOf]] — хранение состояния чекбоксов и полей
- [[Валидация-форм]] — обработка ошибок и isError
