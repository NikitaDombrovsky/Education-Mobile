---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Корутины — ШМР Android 2024
tags:
  - JetpackCompose
  - Kotlin
  - Coroutines
created_at: 2026-04-23
updated_at: 2026-04-23
---

# collectAsState — StateFlow и LiveData

**Concept:**
`collectAsState()` преобразует реактивный поток (`StateFlow`, `Flow`, `LiveData`) в объект `State<T>`, понятный Compose. При изменении значения в потоке Compose автоматически запускает рекомпозицию зависящих от него функций.

**Mechanism:**
`collectAsStateWithLifecycle()` — рекомендуемая замена для Android: автоматически прекращает сбор данных при уходе в фон (`ON_STOP`) и возобновляет при возврате. Экономит ресурсы процессора и заряд батареи.

**collectAsState vs collectAsStateWithLifecycle:**

| | `collectAsState` | `collectAsStateWithLifecycle` |
|---|---|---|
| Подписка в фоне | ✅ продолжает | ❌ прекращает |
| Расход ресурсов | Выше | Ниже |
| Рекомендация | Flow без lifecycle | Android-проекты |
| Требует зависимость | нет | `lifecycle-runtime-compose` |

**Code Snippet:**
```kotlin
// StateFlow — наиболее предпочтительный вариант
class MyViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(UiState())
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()
}

@Composable
fun MyScreen(viewModel: MyViewModel = viewModel()) {
    // Рекомендуется для Android
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    // Или базовый вариант (без lifecycle-aware)
    val uiState by viewModel.uiState.collectAsState()

    Text(text = uiState.message)
}

// Обычный Flow — нужно начальное значение
class MyViewModel : ViewModel() {
    val items: Flow<List<Item>> = repository.getItemsFlow()
}

@Composable
fun ListScreen(viewModel: MyViewModel = viewModel()) {
    val items by viewModel.items.collectAsStateWithLifecycle(initialValue = emptyList())

    LazyColumn {
        items(items) { item -> ItemRow(item) }
    }
}

// LiveData — через observeAsState
@Composable
fun LegacyScreen(viewModel: LegacyViewModel = viewModel()) {
    val data by viewModel.liveData.observeAsState(initial = "")
    Text(text = data)
}
```

**Почему StateFlow предпочтительнее LiveData:**
- Нативен для Kotlin (не требует Android-зависимости)
- Поддерживает KMP (Kotlin Multiplatform)
- Всегда имеет начальное значение — нет `null`-состояния при старте
- Поддерживает `update { }` для атомарного изменения

**Pitfalls:**
- `collectAsState` на `Flow` (не `StateFlow`) требует обязательного `initialValue` — иначе не компилируется
- `collectAsStateWithLifecycle` требует зависимость: `androidx.lifecycle:lifecycle-runtime-compose`
- `LiveData.observeAsState` — только для миграционного кода, в новых проектах используй `StateFlow`

**Connections:**
- [[ViewModel-в-Compose]] — StateFlow живёт во ViewModel
- [[Рекомпозиция]] — изменение StateFlow триггерит рекомпозицию
- [[Flow]] — как устроен Flow под капотом
