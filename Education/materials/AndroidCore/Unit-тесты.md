---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Testing/Unit Tests.md
tags:
  - Тестирование
  - Kotlin
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Unit-тесты

**Concept:**
Unit-тест проверяет один конкретный исход одного метода в изоляции от всех зависимостей. Не требует устройства или эмулятора — выполняется на JVM.

**Mechanism:**
- **SUT (System Under Test)** — один тестируемый класс.
- Все зависимости заменяются моками или стабами.
- Каждый тест состоит из трёх фаз: **Set Up → Assert → Teardown**.
- Также называются **small tests**.
- Независимы от Android framework, поэтому выполняются быстрее всего.

**Code Snippet:**
```kotlin
import org.junit.Assert.assertEquals
import org.junit.Test

class CalculatorTest {

    private val calculator = Calculator()

    @Test
    fun `addition returns correct sum`() {
        // Set Up
        val a = 2
        val b = 3

        // Act
        val result = calculator.add(a, b)

        // Assert
        assertEquals(5, result)
    }
}
```

**Pitfalls:**
- Тестировать реализацию вместо поведения — тест ломается при рефакторинге без изменения логики
- Не мокировать зависимости — тест перестаёт быть изолированным
- Тестировать несколько сценариев в одном тесте — нарушает принцип атомарности

**Connections:**
- [[Пирамида-тестирования]] — unit-тесты составляют основание пирамиды
- [[JUnit-основы]] — основной фреймворк для написания unit-тестов
- [[Robolectric]] — позволяет тестировать Android-зависимый код без эмулятора
- [[TDD]] — процесс, в котором unit-тесты пишутся до кода
- [[Покрытие-тестами]] — unit-тесты дают наибольший прирост покрытия при минимальных затратах
