---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - DataStore
  - DB
created_at: 2026-04-23
updated_at: 2026-04-23
---

# DataStore

**Concept:**
DataStore — современная замена `SharedPreferences`. Хранит небольшие данные асинхронно через coroutines и Flow. Два варианта: **Preferences DataStore** (ключ-значение, без схемы) и **Proto DataStore** (типизированные данные через Protocol Buffers). Атомарные операции, безопасен для чтения/записи из любого потока.

> `SharedPreferences` — синхронный, не безопасен в main thread, нет транзакций → DataStore решает все эти проблемы.

**Mechanism:**
- Preferences DataStore: хранит `Preferences` (типобезопасные ключи)
- Каждое чтение — `Flow<Preferences>`, каждая запись — suspend-функция
- Атомарность гарантирована: при краше приложения во время записи данные не будут частично записаны
- Proto DataStore: требует `.proto` файл схемы, но даёт строгую типизацию

**Code Snippet:**
```kotlin
// Зависимости:
// implementation("androidx.datastore:datastore-preferences:1.1.x")

// 1. Создание DataStore (Hilt)
@Module
@InstallIn(SingletonComponent::class)
object DataStoreModule {
    @Provides @Singleton
    fun provideDataStore(@ApplicationContext context: Context): DataStore<Preferences> =
        PreferencesDataStore(name = "settings")
}

// Ключи
object PreferencesKeys {
    val IS_DARK_MODE = booleanPreferencesKey("is_dark_mode")
    val USER_NAME = stringPreferencesKey("user_name")
    val LAUNCH_COUNT = intPreferencesKey("launch_count")
}

// 2. Репозиторий настроек
class SettingsRepository @Inject constructor(
    private val dataStore: DataStore<Preferences>
) {
    // Чтение — Flow (реактивно)
    val isDarkMode: Flow<Boolean> = dataStore.data
        .catch { e ->
            if (e is IOException) emit(emptyPreferences())
            else throw e
        }
        .map { prefs -> prefs[PreferencesKeys.IS_DARK_MODE] ?: false }

    val userName: Flow<String> = dataStore.data
        .map { prefs -> prefs[PreferencesKeys.USER_NAME] ?: "" }

    // Запись — suspend
    suspend fun setDarkMode(enabled: Boolean) {
        dataStore.edit { prefs ->
            prefs[PreferencesKeys.IS_DARK_MODE] = enabled
        }
    }

    suspend fun setUserName(name: String) {
        dataStore.edit { prefs ->
            prefs[PreferencesKeys.USER_NAME] = name
        }
    }

    // Транзакционное обновление
    suspend fun incrementLaunchCount() {
        dataStore.edit { prefs ->
            val current = prefs[PreferencesKeys.LAUNCH_COUNT] ?: 0
            prefs[PreferencesKeys.LAUNCH_COUNT] = current + 1
        }
    }

    // Очистка
    suspend fun clearAll() {
        dataStore.edit { it.clear() }
    }
}

// 3. ViewModel
@HiltViewModel
class SettingsViewModel @Inject constructor(
    private val repository: SettingsRepository
) : ViewModel() {

    val isDarkMode: StateFlow<Boolean> = repository.isDarkMode
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), false)

    fun toggleDarkMode() = viewModelScope.launch {
        repository.setDarkMode(!isDarkMode.value)
    }
}

// 4. Compose
@Composable
fun SettingsScreen(viewModel: SettingsViewModel = hiltViewModel()) {
    val isDarkMode by viewModel.isDarkMode.collectAsStateWithLifecycle()

    Switch(
        checked = isDarkMode,
        onCheckedChange = { viewModel.toggleDarkMode() }
    )
}
```

**Pitfalls:**
- `dataStore.data` может выбросить `IOException` при чтении — всегда обрабатывай через `.catch { emit(emptyPreferences()) }`
- Не используй DataStore для больших объёмов данных (списки, изображения) — для этого Room
- Proto DataStore требует настройки `protobuf` Gradle plugin — для простых случаев Preferences достаточно
- DataStore **не** потокобезопасен при создании нескольких экземпляров с одним именем — используй синглтон через Hilt

**Connections:**
- [[Room]] — для структурированных данных и сложных запросов
- [[Flow]] — `dataStore.data` возвращает `Flow<Preferences>`
- [[MVVM-Hilt-в-Compose]] — DI через Hilt, преобразование в StateFlow
