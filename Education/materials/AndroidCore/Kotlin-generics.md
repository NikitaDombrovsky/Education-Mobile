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

# Generics: variance (in/out), reified

**Concept:**
Generics — параметризованные классы и функции. Вариантность описывает, как соотносятся `List<String>` и `List<Any>`. В рантайме JVM параметры типа стираются (type erasure); `reified` сохраняет тип через `inline`.

**Mechanism:**

**Вариантность:**
| Модификатор | Название | Правило | Аналог Java |
|---|---|---|---|
| нет (default) | инвариантность | ни подтип, ни супертип | нет аналога |
| `out T` | ковариантность | `Producer<A>` → подтип `Producer<B>` если A:B | `? extends T` |
| `in T` | контравариантность | `Consumer<B>` → подтип `Consumer<A>` если A:B | `? super T` |

- `out` — только **исходящие** позиции (return type) → «производитель», только читаем
- `in` — только **входящие** позиции (параметр функции) → «потребитель», только пишем
- Declaration-site: модификатор в объявлении класса — не нужно повторять при каждом использовании
- Use-site (проекция типа): для инвариантного класса указываем вариантность у конкретной переменной

**reified:**
- JVM стирает дженерики → `List<String>` и `List<Int>` — один тип в рантайме
- `reified` + `inline` → компилятор подставляет конкретный тип в место вызова
- Только в `inline`-функциях

**Code Snippet:**
```kotlin
// Базовый синтаксис
class Box<T>(val item: T)
fun <T : Number> sum(list: List<T>): Double = list.sumOf { it.toDouble() }

// out — ковариантность (только читаем T)
interface Producer<out T> {
    fun produce(): T
}
val strings: Producer<String> = object : Producer<String> {
    override fun produce() = "hello"
}
val any: Producer<Any> = strings // OK: Producer<String> → подтип Producer<Any>

// in — контравариантность (только записываем T)
interface Consumer<in T> {
    fun consume(item: T)
}
val anyConsumer: Consumer<Any> = object : Consumer<Any> {
    override fun consume(item: Any) { println(item) }
}
val stringConsumer: Consumer<String> = anyConsumer // OK

// Use-site variance (проекция)
fun copy(source: MutableList<out Any>, dest: MutableList<Any>) {
    dest.addAll(source) // source — только читаем
}

// Star projection — тип неизвестен
fun printFirst(list: List<*>) = println(list.firstOrNull())

// reified — сохранение типа в рантайме
inline fun <reified T> List<*>.filterIsInstanceOf(): List<T> =
    filterIsInstance<T>() // T::class доступен благодаря reified

inline fun <reified T : Any> createInstance(): T =
    T::class.java.getDeclaredConstructor().newInstance()

// Применение в Android: ViewModel factory
inline fun <reified VM : ViewModel> Fragment.viewModels() = ...
```

**Pitfalls:**
- `MutableList<String>` НЕ является подтипом `MutableList<Any>` (инвариантность) — можно сломать тип
- `List<String>` — подтип `List<Any>` т.к. `List` объявлен `out T`
- `reified` работает только с `inline` — нельзя передать как параметр функции без inline
- Star projection `*` ≠ `Any` — нельзя добавлять элементы в `MutableList<*>`

**Connections:**
- [[Kotlin-inline]] — reified требует inline
- [[Kotlin-sealed-classes]] — sealed + generics в Result<T>
