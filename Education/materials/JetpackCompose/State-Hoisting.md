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

# State Hoisting

**Concept:**
Паттерн проектирования: состояние выносится из компонента к его родителю. Компонент получает текущее значение через параметр и сообщает об изменениях через лямбда-коллбэк. Результат — **stateless**-компонент, который максимально переиспользуем и тестируем.

**Mechanism:**
Формула паттерна: вместо `var state` внутри функции — два параметра:
1. `value: T` — текущее значение для отображения (данные текут **вниз**)
2. `onValueChange: (T) -> Unit` — событие при изменении (события текут **вверх**)

Это и есть **Unidirectional Data Flow (UDF)** — однонаправленный поток данных.

**Stateful vs Stateless:**

| | Stateful | Stateless |
|---|---|---|
| Состояние | Внутри функции (`remember`) | Снаружи, через параметры |
| Переиспользуемость | Низкая | Высокая |
| Тестируемость | Сложнее | Легко (нет скрытого состояния) |
| Когда использовать | Локальные UI-детали (анимация, фокус) | Основная бизнес-логика |

**Code Snippet:**
```kotlin
// ❌ Stateful — состояние скрыто внутри, не переиспользовать
@Composable
fun NameInput() {
    var name by remember { mutableStateOf("") }
    TextField(value = name, onValueChange = { name = it })
}

// ✅ Stateless — состояние поднято наружу
@Composable
fun NameInput(
    name: String,
    onNameChange: (String) -> Unit,
    modifier: Modifier = Modifier,
) {
    TextField(
        value = name,
        onValueChange = onNameChange,
        modifier = modifier
    )
}

// Родитель владеет состоянием
@Composable
fun RegistrationScreen() {
    var name by remember { mutableStateOf("") }
    var email by remember { mutableStateOf("") }

    NameInput(name = name, onNameChange = { name = it })
    EmailInput(email = email, onEmailChange = { email = it })

    // Родитель видит оба поля → может валидировать совместно
    Button(
        onClick = { register(name, email) },
        enabled = name.isNotBlank() && email.contains("@")
    ) { Text("Зарегистрироваться") }
}

// Верхний уровень — ViewModel
@Composable
fun RegistrationScreen(viewModel: RegistrationViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    NameInput(
        name = uiState.name,
        onNameChange = viewModel::onNameChange
    )
}
```

**Pitfalls:**
- Поднимай состояние **ровно настолько**, насколько нужно — не выше. Если состояние нужно только двум соседним компонентам, поднимай к их общему родителю, не к корню
- Stateless-компонент **не решает**, что делать с событием — он только сообщает о нём. Логика — в родителе или ViewModel
- Для сложных экранов состояние поднимается в ViewModel → Compose получает его через `collectAsState`

**Connections:**
- [[remember-mutableStateOf]] — механизм хранения поднятого состояния у родителя
- [[ViewModel-в-Compose]] — финальный уровень поднятия для экранного состояния
- [[collectAsState-StateFlow]] — как ViewModel передаёт состояние в UI
