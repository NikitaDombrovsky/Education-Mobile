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

# Лямбды, higher-order functions, функциональные типы

**Concept:**
Лямбда — анонимный функциональный литерал, передаваемый как значение. Функциональный тип описывает сигнатуру: `(Int, String) -> Unit`. Higher-order function принимает/возвращает функции. В байткоде лямбды → `FunctionN`-интерфейсы.

**Mechanism:**
- Последнее выражение в теле лямбды = возвращаемое значение
- Единственный параметр без объявления → неявное имя `it`
- Trailing lambda: если лямбда последний аргумент → за скобки `foo { }`
- Лямбды — замыкания (closure): захватывают и **могут изменять** переменные из внешнего scope (в отличие от Java)
- **Lambda с ресивером**: `Type.() -> Unit` — `this` внутри = объект-получатель (основа DSL, `apply`, `with`)
- **SAM-конверсия**: лямбда → Java-интерфейс с одним методом (только Java-интерфейсы, не Kotlin)

**Функциональные типы:**
| Тип | Описание |
|---|---|
| `() -> Unit` | Без параметров, ничего не возвращает |
| `(Int) -> String` | Int → String |
| `(Int) -> Int?` | Может вернуть null |
| `((Int) -> Int)?` | Сама функция может быть null |
| `String.() -> Unit` | Lambda с ресивером (String — `this`) |

**Code Snippet:**
```kotlin
// Функциональный тип как переменная
val square: (Int) -> Int = { x -> x * x }
val greet: (String) -> Unit = { println("Hello, $it") } // неявный it

// Higher-order function
fun transform(list: List<Int>, op: (Int) -> Int): List<Int> = list.map(op)
transform(listOf(1, 2, 3)) { it * 2 } // trailing lambda

// Ссылка на функцию (member reference)
fun double(x: Int) = x * 2
val f: (Int) -> Int = ::double
listOf(1, 2, 3).map(::double)

// Лямбда изменяет внешнюю переменную (closure)
var count = 0
listOf(1, 2, 3).forEach { count += it }
println(count) // 6

// Lambda с ресивером — основа DSL
fun buildString(block: StringBuilder.() -> Unit): String =
    StringBuilder().apply(block).toString()

val s = buildString {
    append("Hello ")  // this = StringBuilder
    append("World")
}

// apply — лямбда с ресивером, возвращает объект
val dialog = AlertDialog.Builder(context).apply {
    setTitle("Title")
    setMessage("Message")
    setPositiveButton("OK") { _, _ -> }
}.create()

// SAM-конверсия (Java-интерфейс)
button.setOnClickListener { v -> println("clicked") }
// эквивалентно: button.setOnClickListener(object : View.OnClickListener { ... })

// Nullable функциональный параметр — вызов через invoke
fun callIfNotNull(action: (() -> Unit)?) {
    action?.invoke()
}

// Значение по умолчанию для функционального параметра
fun <T> List<T>.joinToStringKt(
    separator: String = ", ",
    transform: (T) -> String = { it.toString() }
): String = joinToString(separator) { transform(it) }
```

**Pitfalls:**
- Каждая лямбда → объект `FunctionN` в байткоде → используй `inline` для функций с лямбда-параметрами в hot path
- `it` — неявное имя работает только при **одном** параметре
- SAM-конверсия не работает с Kotlin-интерфейсами (только Java); для Kotlin — `fun interface`
- В SAM-лямбде нет `this` на объект интерфейса — если нужен, используй `object : Interface { ... }`
- Лямбда с ресивером (`this`) vs обычная лямбда (`it`) — не путать при вложенных вызовах

**Connections:**
- [[Kotlin-inline]] — inline устраняет FunctionN-объекты для лямбд
- [[Kotlin-null-safety]] — `?.let { }` — лямбда + null safety
- [[Kotlin-extension-functions]] — scope functions = extension + lambda with receiver
