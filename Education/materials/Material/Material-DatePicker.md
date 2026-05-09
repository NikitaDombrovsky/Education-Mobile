---
created_by: Nikita Dombrosky
sources:
  - Material/components/DatePicker.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — DatePicker

**Concept:**
`DatePicker` — компонент выбора даты или диапазона дат. В M3 Compose существует в двух режимах: dialog и embedded (встроенный в layout).

**Mechanism:**

| Вариант | API | Описание |
|---|---|---|
| Диалог с датой | `DatePickerDialog` + `DatePicker` | Всплывающий выбор даты |
| Диапазон дат | `DatePickerDialog` + `DateRangePicker` | Выбор от-до |
| Встроенный | `DatePicker` без диалога | Прямо в layout |

Режимы ввода:
- `DisplayMode.Picker` — визуальный календарь
- `DisplayMode.Input` — ввод с клавиатуры

Ограничения:
- `DatePickerDefaults.dateValidator` — функция разрешённых дат
- `selectableDates` — объект с логикой выбора (прошлое/будущее)

**Code Snippet:**
```kotlin
// DatePicker в диалоге
var showPicker by remember { mutableStateOf(false) }
val datePickerState = rememberDatePickerState()

if (showPicker) {
    DatePickerDialog(
        onDismissRequest = { showPicker = false },
        confirmButton = {
            TextButton(onClick = {
                showPicker = false
                // datePickerState.selectedDateMillis — выбранная дата в мс
            }) {
                Text("OK")
            }
        },
        dismissButton = {
            TextButton(onClick = { showPicker = false }) {
                Text("Отмена")
            }
        }
    ) {
        DatePicker(state = datePickerState)
    }
}

Button(onClick = { showPicker = true }) {
    Text("Выбрать дату")
}

// DateRangePicker в диалоге
val rangeState = rememberDateRangePickerState()
var showRangePicker by remember { mutableStateOf(false) }

if (showRangePicker) {
    DatePickerDialog(
        onDismissRequest = { showRangePicker = false },
        confirmButton = {
            TextButton(onClick = { showRangePicker = false }) {
                Text("OK")
            }
        }
    ) {
        DateRangePicker(
            state = rangeState,
            modifier = Modifier.height(500.dp)
        )
    }
}

// Только будущие даты
val futureOnlyState = rememberDatePickerState(
    selectableDates = object : SelectableDates {
        override fun isSelectableDate(utcTimeMillis: Long): Boolean {
            return utcTimeMillis >= System.currentTimeMillis()
        }
    }
)
```

**Pitfalls:**
- `DatePickerDialog` — экспериментальный API (`@ExperimentalMaterial3Api`), требует opt-in
- `selectedDateMillis` возвращает UTC миллисекунды — при отображении учитывать временную зону
- `DateRangePicker` требует фиксированную высоту через `Modifier.height()` — без неё панель не отображается корректно

**Connections:**
- [[remember-mutableStateOf]] — управление видимостью диалога
- [[Material-Dialog]] — паттерн диалогов в M3
- [[MaterialTheme]] — цвета выбранного дня через `colorScheme.primary`
