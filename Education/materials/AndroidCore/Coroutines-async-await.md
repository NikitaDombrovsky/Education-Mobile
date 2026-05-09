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

# async/await и structured concurrency

**Concept:**
`async` запускает корутину и возвращает `Deferred<T>` — «обещание» результата. `await()` получает результат (suspend). Используется для параллельного выполнения нескольких задач. `coroutineScope { }` — основа структурированного параллелизма.

**Mechanism:**
- `launch` → `Job` (нет результата), `async` → `Deferred<T>` (есть результат)
- `Deferred` — расширение `Job`: можно отменить (`cancel()`), проверить (`isCompleted`)
- `await()` — suspend: приостанавливает до готовности результата
- Ошибка в `async` без `await` → молча теряется (если SupervisorJob) или отменяет родителя (Job)

**coroutineScope { }:**
- Наследует контекст родителя, создаёт новый `Job` как родитель дочерних
- Ждёт завершения **всех** дочерних перед возвратом
- Ошибка дочерней → отмена всей области + отмена остальных дочерних

**GlobalScope — антипаттерн:**
- Не привязан к lifecycle компонента
- Корутины живут как приложение → утечки памяти
- Не поддерживает structured concurrency

**Code Snippet:**
```kotlin
// Последовательно — долго
suspend fun sequential(): Int {
    val a = loadA() // 2 сек
    val b = loadB() // 2 сек
    return a + b    // итого: 4 сек
}

// Параллельно с async — быстро
suspend fun parallel(): Int = coroutineScope {
    val deferredA = async { loadA() } // стартует сразу
    val deferredB = async { loadB() } // стартует сразу
    deferredA.await() + deferredB.await() // ждём оба — итого: 2 сек
}

// Ленивый async — запускается только при await()
suspend fun lazy() = coroutineScope {
    val deferred = async(start = CoroutineStart.LAZY) { heavyComputation() }
    // deferred ещё не работает
    deferred.await() // запускается здесь
}

// coroutineScope — гарантирует завершение всех дочерних
suspend fun loadAll(): Pair<User, List<Post>> = coroutineScope {
    val user = async { repository.getUser() }
    val posts = async { repository.getPosts() }
    user.await() to posts.await() // возврат только после обоих
}

// Ошибка в async — поведение зависит от родителя
viewModelScope.launch {
    // viewModelScope использует SupervisorJob → async изолирован
    val d1 = async { api.fetchUser() }    // может упасть
    val d2 = async { api.fetchPosts() }   // продолжит работу

    val user = try { d1.await() } catch (e: Exception) { null }
    val posts = try { d2.await() } catch (e: Exception) { emptyList() }
}

// coroutineScope vs supervisorScope
suspend fun withNormalScope() = coroutineScope {
    async { throw Exception() } // все остальные отменяются
    async { delay(1000); "result" }
}

suspend fun withSupervisor() = supervisorScope {
    async { throw Exception() } // только этот упадёт
    async { delay(1000); "result" } // выполнится
}

// Await с cancellation
viewModelScope.launch {
    val deferred = async { loadData() }
    try {
        val result = deferred.await()
    } catch (e: CancellationException) {
        throw e  // не проглатывать!
    } catch (e: Exception) {
        handleError(e)
    }
}
```

**Pitfalls:**
- `async` без `await` + обычный `Job` → ошибка всё равно отменяет родителя
- `async { }.await()` без `coroutineScope` — нет параллелизма! Это эквивалентно последовательному коду
- `GlobalScope.async` — утечки, не используй
- Отмена `Deferred` через `deferred.cancel()` не влияет на родительский scope

**Connections:**
- [[Coroutines]] — основы, launch/async базовые
- [[Coroutines-exceptions]] — обработка ошибок при await
- [[Coroutines-CoroutineScope-SupervisorJob]] — supervisorScope для параллельной декомпозиции
