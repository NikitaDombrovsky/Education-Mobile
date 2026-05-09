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

# Clean Architecture: Use Cases и Domain layer

**Concept:**
Clean Architecture разделяет приложение на три слоя: Presentation → Domain → Data. Зависимости направлены строго **внутрь** (к Domain). Domain layer содержит чистую бизнес-логику без зависимостей от Android-фреймворка.

**Mechanism:**

**Три слоя:**
| Слой | Содержит | Зависит от |
|---|---|---|
| Presentation | Composable, ViewModel, UI state | Domain |
| Domain | Use Cases, Entities, Repository interfaces | Ничего (чистый Kotlin) |
| Data | Repository impl., DataSources, DTO, Mappers | Domain (интерфейсы) |

**Правило зависимостей:** зависимости → только внутрь. Data и Presentation знают о Domain, но не друг о друге. Domain не знает ни о чём внешнем.

**Use Case (Interactor):**
- Один Use Case = одна бизнес-операция
- Main-safe: не блокирует UI-поток (suspend или Flow)
- Реализуется через `operator fun invoke()` — удобный вызов
- Не знает о деталях UI и базы данных

**Entities:** бизнес-объекты без зависимостей от фреймворков. Передаются через границы слоёв как простые data class.

**Code Snippet:**
```kotlin
// Domain layer — чистый Kotlin (нет android-импортов)

// Entity
data class User(
    val id: String,
    val name: String,
    val email: String
)

// Repository interface (в Domain, реализация в Data)
interface UserRepository {
    suspend fun getUser(id: String): Result<User>
    fun observeUsers(): Flow<List<User>>
}

// Use Case — одна операция
class GetUserUseCase(
    private val repository: UserRepository
) {
    suspend operator fun invoke(userId: String): Result<User> {
        return repository.getUser(userId)
    }
}

class ObserveUsersUseCase(
    private val repository: UserRepository
) {
    operator fun invoke(): Flow<List<User>> = repository.observeUsers()
}

// Data layer — реализация репозитория
class UserRepositoryImpl(
    private val api: UserApi,
    private val dao: UserDao
) : UserRepository {
    override suspend fun getUser(id: String): Result<User> = runCatching {
        val dto = api.fetchUser(id)
        dto.toDomain() // mapper: DTO → Domain entity
    }

    override fun observeUsers(): Flow<List<User>> =
        dao.observeAll().map { it.map(UserEntity::toDomain) }
}

// Presentation layer — ViewModel
class UserViewModel(
    private val getUserUseCase: GetUserUseCase,
    private val observeUsersUseCase: ObserveUsersUseCase
) : ViewModel() {

    val users: StateFlow<List<User>> = observeUsersUseCase()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    fun loadUser(id: String) = viewModelScope.launch {
        _uiState.value = UiState.Loading
        getUserUseCase(id)
            .onSuccess { user -> _uiState.value = UiState.Success(user) }
            .onFailure { e -> _uiState.value = UiState.Error(e.message) }
    }
}

// Mapper (Data layer)
fun UserDto.toDomain(): User = User(id = this.id, name = this.name, email = this.email)
```

**Pitfalls:**
- Use Case не обязателен для простых CRUD — добавляй только при наличии реальной бизнес-логики
- Domain layer не должен импортировать `android.*`, `retrofit2.*`, `room.*`
- Маппинг DTO → Domain на границе Data, не в Domain (Domain не знает о DTO)
- Не путай: Repository interface — в Domain; Repository impl — в Data

**Connections:**
- [[Repository-pattern]] — детальное описание Repository
- [[MVVM-и-MVI]] — Presentation layer архитектура
- [[Hilt-основы-DI]] — DI для инъекции Use Cases в ViewModel
- [[Мультимодульная-архитектура]] — разделение слоёв по модулям
