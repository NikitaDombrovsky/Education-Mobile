---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - Coroutines
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Обработка исключений: CoroutineExceptionHandler, try/catch

**Concept:**
Исключение в дочерней корутине поднимается по иерархии `Job`. `launch` — исключение немедленно распространяется. `async` — инкапсулирует в `Deferred`, бросает при `await()`. `CoroutineExceptionHandler` — последний рубеж для необработанных ошибок.

**Mechanism:**

**launch vs async:**
| | launch | async |
|---|---|---|
| Где бросает | Сразу, в Job | При вызове `await()` |
| try/catch снаружи | **Не работает** | `try { await() }` — работает |
| Поведение без обработки | Отменяет родителя | Хранит в Deferred |

**CoroutineExceptionHandler (CEH):**
- Перехватывает необработанные исключения, дошедшие до **корня** иерархии
- Работает только в `CoroutineScope` или **корневой** корутине (прямой потомок scope/supervisorScope)
- Во вложенных корутинах — бесполезен (делегируют родителю)
- Без CEH + без обработки → крах приложения (UncaughtExceptionHandler)

**CancellationException — не ошибка:**
- Не распространяется вверх
- Игнорируется CEH
- Нельзя «проглатывать» в catch — всегда `throw e`

**Code Snippet:**
```kotlin
// CoroutineExceptionHandler
val handler = CoroutineExceptionHandler { _, exception ->
    println("Caught: $exception")
}

// Работает: CEH в CoroutineScope
val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main + handler)
scope.launch {
    throw RuntimeException("error") // поймает handler
}

// Работает: CEH в корневой корутине (прямой потомок scope)
viewModelScope.launch(handler) {
    throw RuntimeException("error")
}

// НЕ работает: CEH во вложенной корутине
viewModelScope.launch {
    launch(handler) { // handler здесь игнорируется
        throw RuntimeException("error") // дойдёт до viewModelScope
    }
}

// try/catch внутри корутины
viewModelScope.launch {
    try {
        val data = api.fetchData()
        _state.value = UiState.Success(data)
    } catch (e: CancellationException) {
        throw e // ВСЕГДА пробрасывать!
    } catch (e: IOException) {
        _state.value = UiState.Error(e.message)
    }
}

// async — ошибка при await()
viewModelScope.launch {
    val deferred = async { api.fetchData() }
    try {
        val data = deferred.await() // ошибка здесь
    } catch (e: Exception) {
        handleError(e)
    }
}

// try/catch снаружи launch — НЕ работает
try {
    viewModelScope.launch { throw RuntimeException() } // launch возвращает Job, не бросает
} catch (e: Exception) {
    // НИКОГДА не выполнится
}

// NonCancellable — cleanup при отменённой корутине
viewModelScope.launch {
    try {
        longOperation()
    } catch (e: CancellationException) {
        throw e
    } finally {
        withContext(NonCancellable) {
            closeResources() // suspend OK в NonCancellable
        }
    }
}

// supervisorScope + async — независимая обработка ошибок
viewModelScope.launch {
    supervisorScope {
        val d1 = async { loadUser() }
        val d2 = async { loadPosts() }
        val user = try { d1.await() } catch (e: Exception) { null }
        val posts = try { d2.await() } catch (e: Exception) { emptyList() }
    }
}
```

**Pitfalls:**
- `try { launch { ... } } catch` — **не ловит** исключения внутри launch
- CEH во вложенных корутинах — игнорируется
- `CancellationException` — не проглатывать! `catch (e: Exception) { throw e }` если e is CancellationException
- `async` без `await` — ошибки молча теряются (если нет SupervisorJob)
- Без CEH в production → крах приложения при необработанном исключении

**Connections:**
- [[Coroutines-CoroutineScope-SupervisorJob]] — SupervisorJob изолирует ошибки
- [[Coroutines]] — основы, launch/async
- [[Coroutines-async-await]] — подробнее о async/await
