---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Продвинутый UI (+Compose)
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Button и кликабельные компоненты

**Concept:**
Кнопки в Compose используют **Slot API** — принимают лямбда-блок `content`, куда можно положить любой composable (текст, иконка, их комбинация). Автоматически подхватывают цвета и формы из `MaterialTheme`.

**Mechanism:**
Все кнопки: обязательный параметр `onClick` → `modifier` → опциональные параметры → `content` (trailing lambda). Для произвольного кликабельного элемента — `Modifier.clickable`.

**Виды кнопок (Material 3):**

| Компонент | Стиль | Применение |
|---|---|---|
| `Button` (Filled) | Заливка `primary` | Главное действие |
| `OutlinedButton` | Контурная рамка | Среднее по важности |
| `TextButton` | Без заливки и рамки | Второстепенное действие |
| `ElevatedButton` | Тень, светлый фон | Акцент без яркого цвета |
| `FilledTonalButton` | Приглушённый `secondary` | Альтернативное действие |
| `IconButton` | Только иконка | Действия в тулбаре |
| `FloatingActionButton` | Над контентом | Ключевое действие экрана |

**Code Snippet:**
```kotlin
// Базовая кнопка
Button(onClick = { viewModel.onSave() }) {
    Text("Сохранить")
}

// Кнопка с иконкой (Slot API)
Button(onClick = { }) {
    Icon(Icons.Default.Send, contentDescription = null)
    Spacer(Modifier.width(8.dp))
    Text("Отправить")
}

// Outlined и Text
OutlinedButton(onClick = { }) { Text("Отмена") }
TextButton(onClick = { }) { Text("Подробнее") }

// Кастомные цвета
Button(
    onClick = { },
    colors = ButtonDefaults.buttonColors(
        containerColor = Color.Red,
        contentColor = Color.White
    )
) { Text("Удалить") }

// Недоступная кнопка
Button(onClick = { }, enabled = uiState.isFormValid) {
    Text("Зарегистрироваться")
}

// FAB
FloatingActionButton(onClick = { navController.navigate("add") }) {
    Icon(Icons.Default.Add, contentDescription = "Добавить")
}

// Modifier.clickable — любой элемент кликабельным
Box(
    modifier = Modifier
        .clickable { viewModel.onCardClick() }
        .padding(16.dp)
) {
    Text("Кликабельная карточка")
}

// Убрать ripple-эффект
Box(
    modifier = Modifier.clickable(
        interactionSource = remember { MutableInteractionSource() },
        indication = null
    ) { }
)
```

**Pitfalls:**
- Порядок `Modifier.clickable` и `padding` определяет, входит ли отступ в зону нажатия
- `contentDescription = null` для декоративных иконок внутри кнопок — не обязателен, если рядом есть текст
- `enabled = false` сообщает TalkBack о недоступности элемента
- `ripple()` вместо устаревшего `rememberRipple` в новых версиях

**Connections:**
- [[MaterialTheme]] — цвета кнопок из `colorScheme.primary`
- [[Modifier-основы]] — `clickable`, порядок модификаторов
- [[Icon]] — использование иконок внутри кнопок через Slot API
