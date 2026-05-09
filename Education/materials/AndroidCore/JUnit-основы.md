---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Testing/JUnit.md
tags:
  - Тестирование
  - Kotlin
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# JUnit — основы

**Concept:**
JUnit — фреймворк для написания и запуска unit-тестов на JVM. Позволяет сравнивать ожидаемый результат с фактическим через аннотации и assertions.

**Mechanism:**
- Аннотация `@Test` помечает метод как тестовый — JUnit запустит его автоматически.
- `Assert.*` — набор методов для проверки условий.
- Первый параметр `assertEquals` — **ожидаемое** значение, второй — **фактическое**.
- При падении теста можно передать сообщение об ошибке третьим параметром.

**Code Snippet:**
```kotlin
import org.junit.Assert
import org.junit.Test

class MathTest {

    @Test
    fun `sum of two numbers equals expected`() {
        val actual = 1 + 2
        val expected = 3

        // Базовая проверка равенства
        Assert.assertEquals(expected, actual)

        // С сообщением при падении
        Assert.assertEquals("Сумма должна быть 3", expected, actual)
    }

    @Test
    fun `result is positive`() {
        val actual = 5
        Assert.assertTrue(actual > 0)
    }

    @Test
    fun `result is not zero`() {
        val actual = 5
        Assert.assertFalse(actual == 0)
    }

    @Test
    fun `object is not null`() {
        val result: String? = "hello"
        Assert.assertNotNull(result)
    }
}
```

**Pitfalls:**
- Порядок параметров в `assertEquals(expected, actual)` — ошибка порядка даёт misleading-сообщение при падении
- Не использовать `assertTrue(a == b)` вместо `assertEquals(a, b)` — последний показывает оба значения при падении
- Один `@Test` метод должен проверять один сценарий

**Connections:**
- [[Unit-тесты]] — JUnit является основным инструментом для их написания
- [[Интеграционные-тесты]] — JUnit применяется и на этом уровне
- [[TDD]] — JUnit используется в каждой итерации цикла Red-Green-Refactor
- [[Red-Green-Refactor]] — тест пишется с JUnit на фазе Red
