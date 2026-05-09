---
created_by: Nikita Dombrosky
sources:
  - Material/components/Checkbox.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Checkbox

**Concept:**
`Checkbox` — элемент выбора с тремя состояниями: включён, выключен, промежуточный (`tristate`). Используется для множественного выбора из списка.

**Mechanism:**

| Состояние | `checked` | `triState` |
|---|---|---|
| Отмечен | `true` | — |
| Снят | `false` | — |
| Промежуточный | — | `ToggleableState.Indeterminate` |

UX-правила:
- Для одиночного выбора использовать `RadioButton`, не `Checkbox`
- Промежуточное состояние — только для родительского checkbox над группой дочерних
- Checkbox всегда отображается с текстовой меткой рядом (через `Row`)

**Code Snippet:**
```kotlin
// Базовый Checkbox
var checked by remember { mutableStateOf(false) }

Row(
    verticalAlignment = Alignment.CenterVertically,
    modifier = Modifier.clickable { checked = !checked }
) {
    Checkbox(
        checked = checked,
        onCheckedChange = { checked = it }
    )
    Text("Принять условия")
}

// Tristate (родительский checkbox)
val children = remember { mutableStateListOf(false, false, true) }
val parentState = when {
    children.all { it } -> ToggleableState.On
    children.none { it } -> ToggleableState.Off
    else -> ToggleableState.Indeterminate
}

Column {
    Row(verticalAlignment = Alignment.CenterVertically) {
        TriStateCheckbox(
            state = parentState,
            onClick = {
                val newValue = parentState != ToggleableState.On
                children.replaceAll { newValue }
            }
        )
        Text("Выбрать все")
    }
    children.forEachIndexed { index, value ->
        Row(
            verticalAlignment = Alignment.CenterVertically,
            modifier = Modifier.padding(start = 24.dp)
        ) {
            Checkbox(
                checked = value,
                onCheckedChange = { children[index] = it }
            )
            Text("Пункт ${index + 1}")
        }
    }
}
```

**Pitfalls:**
- `Checkbox` не содержит текста — всегда обёртывать в `Row` с `Text`
- Область клика у `Checkbox` маленькая — оборачивать всю `Row` в `Modifier.clickable` для удобства
- `onCheckedChange = null` делает checkbox недоступным (disabled) — не передавать `null` случайно

**Connections:**
- [[TextField-CheckBox-RadioButton-Switch]] — сводная заметка по элементам форм
- [[remember-mutableStateOf]] — управление состоянием checked
- [[Column-Row-Box]] — компоновка checkbox с текстом
