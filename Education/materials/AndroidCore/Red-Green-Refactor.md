---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Testing/Red Green Refactor.md
tags:
  - Тестирование
  - Kotlin
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Red-Green-Refactor

**Concept:**
Red-Green-Refactor — три шага цикла TDD. Определяют строгий порядок действий: сначала падающий тест, затем минимальный код для его прохождения, затем очистка кода.

**Mechanism:**

| Шаг | Цвет | Действие |
|---|---|---|
| 1 | Red | Написать падающий тест. Запустить — убедиться, что он красный. |
| 2 | Green | Написать минимальный код, чтобы тест прошёл. Не думать о чистоте. |
| 3 | Refactor | Улучшить код, не меняя поведения. Тесты должны оставаться зелёными. |

Ключевое правило: **нельзя переходить к следующему шагу, не завершив текущий**.

**Code Snippet:**
```kotlin
// RED: пишем тест — он не компилируется или падает
@Test
fun `discount is applied for premium users`() {
    val calculator = PriceCalculator()
    val result = calculator.getPrice(basePrice = 100, isPremium = true)
    assertEquals(80, result) // ожидаем скидку 20%
}

// GREEN: минимальная реализация, которая делает тест зелёным
class PriceCalculator {
    fun getPrice(basePrice: Int, isPremium: Boolean): Int {
        return if (isPremium) (basePrice * 0.8).toInt() else basePrice
    }
}

// REFACTOR: улучшаем читаемость, не меняя логику
class PriceCalculator {
    private val premiumDiscount = 0.20

    fun getPrice(basePrice: Int, isPremium: Boolean): Int {
        val discount = if (isPremium) premiumDiscount else 0.0
        return (basePrice * (1 - discount)).toInt()
    }
}
```

**Pitfalls:**
- Пропускать фазу Red и начинать сразу с кода — теряется уверенность, что тест вообще работает
- На фазе Green добавлять лишнюю функциональность "заодно" — нарушает YAGNI
- Рефакторить без зелёных тестов — теряется страховочная сеть

**Connections:**
- [[TDD]] — Red-Green-Refactor является основным циклом TDD
- [[JUnit-основы]] — тест на фазе Red пишется с помощью JUnit
- [[Покрытие-тестами]] — каждая итерация цикла увеличивает покрытие
