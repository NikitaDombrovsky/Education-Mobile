---
created_by: Nikita Dombrosky
sources:
  - Material/components/TextField.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — TextField

**Concept:**
TextField — поле ввода текста. M3 предлагает два варианта: Filled (с фоном) и Outlined (с рамкой). Для комплексных форм используй `OutlinedTextField`.

**Mechanism:**
| Вариант | Когда использовать |
|---|---|
| `TextField` (Filled) | Формы внутри карточек или уже контрастных поверхностей |
| `OutlinedTextField` | Формы на основном фоне, когда нужна чёткая граница |

Ключевые параметры:
- `label` — плавающий лейбл
- `placeholder` — подсказка когда поле пустое
- `supportingText` — подсказка под полем
- `isError` — режим ошибки
- `leadingIcon` / `trailingIcon` — иконки
- `keyboardOptions` — тип клавиатуры
- `singleLine` — однострочный режим

**Code Snippet:**
```kotlin
var text by remember { mutableStateOf("") }
var isError by remember { mutableStateOf(false) }

// Базовый Outlined
OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("Email") },
    placeholder = { Text("user@example.com") }
)

// С валидацией
OutlinedTextField(
    value = text,
    onValueChange = {
        text = it
        isError = !it.contains("@")
    },
    label = { Text("Email") },
    isError = isError,
    supportingText = {
        if (isError) Text("Неверный формат email", color = MaterialTheme.colorScheme.error)
    },
    trailingIcon = {
        if (isError) Icon(Icons.Default.Error, contentDescription = "Ошибка")
    },
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email),
    singleLine = true
)

// С паролем
var passwordVisible by remember { mutableStateOf(false) }
OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("Пароль") },
    visualTransformation = if (passwordVisible) VisualTransformation.None
                           else PasswordVisualTransformation(),
    trailingIcon = {
        IconButton(onClick = { passwordVisible = !passwordVisible }) {
            Icon(
                if (passwordVisible) Icons.Default.Visibility else Icons.Default.VisibilityOff,
                contentDescription = "Показать пароль"
            )
        }
    }
)
```

**Pitfalls:**
- Не используй `TextField` и `OutlinedTextField` на одном экране — выбери один стиль
- `supportingText` всегда занимает место даже когда пустой — учитывай при вёрстке
- `label` исчезает при `placeholder` когда поле в фокусе — не дублируй информацию
- `singleLine = true` обязателен для однострочных полей, иначе Enter переносит строку

**Connections:**
- [[TextField-CheckBox-RadioButton-Switch]] — обзор элементов ввода в Compose
- [[Валидация-форм]] — паттерны валидации форм
- [[Управление-фокусом-и-клавиатурой]] — управление фокусом между полями
