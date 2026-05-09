---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - Coroutines
created_at: 2026-05-09
updated_at: 2026-05-09
---

# StateFlow vs SharedFlow — отличия и когда что

**Concept:**
Оба — «горячие» потоки: существуют и генерируют данные независимо от подписчиков. `StateFlow` хранит текущее состояние. `SharedFlow` — широковещательная шина событий. `StateFlow` является специализацией `SharedFlow`.

**Mechanism:**

| | StateFlow | SharedFlow |
|---|---|---|
| Назначение | UI State (состояние экрана) | Events (одноразовые события) |
| Начальное значение | **Обязательно** | Не нужно |
| Replay | Всегда 1 | Настраивается (0..N) |
| При подписке | Сразу получает последнее значение | Только новые (если replay=0) |
| Conflation | Да (только если значение изменилось) | Нет — эмитирует все |
| `.value` | Есть (текущее состояние) | Нет |

**Когда использовать:**
- `StateFlow` — данные экрана: список, загрузка, ошибка (нужно знать текущее состояние)
- `SharedFlow` — события: Snackbar, навигация, Toast (одноразово, не повторять при пересоздании)

**Параметры MutableSharedFlow:**
- `replay` — сколько последних значений получат **новые** подписчики
- `extraBufferCapacity` — дополнительный буфер при медленных коллекторах
- `onBufferOverflow` — `SUSPEND` (ждать) / `DROP_OLDEST` / `DROP_LATEST`

**Code Snippet:**
```kotlin
// StateFlow — UI State
class MyViewModel : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    fun loadData() = viewModelScope.launch {
        _uiState.value = UiState.Loading
        val result = repository.fetch()
        _uiState.value = UiState.Success(result)
    }

    // Потокобезопасное обновление
    fun incrementCounter() {
        _uiState.update { state -> state.copy(count = state.count + 1) }
    }
}

// Collect в Compose
val state by viewModel.uiState.collectAsStateWithLifecycle()

// SharedFlow — одноразовые события
class LoginViewModel : ViewModel() {
    private val _events = MutableSharedFlow<LoginEvent>()
    val events: SharedFlow<LoginEvent> = _events.asSharedFlow()

    fun login() = viewModelScope.launch {
        val success = auth.login()
        if (success) _events.emit(LoginEvent.NavigateToHome)
        else _events.emit(LoginEvent.ShowError("Invalid credentials"))
    }
}

// Collect событий с учётом lifecycle
LaunchedEffect(Unit) {
    viewModel.events.collect { event ->
        when (event) {
            LoginEvent.NavigateToHome -> navController.navigate("home")
            is LoginEvent.ShowError -> snackbarHostState.showSnackbar(event.msg)
        }
    }
}

// SharedFlow с replay
val sharedFlow = MutableSharedFlow<Int>(
    replay = 2,               // новые подписчики получат 2 последних значения
    extraBufferCapacity = 10,
    onBufferOverflow = BufferOverflow.DROP_OLDEST
)

// stateIn — преобразование холодного Flow в StateFlow
val stateFlow: StateFlow<List<User>> = repository.usersFlow()
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000),
        initialValue = emptyList()
    )
```

**Pitfalls:**
- `StateFlow` игнорирует повторные `emit` с тем же значением (`distinctUntilChanged`) — не используй для событий
- `SharedFlow(replay=0)` — новый подписчик не получит прошлые события (важно при пересоздании экрана)
- `SharingStarted.WhileSubscribed(5000)` — поток живёт 5 сек после последней отписки (для поворота экрана)
- Не используй `MutableStateFlow` для одноразовых событий — они «проигрываются» снова после поворота

**Connections:**
- [[Flow]] — холодный Flow, из которого конвертируют через `stateIn`/`shareIn`
- [[Coroutines-Channel]] — SharedFlow под капотом использует Channel
- [[MVVM-и-MVI]] — StateFlow = UI State, SharedFlow = UI Events в MVVM/MVI
