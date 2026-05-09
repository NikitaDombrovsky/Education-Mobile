---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Тестирование
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Unit testing: JUnit + Mockk

**Concept:**
Юнит-тесты выполняются на JVM без устройства (`src/test/`). JUnit предоставляет аннотации и assertions. Mockk — мок-библиотека для Kotlin с DSL-синтаксом. `runTest` — тестирование coroutines без реального `delay`.

**Mechanism:**
- `@Test` — тестовая функция
- `@Before` / `@After` — setup/teardown перед/после каждого теста
- `mockk<T>()` — создание мока; `mockk<T>(relaxed = true)` — дефолтные значения
- `every { mock.method() } returns value` — настройка поведения
- `verify { mock.method(any()) }` — проверка вызова
- `coEvery` / `coVerify` — для suspend-функций
- `runTest` — тест корутин, пропускает `delay()`

**Паттерн Given-When-Then:**
1. **Given** — подготовка данных и моков
2. **When** — вызов тестируемого кода
3. **Then** — проверка assertions / verify

**Code Snippet:**
```kotlin
// build.gradle.kts
testImplementation("junit:junit:4.13.2")
testImplementation("io.mockk:mockk:1.x.x")
testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.x.x")
testImplementation("app.cash.turbine:turbine:1.x.x") // для Flow

// Базовый тест
class CalculatorTest {
    @Test
    fun `addition returns correct sum`() {
        // Given
        val calculator = Calculator()
        // When
        val result = calculator.add(2, 3)
        // Then
        assertEquals(5, result)
    }
}

// Mockk — мокирование зависимостей
class UserViewModelTest {
    private val repository: UserRepository = mockk()
    private lateinit var viewModel: UserViewModel

    @Before
    fun setup() {
        viewModel = UserViewModel(repository)
    }

    @Test
    fun `loadUser emits success state`() = runTest {
        // Given
        val user = User(id = "1", name = "Ivan")
        coEvery { repository.getUser("1") } returns Result.success(user)

        // When
        viewModel.loadUser("1")

        // Then
        assertEquals(UiState.Success(user), viewModel.uiState.value)
        coVerify(exactly = 1) { repository.getUser("1") }
    }

    @Test
    fun `loadUser emits error state on failure`() = runTest {
        // Given
        coEvery { repository.getUser(any()) } throws IOException("Network error")

        // When
        viewModel.loadUser("1")

        // Then
        assertTrue(viewModel.uiState.value is UiState.Error)
    }
}

// Тестирование Flow с Turbine
class UserRepositoryTest {
    private val dao: UserDao = mockk()
    private val api: UserApi = mockk()
    private val repository = UserRepositoryImpl(api, dao)

    @Test
    fun `observeUser emits users from database`() = runTest {
        // Given
        val users = listOf(UserEntity(id = "1", name = "Ivan"))
        every { dao.observeById("1") } returns flowOf(users)

        // When & Then
        repository.observeUser("1").test {
            assertEquals("Ivan", awaitItem().name)
            awaitComplete()
        }
    }
}

// Relaxed mock — не нужно настраивать все методы
val relaxedMock: UserRepository = mockk(relaxed = true)
// relaxedMock.getUser("1") → вернёт пустой объект, не упадёт

// Spy — реальный объект с подменой отдельных методов
val calculator = spyk(Calculator())
every { calculator.add(1, 2) } returns 100 // только этот вызов подменяем

// Capture arguments
val slot = slot<String>()
every { repository.getUser(capture(slot)) } returns mockk()
repository.getUser("test_id")
assertEquals("test_id", slot.captured)

// MainDispatcherRule для ViewModels
class MainDispatcherRule(
    val testDispatcher: TestCoroutineDispatcher = TestCoroutineDispatcher()
) : TestWatcher() {
    override fun starting(description: Description) {
        Dispatchers.setMain(testDispatcher)
    }
    override fun finished(description: Description) {
        Dispatchers.resetMain()
        testDispatcher.cleanupTestCoroutines()
    }
}

class ViewModelTest {
    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()
    // теперь viewModelScope.launch { } работает в тестах
}
```

**Pitfalls:**
- `runBlocking` в тестах — блокирует поток; используй `runTest` для корутин
- `mockk()` без `relaxed = true` → все незаданные методы бросают исключение
- `coEvery` / `coVerify` для `suspend`-функций; обычный `every` / `verify` для обычных
- `Dispatchers.Main` в тестах → нужен `MainDispatcherRule` или `Dispatchers.setMain()`
- `verify { mock.method() }` без `exactly` → проверяет `exactly = 1`

**Connections:**
- [[Coroutines]] — runTest для тестирования корутин
- [[Архитектура-для-тестирования]] — тестируемая архитектура
- [[TDD]] — Test-Driven Development
