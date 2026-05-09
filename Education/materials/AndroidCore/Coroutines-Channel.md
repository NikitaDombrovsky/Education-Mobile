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

# Channel — горячий поток данных

**Concept:**
Channel — примитив взаимодействия между корутинами. Как `BlockingQueue`, но вместо блокировки потока — приостановка корутины. «Горячий»: работает независимо от подписчиков. Каждый элемент получает **ровно один** потребитель.

**Mechanism:**
- `Channel<T>` реализует `SendChannel<T>` + `ReceiveChannel<T>` — разделение ролей
- `send(value)` — suspend: ждёт, пока не освободится место в буфере
- `receive()` — suspend: ждёт появления данных
- `close()` — закрывает канал; `for`-цикл завершается после вычитки остатков

**Типы каналов по `capacity`:**
| Тип | Capacity | Поведение |
|---|---|---|
| Rendezvous (default) | 0 | Отправитель ждёт получателя (рандеву) |
| Buffered | N | `send` блокирует только при заполнении буфера |
| Unlimited | `UNLIMITED` | `send` никогда не приостанавливается |
| Conflated | `CONFLATED` | Буфер=1; новое значение заменяет предыдущее |

**Channel vs Flow:**
| | Channel | Flow |
|---|---|---|
| Температура | Горячий | Холодный |
| Получателей | Один элемент → один получатель | Один элемент → все коллекторы |
| Операторы | Ограниченные | Богатые (map, filter, ...) |
| Использование | Связь между корутинами | Реактивные потоки данных |

**Code Snippet:**
```kotlin
// Базовый канал
val channel = Channel<Int>()

// Производитель
launch {
    for (i in 1..5) {
        channel.send(i)
    }
    channel.close()
}

// Потребитель
launch {
    for (value in channel) { // автоматически завершится при close()
        println(value)
    }
}

// produce — удобный построитель
fun CoroutineScope.numbers(): ReceiveChannel<Int> = produce {
    for (i in 1..5) send(i)
}

// Fan-out: один producer → несколько workers
val jobs = produce { repeat(10) { send(it) } }
repeat(3) { workerId ->
    launch {
        for (job in jobs) {
            println("Worker $workerId: $job")
        }
    }
}

// Fan-in: несколько producers → один channel
val merged = Channel<String>()
launch { merged.send("from coroutine 1") }
launch { merged.send("from coroutine 2") }

// trySend / tryReceive — неблокирующие
val result = channel.trySend(42) // ChannelResult
if (result.isSuccess) println("sent")

// Conflated — только последнее значение
val conflated = Channel<Int>(Channel.CONFLATED)
conflated.send(1) // заменяется
conflated.send(2) // заменяется
conflated.send(3) // будет получено
println(conflated.receive()) // 3
```

**Pitfalls:**
- Не закрытый канал → утечка корутин (всегда `close()` или используй `produce`)
- Fan-out: балансировка нагрузки честная, но порядок не гарантирован
- `Channel.CONFLATED` — потеря данных при быстром producer и медленном consumer
- Channel — низкоуровневый; для UI-событий предпочитай `SharedFlow`

**Connections:**
- [[Flow]] — холодный поток, богатые операторы
- [[Coroutines-StateFlow-SharedFlow]] — горячие потоки на базе Channel
- [[Coroutines-продвинутые]] — основы корутин
