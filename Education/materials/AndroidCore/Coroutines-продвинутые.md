---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Kotlin/Coroutines.md
tags:
  - Kotlin
  - Coroutines
  - Многопоточность
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Coroutines — продвинутые паттерны

**Concept:**
Расширенные возможности корутин: изоляция ошибок через `SupervisorScope`, централизованная обработка через `CoroutineExceptionHandler`, межкорутинное взаимодействие через `Channel`. Дополняет базовую заметку [[Coroutines]].

**Mechanism:**

**SupervisorScope / SupervisorJob**
В обычном `CoroutineScope` сбой одной дочерней корутины отменяет всех остальных. `SupervisorJob` изолирует ошибки: каждая дочерняя корутина падает независимо, не затрагивая «сестёр».

**CoroutineExceptionHandler**
Перехватчик необработанных исключений на уровне scope/корутины. Вызывается когда ошибка не поймана внутри корутины. Используется вместе с `launch` (не работает с `async/await` — там ошибка упакована в `Deferred`).

**Channel**
Примитив для передачи данных между корутинами: producer–consumer. В отличие от `Flow`, `Channel` горячий — данные отправляются независимо от наличия подписчиков. `produce {}` — удобный builder для канала-producer.

**Code Snippet:**
```kotlin
// SupervisorScope — изоляция ошибок
supervisorScope {
    val jobA = launch {
        throw RuntimeException("Ошибка A") // не отменяет jobB
    }
    val jobB = launch {
        delay(1000)
        println("B завершился успешно")
    }
}

// SupervisorJob в собственном scope
val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
scope.launch { /* сбой здесь не отменяет другие launch в scope */ }

// CoroutineExceptionHandler
val handler = CoroutineExceptionHandler { _, throwable ->
    Log.e("Coroutine", "Необработанная ошибка: $throwable")
}
val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main + handler)
scope.launch {
    throw IOException("network error") // поймает handler
}

// Channel — передача данных между корутинами
val channel = Channel<Int>()

// Producer
launch {
    for (i in 1..5) {
        channel.send(i)
        delay(100)
    }
    channel.close()
}

// Consumer
launch {
    for (value in channel) {
        println("Получено: $value")
    }
}

// produce {} — shortcut для producer-корутины
val numbers = produce<Int> {
    repeat(5) { send(it) }
}
```

**Pitfalls:**
- `CoroutineExceptionHandler` не перехватывает ошибки из `async { }` — они хранятся в `Deferred` до `await()`
- `SupervisorScope` не применяется автоматически к `async` внутри него — исключение всё равно всплывёт при `await()`
- `Channel` без `close()` — consumer будет ждать вечно (`for (x in channel)` не завершится)
- Предпочитай `Flow` для реактивных потоков данных; `Channel` — для императивного producer-consumer

[TODO: Требуется уточнение] — паттерны `ConflatedChannel`, `BufferedChannel`, `select {}` expression — источники не содержат деталей.

**Connections:**
- [[Coroutines]] — базовые концепты: `launch`, `async`, `withContext`, `Dispatchers`
- [[Flow]] — реактивная альтернатива Channel для потоков данных
- [[MVVM-и-MVI]] — `SupervisorJob` типичен для `viewModelScope`-подобных scope
