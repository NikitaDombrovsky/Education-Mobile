---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - Hilt
  - Dagger
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Hilt — основы DI

**Concept:**
Hilt — библиотека Dependency Injection для Android, надстройка над Dagger 2. Автоматически создаёт и управляет графом зависимостей через аннотации. Избавляет от ручного написания Dagger-компонентов и фабрик.

> **DI (Dependency Injection)** — паттерн: объект не создаёт зависимости сам, а получает их снаружи. Делает код тестируемым: в тестах можно подменить зависимость на mock.

**Mechanism:**
Hilt строит иерархию компонентов — каждый привязан к lifecycle Android-компонента:

| Hilt Component | Android компонент | Scope |
|---|---|---|
| `SingletonComponent` | `Application` | `@Singleton` |
| `ActivityRetainedComponent` | `ViewModel` | `@ActivityRetainedScoped` |
| `ActivityComponent` | `Activity` | `@ActivityScoped` |
| `FragmentComponent` | `Fragment` | `@FragmentScoped` |
| `ViewModelComponent` | `ViewModel` | `@ViewModelScoped` |

**Code Snippet:**
```kotlin
// 1. Application — запускает Hilt
@HiltAndroidApp
class MyApplication : Application()

// 2. Activity — разрешает инъекции
@AndroidEntryPoint
class MainActivity : ComponentActivity() { ... }

// 3. @Inject constructor — простые зависимости
class UserRepository @Inject constructor(
    private val api: UserApi,
    private val dao: UserDao
)

// 4. @Module + @Provides — для внешних зависимостей (Retrofit, Room, OkHttp)
@Module
@InstallIn(SingletonComponent::class) // живёт всё время жизни приложения
object NetworkModule {

    @Provides
    @Singleton
    fun provideOkHttpClient(): OkHttpClient = OkHttpClient.Builder().build()

    @Provides
    @Singleton
    fun provideRetrofit(client: OkHttpClient): Retrofit = Retrofit.Builder()
        .baseUrl(BuildConfig.BASE_URL)
        .client(client)
        .build()

    @Provides
    @Singleton
    fun provideUserApi(retrofit: Retrofit): UserApi = retrofit.create(UserApi::class.java)
}

// 5. @Binds — для интерфейсов (говорим Hilt какую реализацию использовать)
interface UserRepository
class UserRepositoryImpl @Inject constructor(private val api: UserApi) : UserRepository

@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds
    @Singleton
    abstract fun bindUserRepository(impl: UserRepositoryImpl): UserRepository
}

// 6. @HiltViewModel — ViewModel
@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository,
    savedStateHandle: SavedStateHandle // Hilt умеет внедрять SavedStateHandle
) : ViewModel() { ... }

// 7. Compose — получение ViewModel
@Composable
fun UserScreen(viewModel: UserViewModel = hiltViewModel())

// 8. @Qualifier — два разных экземпляра одного типа
@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class AuthOkHttpClient

@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class PublicOkHttpClient

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides @Singleton @AuthOkHttpClient
    fun provideAuthClient(): OkHttpClient = OkHttpClient.Builder()
        .addInterceptor(AuthInterceptor()).build()

    @Provides @Singleton @PublicOkHttpClient
    fun providePublicClient(): OkHttpClient = OkHttpClient.Builder().build()
}

// Использование квалификатора
class SomeService @Inject constructor(
    @AuthOkHttpClient private val authClient: OkHttpClient
)
```

**Pitfalls:**
- `@HiltAndroidApp` на Application — без этого Hilt не инициализируется
- `@AndroidEntryPoint` нужен на каждой Activity/Fragment где используется инъекция
- `@Singleton` vs `@ViewModelScoped`: `@Singleton` — один экземпляр на всё приложение; `@ViewModelScoped` — один на ViewModel
- `@Binds` требует abstract класс/функцию; `@Provides` — обычная функция
- Hilt не поддерживает инъекцию в `companion object` и `static` поля

**Connections:**
- [[MVVM-Hilt-в-Compose]] — Hilt в связке с Compose и ViewModel
- [[Retrofit]] — NetworkModule для предоставления Retrofit
- [[Room]] — DatabaseModule для предоставления Room
- [[DataStore]] — DataStoreModule для предоставления DataStore
