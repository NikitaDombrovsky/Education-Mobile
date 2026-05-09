---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Repository pattern — самостоятельная заметка

**Concept:**
Repository — паттерн доступа к данным. Скрывает детали источников (сеть/БД/кэш) за единым API. Для ViewModel и Use Case неважно, откуда данные. Repository — единственный источник истины (Single Source of Truth).

**Mechanism:**
- Координирует **несколько Data Sources**: сеть (Retrofit/Ktor), локальная БД (Room), настройки (DataStore)
- Main-safe: все suspend-функции, переключение диспетчеров внутри репозитория
- **SSOT**: все изменения данных → только через репозиторий → уведомление подписчиков
- Маппинг на границе: DTO (сеть/БД) → Domain entity в репозитории
- Offline-first: сначала показываем кэш, обновляем из сети фоном

**Offline-first стратегии:**
| Стратегия | Описание |
|---|---|
| Cache-first | Читаем из БД, фоном обновляем из сети, БД → emit |
| Network-first | Обновляем из сети → пишем в БД → БД emit |
| Network-only | Всегда из сети, кэш не используется |

**Code Snippet:**
```kotlin
// Интерфейс — в Domain layer
interface UserRepository {
    fun observeUser(id: String): Flow<User>
    suspend fun refreshUser(id: String)
    suspend fun updateUser(user: User): Result<Unit>
}

// Реализация — в Data layer
class UserRepositoryImpl(
    private val api: UserApi,           // Retrofit service
    private val userDao: UserDao,        // Room DAO
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO
) : UserRepository {

    // SSOT: наблюдаем за Room, Room обновляется из сети
    override fun observeUser(id: String): Flow<User> =
        userDao.observeById(id).map { it.toDomain() }

    // Обновление: сеть → БД → Flow автоматически обновится
    override suspend fun refreshUser(id: String) = withContext(ioDispatcher) {
        val dto = api.fetchUser(id)
        userDao.upsert(dto.toEntity())
    }

    // Запись с обработкой ошибок
    override suspend fun updateUser(user: User): Result<Unit> =
        withContext(ioDispatcher) {
            runCatching {
                api.updateUser(user.toDto())
                userDao.upsert(user.toEntity())
            }
        }
}

// Offline-first: cache-first паттерн
fun observePosts(userId: String): Flow<List<Post>> = flow {
    // 1. Сразу отдаём кэш
    val cached = postDao.getByUser(userId).first()
    emit(cached.map { it.toDomain() })

    // 2. Обновляем из сети
    try {
        val fresh = api.fetchPosts(userId)
        postDao.insertAll(fresh.map { it.toEntity() })
    } catch (e: IOException) {
        // Нет сети — отдаём кэш молча
    }

    // 3. Наблюдаем за БД — будет emit при обновлении
    emitAll(postDao.observeByUser(userId).map { it.map { p -> p.toDomain() } })
}

// Singleton через Hilt
@Singleton
class UserRepositoryImpl @Inject constructor(
    private val api: UserApi,
    private val dao: UserDao
) : UserRepository { /* ... */ }

// ViewModel использует репозиторий через Use Case или напрямую
class UserViewModel(
    private val repository: UserRepository
) : ViewModel() {
    val user = repository.observeUser("123")
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), null)

    fun refresh() = viewModelScope.launch {
        repository.refreshUser("123")
    }
}
```

**Pitfalls:**
- Не делай репозиторий «толстым» (God Object) — одна ответственность (один тип сущности)
- Всегда `withContext(Dispatchers.IO)` внутри репозитория для сетевых/БД-операций
- Не возвращай сетевые DTO из репозитория в Domain/UI — всегда маппи
- Singleton через DI (Hilt `@Singleton`), не через companion object `get()`

**Connections:**
- [[Clean-Architecture-UseCases]] — репозитории используются Use Cases
- [[Room]] — Room DAO как источник данных
- [[Retrofit]] — Retrofit service как источник данных
- [[Flow]] — репозитории возвращают Flow для реактивных обновлений
- [[Hilt-основы-DI]] — DI для инъекции репозиториев
