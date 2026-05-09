---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - Coroutines
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Flow

**Concept:**
`Flow` — асинхронный поток данных поверх корутин. Испускает последовательность значений во времени. **Cold flow** — начинает работу только при подписке (каждый подписчик получает свою копию потока). **Hot flow** — работает независимо от подписчиков, значения разделяются между всеми.

**Mechanism:**
| | Cold Flow | StateFlow | SharedFlow |
|---|---|---|---|
| Активация | При collect | Сразу, всегда активен | Сразу, всегда активен |
| Подписчики | Отдельный поток для каждого | Единый поток, последнее значение | Единый поток, настраиваемый replay |
| Последнее значение | Нет | Всегда есть (`.value`) | Опционально (replay) |
| Использование | Репозитории, БД | UI State | Одноразовые события (навигация, snackbar) |

**Code Snippet:**
```kotlin
// Cold Flow — создание
fun observeTemperature(): Flow<Float> = flow {
    while (true) {
        emit(sensor.readTemperature()) // испускаем значение
        delay(1000)
    }
}

// Операторы
observeTemperature()
    .filter { it > 0f }                          // отфильтровать
    .map { celsius -> celsius * 9/5 + 32 }       // трансформировать
    .take(10)                                    // взять первые N
    .flowOn(Dispatchers.IO)                      // переключить поток выполнения (upstream)
    .catch { e -> emit(-1f) }                    // обработать ошибку
    .collect { fahrenheit -> println(fahrenheit) } // подписаться

// combine — объединить несколько потоков
val uiState = combine(
    userFlow,
    settingsFlow
) { user, settings ->
    UiState(user = user, isDarkMode = settings.darkMode)
}

// StateFlow — UI State в ViewModel
class MyViewModel : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    fun load() = viewModelScope.launch {
        repository.getData()
            .collect { data ->
                _uiState.update { UiState.Success(data) }
            }
    }
}

// SharedFlow — одноразовые события (навигация, toast)
class MyViewModel : ViewModel() {
    private val _events = MutableSharedFlow<UiEvent>()
    val events: SharedFlow<UiEvent> = _events.asSharedFlow()

    fun onButtonClick() = viewModelScope.launch {
        _events.emit(UiEvent.NavigateToDetail(id = 42))
    }
}

// Подписка в Compose — безопасная с учётом lifecycle
@Composable
fun Screen(viewModel: MyViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    // SharedFlow события — LaunchedEffect
    LaunchedEffect(Unit) {
        viewModel.events.collect { event ->
            when (event) {
                is UiEvent.NavigateToDetail -> navController.navigate("detail/${event.id}")
            }
        }
    }
}

// stateIn — конвертация cold Flow в StateFlow
val userFlow: StateFlow<User> = repository.observeUser()
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000), // держим 5с после последнего подписчика
        initialValue = User.Empty
    )
```

**Pitfalls:**
- `collect` блокирует корутину — запускай в `launch { }`, не в основном потоке
- `collectAsState()` не отменяет подписку в фоне → используй `collectAsStateWithLifecycle()`
- `SharedFlow` для навигации: без `replay = 1` — событие теряется если подписчик не готов
- `flowOn` влияет только на upstream (до него), не на downstream (после)
- `.value` у `StateFlow` доступно синхронно — удобно для начального состояния

**Connections:**
- [[Coroutines]] — Flow строится поверх корутин
- [[collectAsState-StateFlow]] — интеграция Flow с Compose
- [[ViewModel-в-Compose]] — StateFlow/SharedFlow как источник UI-состояния
