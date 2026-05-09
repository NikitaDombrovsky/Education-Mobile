---
created_by: Nikita Dombrosky
sources:
  - Material/components/TimePicker.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — TimePicker

**Concept:**
TimePicker — модальный диалог для выбора времени. Поддерживает режим циферблата (Clock) и числового ввода (Input), форматы 12H и 24H.

**Mechanism:**
В Compose M3 используется `TimePickerState` для хранения выбранного времени и `TimePickerDialog` (кастомный — нет готового в M3) или `AlertDialog` как контейнер.

Режимы отображения:
- `DisplayMode.Picker` — циферблат (по умолчанию, мобайл)
- `DisplayMode.Input` — числовой ввод (удобен на больших экранах)

**Code Snippet:**
```kotlin
var showTimePicker by remember { mutableStateOf(false) }
val timePickerState = rememberTimePickerState(
    initialHour = 12,
    initialMinute = 0,
    is24Hour = false
)

Button(onClick = { showTimePicker = true }) {
    Text("Выбрать время")
}

if (showTimePicker) {
    AlertDialog(
        onDismissRequest = { showTimePicker = false },
        confirmButton = {
            TextButton(onClick = {
                showTimePicker = false
                // timePickerState.hour, timePickerState.minute
            }) { Text("OK") }
        },
        dismissButton = {
            TextButton(onClick = { showTimePicker = false }) { Text("Отмена") }
        },
        text = {
            TimePicker(state = timePickerState)
        }
    )
}

// Числовой ввод
TimeInput(state = timePickerState)
```

**Pitfalls:**
- В Compose M3 нет готового `TimePickerDialog` — нужно оборачивать в `AlertDialog` или кастомный диалог
- `rememberTimePickerState` не сохраняется при смерти процесса — используй ViewModel для хранения
- `TimePicker` (циферблат) лучше на телефоне, `TimeInput` (числа) — на планшете или когда пользователь знает точное время

**Connections:**
- [[Material-Dialog]] — контейнер для TimePicker
- [[Material-DatePicker]] — аналогичный компонент для даты
- [[remember-mutableStateOf]] — управление состоянием видимости диалога
