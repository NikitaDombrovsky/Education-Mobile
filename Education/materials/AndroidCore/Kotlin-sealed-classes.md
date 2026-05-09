---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Sealed classes и sealed interfaces

**Concept:**
Sealed class — класс с закрытой иерархией: все подклассы известны компилятору заранее и находятся в одном пакете. Используется для представления фиксированного набора состояний (например, `Success` / `Failure`).

**Mechanism:**
- Конструктор sealed class всегда **приватный** — создавать экземпляры извне нельзя
- Подклассом может быть `data class`, `object` (синглтон) или обычный `class`
- До Kotlin 1.1 — подклассы только внутри родительского класса; с 1.1 — в том же файле; с 1.5+ — в том же пакете
- `when` с sealed class **не требует `else`** — компилятор проверяет полноту веток на этапе компиляции
- При добавлении нового подкласса неполный `when` не скомпилируется — безопасный рефакторинг

**Sealed class vs sealed interface:**
| | sealed class | sealed interface |
|---|---|---|
| Конструктор | есть (приватный) | нет |
| Состояние | может хранить | нет (только через реализаторов) |
| Наследование | один родитель | несколько интерфейсов |

**Sealed class vs enum:**
| | enum | sealed class |
|---|---|---|
| Уровень | значений (инстансы) | типов |
| Данные | один набор параметров | каждый подкласс — свой набор |
| Экземпляры | строго по одному | любое количество (если class) |

**Code Snippet:**
```kotlin
// Объявление
sealed class Result {
    data class Success(val data: List<Int>) : Result()
    data class Failure(val error: Throwable?) : Result()
    object Loading : Result()
}

// sealed interface — класс может реализовывать несколько
sealed interface UiState
data class Loaded(val items: List<String>) : UiState
object Empty : UiState

// when без else — компилятор проверит все ветки
fun handle(result: Result) = when (result) {
    is Result.Success  -> showData(result.data)   // Smart Cast: Result.Success
    is Result.Failure  -> showError(result.error)
    Result.Loading     -> showSpinner()
    // else не нужен!
}
```

**Pitfalls:**
- `when` как **выражение** (не statement) → обязан покрывать все ветки, `else` не нужен
- `when` как **statement** → `else` необязателен, но компилятор не предупредит о пропущенной ветке
- Sealed interface не заменяет sealed class если нужно хранить состояние в базовом типе

**Connections:**
- [[Kotlin-data-value-classes]] — data class часто используется как подкласс sealed
- [[MVVM-и-MVI]] — sealed class как UiState / UiEvent в MVI
- [[Flow]] — sealed class как тип элементов потока
