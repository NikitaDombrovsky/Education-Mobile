---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - JetpackCompose
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Архитектурные паттерны — MVVM и MVI

**Concept:**
Оба паттерна строятся на **однонаправленном потоке данных (UDF)**: UI → событие → ViewModel → состояние → UI. Compose идеально ложится на UDF: `UI = f(state)`. **MVVM** — гибкий, менее строгий. **MVI** — строгий: одно `UiState`, явные `UiEvent` и `UiEffect`.

**Mechanism:**

**MVVM:**
```
UI Action → ViewModel.onEvent() → обновить StateFlow → рекомпозиция
```
- ViewModel хранит `StateFlow<UiState>`
- UI подписывается через `collectAsStateWithLifecycle()`
- Навигация/Toast через `SharedFlow<UiEffect>`

**MVI:**
```
UiEvent (Intent) → ViewModel.handleEvent() → новый UiState → UI
                                           → UiEffect (одноразовые события)
```
- Явная типизация всего: `sealed class UiEvent`, `data class UiState`, `sealed class UiEffect`
- Легко тестировать: подаёшь Event → проверяешь State

**Code Snippet:**
```kotlin
// ===== MVVM =====
// UiState
data class UsersUiState(
    val users: List<User> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null
)

@HiltViewModel
class UsersViewModel @Inject constructor(
    private val repository: UserRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(UsersUiState())
    val uiState: StateFlow<UsersUiState> = _uiState.asStateFlow()

    // Одноразовые события (навигация, toast)
    private val _effects = MutableSharedFlow<UsersEffect>()
    val effects: SharedFlow<UsersEffect> = _effects.asSharedFlow()

    init { loadUsers() }

    fun onUserClick(id: Int) = viewModelScope.launch {
        _effects.emit(UsersEffect.NavigateToDetail(id))
    }

    fun onRetry() = loadUsers()

    private fun loadUsers() = viewModelScope.launch {
        _uiState.update { it.copy(isLoading = true, error = null) }
        repository.getUsers()
            .onSuccess { users -> _uiState.update { it.copy(users = users, isLoading = false) } }
            .onFailure { e -> _uiState.update { it.copy(error = e.message, isLoading = false) } }
    }
}

sealed class UsersEffect {
    data class NavigateToDetail(val id: Int) : UsersEffect()
    data class ShowToast(val message: String) : UsersEffect()
}

// UI — MVVM
@Composable
fun UsersScreen(viewModel: UsersViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val navController = LocalNavController.current

    LaunchedEffect(Unit) {
        viewModel.effects.collect { effect ->
            when (effect) {
                is UsersEffect.NavigateToDetail -> navController.navigate("detail/${effect.id}")
                is UsersEffect.ShowToast -> { /* показать toast */ }
            }
        }
    }

    UsersContent(
        state = uiState,
        onUserClick = viewModel::onUserClick,
        onRetry = viewModel::onRetry
    )
}

// ===== MVI =====
// Явная типизация всего
sealed class UsersUiEvent {
    object LoadUsers : UsersUiEvent()
    data class UserClicked(val id: Int) : UsersUiEvent()
    object RetryClicked : UsersUiEvent()
}

data class UsersMviState(
    val users: List<User> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null
)

sealed class UsersMviEffect {
    data class Navigate(val route: String) : UsersMviEffect()
}

@HiltViewModel
class UsersMviViewModel @Inject constructor(
    private val repository: UserRepository
) : ViewModel() {

    private val _state = MutableStateFlow(UsersMviState())
    val state: StateFlow<UsersMviState> = _state.asStateFlow()

    private val _effects = MutableSharedFlow<UsersMviEffect>()
    val effects = _effects.asSharedFlow()

    fun handleEvent(event: UsersUiEvent) {
        when (event) {
            is UsersUiEvent.LoadUsers -> loadUsers()
            is UsersUiEvent.UserClicked -> onUserClicked(event.id)
            is UsersUiEvent.RetryClicked -> loadUsers()
        }
    }

    private fun onUserClicked(id: Int) = viewModelScope.launch {
        _effects.emit(UsersMviEffect.Navigate("detail/$id"))
    }

    private fun loadUsers() = viewModelScope.launch {
        _state.update { it.copy(isLoading = true) }
        // ...
    }
}

// UI — MVI (явная передача событий)
@Composable
fun UsersMviScreen(viewModel: UsersMviViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    LaunchedEffect(Unit) {
        viewModel.handleEvent(UsersUiEvent.LoadUsers)
    }

    UsersList(
        users = state.users,
        onUserClick = { id -> viewModel.handleEvent(UsersUiEvent.UserClicked(id)) }
    )
}
```

**Pitfalls:**
- Не обновляй UI напрямую из ViewModel — только через State
- `SharedFlow` для навигации — слушай в `LaunchedEffect(Unit)`, не в `LaunchedEffect(state)`
- MVI строже, но больше boilerplate — для простых экранов MVVM достаточно
- `UiState` должен быть `data class` — иначе `StateFlow` не заметит изменения (нет equals/hashCode)
- Не передавай `navController` в ViewModel — только события навигации через `SharedFlow`

**Connections:**
- [[ViewModel-в-Compose]] — базовая интеграция ViewModel с Compose
- [[collectAsState-StateFlow]] — подписка на StateFlow
- [[Flow]] — StateFlow и SharedFlow
- [[MVVM-Hilt-в-Compose]] — MVVM + Hilt в Compose
