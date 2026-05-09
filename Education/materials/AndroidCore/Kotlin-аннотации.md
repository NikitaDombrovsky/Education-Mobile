---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Kotlin/Annotation.md
tags:
  - Kotlin
  - Тестирование
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Kotlin-аннотации — JUnit тесты

**Concept:**
Аннотации JUnit управляют жизненным циклом тестового класса: указывают какой метод является тестом, что выполнять до/после каждого теста и что выполнять один раз для всего класса.

**Mechanism:**
JUnit сканирует класс на наличие аннотаций через рефлексию и запускает методы в соответствующем порядке:

`@BeforeClass` → (`@Before` → `@Test` → `@After`) × N → `@AfterClass`

- `@Test` — маркирует метод как тест
- `@Before` — выполняется перед каждым тестом (инициализация объектов, `setUp`)
- `@After` — выполняется после каждого теста (сброс состояния, `tearDown`)
- `@BeforeClass` — выполняется один раз перед всеми тестами класса (открытие БД, соединений)
- `@AfterClass` — выполняется один раз после всех тестов класса (закрытие БД, соединений)

`@Before` и `@After` уменьшают дублирование кода — общая setup-логика выносится из каждого теста.

**Code Snippet:**
```kotlin
class UserRepositoryTest {

    private lateinit var repository: UserRepository
    private lateinit var db: TestDatabase

    @BeforeClass
    companion object {
        @JvmStatic
        @BeforeClass
        fun setupClass() {
            // Выполняется один раз: открыть тестовую БД
        }
    }

    @Before
    fun setUp() {
        // Выполняется перед каждым тестом
        db = TestDatabase.create()
        repository = UserRepository(db)
    }

    @Test
    fun `getUser returns correct user`() {
        val user = repository.getUser(1)
        assertEquals("Alice", user.name)
    }

    @Test
    fun `getUser throws on missing id`() {
        assertThrows<NoSuchElementException> {
            repository.getUser(-1)
        }
    }

    @After
    fun tearDown() {
        // Выполняется после каждого теста
        db.clearAll()
    }

    @AfterClass
    companion object {
        @JvmStatic
        @AfterClass
        fun tearDownClass() {
            // Выполняется один раз: закрыть тестовую БД
        }
    }
}
```

**Pitfalls:**
- `@BeforeClass` / `@AfterClass` в Kotlin требуют метода в `companion object` с аннотацией `@JvmStatic`
- `@Before` создаёт новые объекты перед каждым тестом — тесты не должны зависеть от порядка выполнения
- Не путать JUnit 4 (`@Before`) и JUnit 5 (`@BeforeEach`) — в Android исторически JUnit 4

[TODO: Требуется уточнение] — аннотации Kotlin для DI (Hilt: `@Inject`, `@Module`) и Compose (`@Composable`, `@Preview`) — источник содержит только JUnit.

**Connections:**
- [[Пирамида-тестирования]] — место unit-тестов с JUnit в стратегии тестирования
- [[Hilt-основы-DI]] — `@Inject`, `@Module` — аннотации DI-фреймворка
- [[Room]] — `@Entity`, `@Dao` — аннотации для маппинга БД
