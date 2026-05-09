---
created_by: Nikita Dombrosky
sources:
  - Material/components/Dialog.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Dialog

**Concept:**
`AlertDialog` — модальное окно, блокирующее остальной UI. Используется для критических решений, подтверждений и ввода данных, требующих немедленного ответа.

**Mechanism:**

| Элемент | Описание |
|---|---|
| Icon (optional) | Иконка сверху для контекста |
| Title (optional) | Заголовок диалога |
| Content | Текст или произвольный composable |
| Confirm button | Основное действие |
| Dismiss button | Отмена / альтернативное действие |

Варианты:
- `AlertDialog` — стандартный диалог с title/text/buttons
- `BasicAlertDialog` — полностью кастомный контент

UX-правила:
- Использовать диалоги редко — только для необратимых действий
- Не более 2 кнопок (confirm + dismiss)
- Нейтральная кнопка — только если есть третье явное действие

**Code Snippet:**
```kotlin
// Стандартный AlertDialog
var showDialog by remember { mutableStateOf(false) }

if (showDialog) {
    AlertDialog(
        onDismissRequest = { showDialog = false },
        icon = {
            Icon(Icons.Default.Warning, contentDescription = null)
        },
        title = {
            Text("Удалить элемент?")
        },
        text = {
            Text("Это действие невозможно отменить. Элемент будет удалён навсегда.")
        },
        confirmButton = {
            TextButton(onClick = {
                // выполнить удаление
                showDialog = false
            }) {
                Text("Удалить")
            }
        },
        dismissButton = {
            TextButton(onClick = { showDialog = false }) {
                Text("Отмена")
            }
        }
    )
}

// BasicAlertDialog (произвольный контент)
if (showDialog) {
    BasicAlertDialog(
        onDismissRequest = { showDialog = false }
    ) {
        Surface(
            shape = MaterialTheme.shapes.extraLarge,
            color = MaterialTheme.colorScheme.surfaceContainerHigh
        ) {
            Column(modifier = Modifier.padding(24.dp)) {
                Text("Кастомный диалог", style = MaterialTheme.typography.headlineSmall)
                Spacer(Modifier.height(16.dp))
                // Произвольный контент
                OutlinedTextField(
                    value = "",
                    onValueChange = {},
                    label = { Text("Введите значение") }
                )
                Spacer(Modifier.height(24.dp))
                Row(
                    modifier = Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.End
                ) {
                    TextButton(onClick = { showDialog = false }) { Text("Отмена") }
                    Spacer(Modifier.width(8.dp))
                    Button(onClick = { showDialog = false }) { Text("OK") }
                }
            }
        }
    }
}
```

**Pitfalls:**
- `AlertDialog` закрывается при клике за его пределами (`onDismissRequest`) — убедиться, что это обрабатывается
- `BasicAlertDialog` требует самостоятельного задания `Surface` с правильной формой (`MaterialTheme.shapes.extraLarge`) для соответствия M3
- Не использовать `Dialog` (low-level) напрямую — `AlertDialog`/`BasicAlertDialog` уже содержат нужный styling

**Connections:**
- [[remember-mutableStateOf]] — управление видимостью диалога
- [[Material-DatePicker]] — `DatePickerDialog` как специализированный диалог
- [[Button-кликабельные]] — кнопки в диалоге
