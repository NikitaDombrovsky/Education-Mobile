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

# Иерархия CoroutineScope и SupervisorJob

**Concept:**
Структурированный параллелизм: каждая корутина имеет родителя. Родитель ждёт всех потомков. `Job` — ошибка одного дочернего = отмена всех. `SupervisorJob` — изолирует дочерние: ошибка одного не влияет на остальных.

**Mechanism:**

**Job (стандартный):**
- Ошибка дочерней → отмена родителя → отмена всех братьев («один за всех»)
- Отмена всегда каскадная сверху вниз

**SupervisorJob:**
- Ошибка дочерней → только эта корутина завершается
- Остальные дочерние продолжают работу
- **Важно:** `SupervisorJob` должен быть **прямым** родителем дочерних корутин

**Отмена (кооперативная):**
- `cancel()` → флаг отмены; корутина останавливается на ближайшей `suspend`-точке
- `CancellationException` — не ошибка: не поднимается вверх по иерархии
- Для suspend-кода при очистке: `withContext(NonCancellable) { ... }`

**Распространение ошибок:**
| Тип | Поведение при ошибке дочерней |
|---|---|
| `Job` | Отмена родителя + всех братьев |
| `SupervisorJob` | Только дочерняя, другие живут |
| `supervisorScope { }` | Как SupervisorJob, но временно |

**Code Snippet:**
```kotlin
// Job — одна ошибка = всё отменяется
val scope = CoroutineScope(Job() + Dispatchers.Main)
scope.launch { delay(100); throw RuntimeException("fail") }
scope.launch { delay(200); println("never prints") } // отменяется

// SupervisorJob — изоляция ошибок
val supervisorScope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
supervisorScope.launch {
    throw RuntimeException("fail in child 1")
}
supervisorScope.launch {
    delay(200)
    println("this runs!") // продолжает работу
}

// supervisorScope {} — временный supervisor
viewModelScope.launch {
    supervisorScope {
        val deferred1 = async { riskyOperation1() }
        val deferred2 = async { riskyOperation2() }
        // ошибка в deferred1 не отменяет deferred2
        try { deferred1.await() } catch (e: Exception) { handleError(e) }
        deferred2.await()
    }
}

// Отмена — кооперативная
val job = viewModelScope.launch {
    repeat(1000) { i ->
        ensureActive()    // проверяет isActive, бросает CancellationException
        delay(100)        // suspend-точка — также проверяет отмену
        process(i)
    }
}
job.cancel()

// Cleanup в отменённой корутине — NonCancellable
viewModelScope.launch {
    try {
        longOperation()
    } finally {
        withContext(NonCancellable) {
            saveProgress() // suspend-вызов при отмене
        }
    }
}

// Android scopes
class MyViewModel : ViewModel() {
    // viewModelScope = SupervisorJob + Dispatchers.Main — отменяется в onCleared()
    fun load() = viewModelScope.launch { /* ... */ }
}

// lifecycleScope (Activity/Fragment) — отменяется при Destroy
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.uiState.collect { render(it) }
    }
}
```

**Pitfalls:**
- Передача `SupervisorJob` внутрь `launch(SupervisorJob())` — **не работает как ожидается**: новый Job становится родителем только этой корутины, но её вложенные корутины всё равно используют обычный Job
- `GlobalScope` — антипаттерн: не привязан к lifecycle, утечки
- `CancellationException` **нельзя проглатывать** — всегда `throw e` в catch
- `withContext(NonCancellable)` — только для cleanup в `finally`; не использовать в бизнес-логике

**Connections:**
- [[Coroutines]] — основы корутин
- [[Coroutines-exceptions]] — CoroutineExceptionHandler
- [[MVVM-и-MVI]] — viewModelScope/lifecycleScope в Android
