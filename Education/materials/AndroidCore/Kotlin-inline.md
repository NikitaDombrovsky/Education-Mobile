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

# Inline / crossinline / noinline

**Concept:**
`inline` — компилятор вставляет тело функции и её лямбд прямо в место вызова, устраняя создание анонимных классов для лямбд. Даёт возможность `reified`-параметров и нелокальных `return`.

**Mechanism:**

| Модификатор | Что делает |
|---|---|
| `inline` | Вставляет тело функции + все лямбда-параметры в место вызова |
| `noinline` | Отдельный лямбда-параметр **не** встраивается (можно сохранить в переменную) |
| `crossinline` | Лямбда встраивается, но запрещает **нелокальный** `return` |

**Когда использовать inline:**
- Функция принимает лямбды — устраняет аллокацию анонимного класса
- Нужен `reified`-тип параметра
- Функция маленькая и вызывается часто

**Не использовать inline:**
- Большие функции → раздувание байткода
- Рекурсивные функции (нельзя inline)

**Нелокальный return:**
В обычной лямбде `return` запрещён (выход только через `return@label`). В `inline`-лямбде `return` завершает **вызывающую функцию** — потому что лямбда вставлена в тело вызывающего кода.

**Code Snippet:**
```kotlin
// inline — устраняет создание объекта для лямбды
inline fun <T> measureTime(block: () -> T): T {
    val start = System.currentTimeMillis()
    val result = block()
    println("Time: ${System.currentTimeMillis() - start}ms")
    return result
}

// noinline — лямбда сохраняется (не встраивается)
inline fun foo(
    inlined: () -> Unit,
    noinline notInlined: () -> Unit  // можно передать дальше / сохранить
) {
    val stored = notInlined // OK
    inlined()
    stored()
}

// crossinline — запрет нелокального return
inline fun runInThread(crossinline body: () -> Unit) {
    Thread {
        body() // вызывается в другом контексте
        // без crossinline: нелокальный return из body сломал бы поток
    }.start()
}

// Нелокальный return (только в inline без crossinline)
fun findFirst(list: List<Int>): Int? {
    list.forEach { // forEach — inline
        if (it > 0) return it // return из findFirst, не из лямбды!
    }
    return null
}

// Локальный return с меткой
fun process(list: List<Int>) {
    list.forEach { item ->
        if (item < 0) return@forEach // пропустить элемент
        println(item)
    }
}

// reified — требует inline
inline fun <reified T> List<*>.elementsOf(): List<T> = filterIsInstance<T>()

val strings = listOf(1, "a", 2, "b").elementsOf<String>() // ["a", "b"]
```

**Pitfalls:**
- `inline` не ускоряет большие функции — только маленькие с лямбдами
- Нельзя `inline` рекурсивную функцию
- `reified`-функции недоступны из Java (нет байткод-совместимости)
- `crossinline`-лямбды нельзя использовать в `suspend`-функциях напрямую

**Connections:**
- [[Kotlin-generics]] — reified требует inline
- [[Kotlin-lambdas]] — inline устраняет объекты для лямбд
