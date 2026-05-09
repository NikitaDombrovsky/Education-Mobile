---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
  - Библиотеки
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Koin — DI как альтернатива Hilt

**Concept:**
Koin — легковесный DI-фреймворк на чистом Kotlin. Runtime-решение (без кодогенерации). Поддерживает Android, KMP, Compose. Проще в настройке, чем Hilt/Dagger; проверка зависимостей — в рантайме, не при компиляции.

**Mechanism:**
- `module { }` — объявление зависимостей
- `single { }` — синглтон (один на весь граф)
- `factory { }` — новый экземпляр при каждом запросе
- `viewModel { }` — ViewModel с правильным lifecycle
- `get()` — получить зависимость из графа (для конструкторов)
- `by inject()` — ленивое внедрение через делегат
- `startKoin { }` — инициализация в `Application.onCreate()`

**Koin vs Hilt:**
| | Koin | Hilt |
|---|---|---|
| Тип | Runtime | Compile-time (KAPT/KSP) |
| Ошибки | В рантайме | При компиляции |
| Скорость сборки | Быстрее | Медленнее (генерация) |
| KMP поддержка | Да | Нет |
| Boilerplate | Меньше | Больше (аннотации) |

**Code Snippet:**
```kotlin
// build.gradle.kts
implementation("io.insert-koin:koin-android:4.x.x")
implementation("io.insert-koin:koin-androidx-compose:4.x.x")

// Модули
val dataModule = module {
    single { createOkHttpClient() }
    single { createRetrofit(get()) }
    single<UserApi> { get<Retrofit>().create(UserApi::class.java) }
    single<UserRepository> { UserRepositoryImpl(get(), get()) }
}

val domainModule = module {
    factory { GetUserUseCase(get()) }     // новый при каждом запросе
    factory { ObserveUsersUseCase(get()) }
}

val viewModelModule = module {
    viewModel { UserViewModel(get(), get()) }
    viewModel { (userId: String) -> ProfileViewModel(userId, get()) } // параметр
}

// Инициализация в Application
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidLogger()              // лог Koin в Logcat
            androidContext(this@MyApp)
            modules(dataModule, domainModule, viewModelModule)
        }
    }
}

// AndroidManifest.xml
// android:name=".MyApp"

// Внедрение в Activity / Fragment
class MainActivity : AppCompatActivity() {
    private val viewModel: UserViewModel by viewModel()   // ViewModel
    private val repository: UserRepository by inject()     // обычный inject
}

// Внедрение в Composable (koin-androidx-compose)
@Composable
fun UserScreen() {
    val viewModel: UserViewModel = koinViewModel()
    val repository: UserRepository = get() // или koinInject()
}

// ViewModel с параметром (assisted inject)
val profileViewModel: ProfileViewModel by viewModel { parametersOf("userId123") }

// Проверка графа (для тестов)
class AppTest : KoinTest {
    @Test
    fun verifyKoinGraph() = checkModules {
        modules(dataModule, domainModule, viewModelModule)
    }
}

// Тестирование с Koin
class UserViewModelTest : KoinTest {
    private val mockRepository: UserRepository = mockk()

    @Before
    fun setup() {
        startKoin {
            modules(module {
                single<UserRepository> { mockRepository }
                viewModel { UserViewModel(get()) }
            })
        }
    }

    @After
    fun tearDown() = stopKoin()
}
```

**Pitfalls:**
- Ошибки зависимостей (circular dependency, missing binding) → только в рантайме, не при компиляции
- `by inject()` — ленивый; `get()` — немедленный (в init{} блоке может быть слишком рано)
- Без `stopKoin()` в тестах — состояние от предыдущих тестов
- `checkModules {}` — запускай в тестах для early detection ошибок графа

**Connections:**
- [[Hilt-основы-DI]] — альтернатива Koin с compile-time verification
- [[Clean-Architecture-UseCases]] — Use Cases инжектируются через Koin
