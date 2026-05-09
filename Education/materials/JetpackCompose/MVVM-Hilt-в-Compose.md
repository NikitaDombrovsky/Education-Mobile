---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Архитектура
tags:
  - JetpackCompose
  - Kotlin
  - Hilt
  - Dagger
created_at: 2026-04-23
updated_at: 2026-04-23
---

# MVVM + Hilt в Compose

**Concept:**
**MVVM** — паттерн разделения ответственности: `composable`-функции (View) подписываются на `StateFlow` из ViewModel и передают ей события пользователя. **Hilt** — DI-фреймворк на базе Dagger 2, который автоматизирует создание и внедрение зависимостей. В связке они дают: чистую архитектуру + управляемый жизненный цикл.

**Mechanism:**
Hilt строит иерархию компонентов: `Application → Activity → ViewModel`. Каждый уровень привязан к соответствующему жизненному циклу Android. `hiltViewModel()` в Compose получает ViewModel из графа Hilt — не нужно создавать фабрику вручную.

Поток данных однонаправленный (UDF):
```
UI Event → ViewModel.onEvent() → обновление StateFlow → рекомпозиция UI
```

ViewModel — единственный источник правды состояния экрана. Переживает поворот экрана.

**Code Snippet:**
```kotlin
// 1. Application — точка входа Hilt
@HiltAndroidApp
class MyApp : Application()

// 2. Activity — разрешаем Hilt внедрять зависимости
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(...) {
        super.onCreate(savedInstanceState)
        setContent { MyApp() }
    }
}

// 3. Репозиторий — помечаем конструктор для Hilt
class UserRepository @Inject constructor(
    private val api: UserApi,
    private val db: UserDao
) {
    suspend fun getUser(id: Int): User = api.getUser(id)
}

// 4. ViewModel — получает зависимости через Hilt
@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository,
    savedStateHandle: SavedStateHandle // Hilt умеет внедрять SavedStateHandle
) : ViewModel() {

    private val userId = savedStateHandle.get<Int>("userId") ?: 0

    private val _uiState = MutableStateFlow<UserUiState>(UserUiState.Loading)
    val uiState: StateFlow<UserUiState> = _uiState.asStateFlow()

    init {
        loadUser()
    }

    private fun loadUser() {
        viewModelScope.launch {
            _uiState.update { UserUiState.Loading }
            try {
                val user = repository.getUser(userId)
                _uiState.update { UserUiState.Success(user) }
            } catch (e: Exception) {
                _uiState.update { UserUiState.Error(e.message ?: "Ошибка") }
            }
        }
    }
}

// 5. UI State — sealed class для состояний экрана
sealed class UserUiState {
    object Loading : UserUiState()
    data class Success(val user: User) : UserUiState()
    data class Error(val message: String) : UserUiState()
}

// 6. Composable — подключаем ViewModel через hiltViewModel()
@Composable
fun UserScreen(
    viewModel: UserViewModel = hiltViewModel() // ← магия Hilt
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    when (uiState) {
        is UserUiState.Loading -> CircularProgressIndicator()
        is UserUiState.Success -> UserContent(user = (uiState as UserUiState.Success).user)
        is UserUiState.Error -> ErrorMessage(message = (uiState as UserUiState.Error).message)
    }
}

// Зависимости в build.gradle
// implementation("com.google.dagger:hilt-android:x.x.x")
// kapt("com.google.dagger:hilt-android-compiler:x.x.x")
// implementation("androidx.hilt:hilt-navigation-compose:x.x.x") // для hiltViewModel()
```

**Pitfalls:**
- `@HiltAndroidApp` обязателен на `Application` — без него Hilt не запустится
- `@AndroidEntryPoint` нужен на каждой `Activity`/`Fragment`, где используется Hilt
- Компоненты Hilt **монолитны**: один `ActivityComponent` на все Activity — нет изолированных графов для отдельных экранов
- Если зависимость нельзя пометить `@Inject` (сторонняя библиотека) — используй `@Module` + `@Provides`
- `hiltViewModel()` работает только внутри `@AndroidEntryPoint` Activity/Fragment
- Не передавай ViewModel напрямую в дочерние Composable — передавай данные и лямбды (State Hoisting)

**Connections:**
- [[ViewModel-в-Compose]] — основы ViewModel без Hilt
- [[collectAsState-StateFlow]] — подписка на StateFlow в Composable
- [[State-Hoisting]] — почему ViewModel не передаётся в глубину дерева
- [[Navigation-NavController-NavHost]] — `hiltViewModel()` корректно работает с навигационным стеком
