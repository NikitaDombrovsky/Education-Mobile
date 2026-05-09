---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Архитектура
tags:
  - JetpackCompose
  - Kotlin
  - Архитектура
created_at: 2026-04-23
updated_at: 2026-04-23
---

# ViewModel в Compose

**Concept:**
ViewModel хранит и управляет данными экрана с учётом жизненного цикла. Переживает смену конфигурации (поворот), уничтожается только при окончательном закрытии экрана. В Compose — финальная точка поднятия состояния для экранного уровня.

**Mechanism:**
ViewModel не должна хранить ссылки на Activity, Fragment или View — только данные и бизнес-логику. Связь с UI — через реактивные потоки (`StateFlow`, `LiveData`), которые Compose преобразует в `State<T>`.

**Паттерн UDF в ViewModel:**
```
UI → Event → ViewModel → Logic → State → UI (рекомпозиция)
```

**Code Snippet:**
```kotlin
// ViewModel
data class LoginUiState(
    val email: String = "",
    val password: String = "",
    val isLoading: Boolean = false,
    val error: String? = null,
)

class LoginViewModel : ViewModel() {
    // Внутреннее изменяемое состояние
    private val _uiState = MutableStateFlow(LoginUiState())
    // Публичное — только для чтения
    val uiState: StateFlow<LoginUiState> = _uiState.asStateFlow()

    fun onEmailChange(email: String) {
        _uiState.update { it.copy(email = email) }
    }

    fun onPasswordChange(password: String) {
        _uiState.update { it.copy(password = password) }
    }

    fun onLoginClick() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            // ... запрос к репозиторию
        }
    }
}

// UI — получение ViewModel и подписка
@Composable
fun LoginScreen(
    viewModel: LoginViewModel = viewModel(), // получение экземпляра
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    Column {
        TextField(
            value = uiState.email,
            onValueChange = viewModel::onEmailChange
        )
        TextField(
            value = uiState.password,
            onValueChange = viewModel::onPasswordChange
        )
        if (uiState.isLoading) {
            CircularProgressIndicator()
        }
        Button(onClick = viewModel::onLoginClick) {
            Text("Войти")
        }
    }
}

// ViewModel с фабрикой (зависимости через конструктор)
@Composable
fun Screen(repo: UserRepository) {
    val viewModel: MyViewModel = viewModel(
        factory = MyViewModel.Factory(repo)
    )
}
```

**Pitfalls:**
- Никогда не передавай `Context`, `Activity` или `View` в ViewModel — утечки памяти
- `_uiState.update { it.copy(...) }` — атомарное обновление, потокобезопасно
- Используй `viewModelScope.launch` для корутин — скоуп отменяется вместе с ViewModel
- С Hilt: `@HiltViewModel` + `hiltViewModel()` вместо `viewModel()`

**Connections:**
- [[State-Hoisting]] — ViewModel является верхним уровнем поднятия состояния
- [[collectAsState-StateFlow]] — как подписаться на StateFlow из Compose
- [[Hilt-основы-DI]] — инъекция зависимостей в ViewModel
