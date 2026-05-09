---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - Coroutines
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Coroutines — основы

**Concept:**
Корутина — приостанавливаемое вычисление. Концептуально похожа на поток, но не привязана к нативному потоку. Может приостановиться (сохранив стек вызовов и переменные) и возобновиться позже — в том числе на другом потоке. Основа асинхронного кода в Android.

**Mechanism:**
`suspend fun` компилируется в машину состояний с параметром `Continuation`. В точках вызова других `suspend`-функций корутина может встать на паузу, **освободив поток** для других задач — без блокировки.

**Structured Concurrency**: все корутины живут в `CoroutineScope`. Отмена scope — каскадная отмена всех дочерних корутин. Дочерняя корутина не может пережить родительскую.

**Code Snippet:**
```kotlin
// suspend — функция может приостановиться
suspend fun fetchUser(id: Int): User {
    return withContext(Dispatchers.IO) { // переключаем поток
        api.getUser(id) // блокирующий (или suspend) вызов
    }
}

// Dispatchers
// Dispatchers.Main    — UI-поток Android
// Dispatchers.IO      — сеть, файлы, БД (расширяемый пул потоков)
// Dispatchers.Default — CPU-intensive задачи (пул = кол-во ядер)
// Dispatchers.Unconfined — немедленно на текущем потоке (не для продакшна)

// launch — «выстрелил и забыл», возвращает Job
viewModelScope.launch {
    val user = fetchUser(42) // suspend — не блокирует Main
    _uiState.value = UiState.Success(user)
}

// async/await — получить результат
viewModelScope.launch {
    val deferredA = async { fetchData("endpoint_a") }
    val deferredB = async { fetchData("endpoint_b") }
    val resultA = deferredA.await() // ждём параллельно
    val resultB = deferredB.await()
    combine(resultA, resultB)
}

// withContext — переключение диспетчера без нового scope
suspend fun parseJson(json: String): Data = withContext(Dispatchers.Default) {
    heavyParsing(json) // CPU работа — не на Main
}

// CoroutineScope в Android
class MyViewModel : ViewModel() {
    // viewModelScope — отменяется при onCleared()
    fun loadData() = viewModelScope.launch { /* ... */ }
}

// lifecycleScope — в Activity/Fragment
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.uiState.collect { state -> render(state) }
    }
}

// Отмена
val job = viewModelScope.launch {
    repeat(1000) { i ->
        ensureActive() // проверяет отмену, бросает CancellationException
        delay(100)     // suspend-точки тоже проверяют отмену
        process(i)
    }
}
job.cancel() // отмена каскадная для всех дочерних

// Обработка ошибок
viewModelScope.launch {
    try {
        val data = riskyOperation()
    } catch (e: CancellationException) {
        throw e // ВСЕГДА пробрасывай CancellationException!
    } catch (e: Exception) {
        _error.value = e.message
    }
}

// SupervisorJob — ошибка в одной дочерней не отменяет остальных
val supervisorScope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
```

**Pitfalls:**
- `CancellationException` нельзя «съедать» — всегда `throw e` после обработки
- `GlobalScope` — антипаттерн: нет структурированного управления, утечки
- `runBlocking` блокирует поток — только в тестах и `main()`
- `async` без `await` — ошибки внутри молча теряются если не ждать `Deferred`
- `Dispatchers.IO` для БД-операций Room — но Room уже suspend-совместим и сам переключает потоки

**Connections:**
- [[Flow]] — реактивные потоки данных поверх корутин
- [[ViewModel-в-Compose]] — `viewModelScope` для запуска корутин
- [[collectAsState-StateFlow]] — подписка на StateFlow в Compose
