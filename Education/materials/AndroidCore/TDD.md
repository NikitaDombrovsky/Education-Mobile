---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Testing/Test-Driven-Development.md
tags:
  - Тестирование
  - Kotlin
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# TDD (Test-Driven Development)

**Concept:**
TDD — процесс разработки, при котором тесты пишутся **до** реализации. Применим к любой платформе (Android, iOS, web). Это не библиотека, а дисциплина.

**Mechanism:**
Базовый цикл: [[Red-Green-Refactor]] — написать падающий тест → написать минимальный код → рефакторинг.

Ключевые правила:
1. Всегда начинать с **падающего теста** — никогда не писать код без теста.
2. Писать только столько кода, сколько нужно для прохождения текущего теста.
3. Если нужна новая функциональность — сначала новый тест.
4. Рефакторинг проводить только при зелёных тестах.

Преимущества TDD:

| Преимущество | Суть |
|---|---|
| Намеренное написание | Фокус на результате с самого начала |
| Автодокументация | Тесты — актуальная документация поведения |
| Поддерживаемый код | Слабая связанность классов — требование тестируемости |
| Уверенность | Тесты — страховочная сеть при изменениях |
| Высокое покрытие | Тесты пишутся параллельно с кодом |

**Code Snippet:**
```kotlin
// Шаг 1 (Red): пишем тест до реализации
class UserValidatorTest {

    private val validator = UserValidator()

    @Test
    fun `email without @ is invalid`() {
        val result = validator.isValidEmail("notanemail")
        assertFalse(result)
    }

    @Test
    fun `email with @ and domain is valid`() {
        val result = validator.isValidEmail("user@example.com")
        assertTrue(result)
    }
}

// Шаг 2 (Green): минимальная реализация
class UserValidator {
    fun isValidEmail(email: String): Boolean {
        return email.contains("@") && email.contains(".")
    }
}

// Шаг 3 (Refactor): улучшаем при необходимости
class UserValidator {
    private val emailRegex = Regex("^[\\w.]+@[\\w]+\\.[\\w]+$")

    fun isValidEmail(email: String): Boolean = emailRegex.matches(email)
}
```

**Pitfalls:**
- TDD не означает 100% покрытие — покрывай критичную бизнес-логику
- Применение TDD к UI-коду затруднено — лучше использовать на уровне ViewModel/Domain
- Плохо написанные тесты замедляют разработку, а не ускоряют — написание хороших тестов требует практики

**Connections:**
- [[Red-Green-Refactor]] — основной цикл TDD
- [[Unit-тесты]] — большинство TDD-тестов пишется на этом уровне
- [[JUnit-основы]] — инструмент для TDD в Android/Kotlin
- [[Покрытие-тестами]] — TDD органически повышает покрытие
- [[Архитектура-для-тестирования]] — TDD стимулирует к правильной архитектуре
- [[MVVM-и-MVI]] — ViewModel легко покрывается TDD без зависимости от Android framework
