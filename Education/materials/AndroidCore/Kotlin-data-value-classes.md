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

# Data classes и value classes

**Concept:**
`data class` — класс для хранения данных: компилятор автоматически генерирует `equals`, `hashCode`, `toString`, `copy` и `componentN`. `value class` — типизированная обёртка над одним значением без накладных расходов в рантайме (объект «стирается» до базового типа).

**Mechanism:**

**Data class:**
- Требования: минимум один параметр в конструкторе, все параметры — `val`/`var`; нельзя быть `abstract`, `open`, `sealed`, `inner`
- Автогенерация для **свойств из конструктора** (свойства в теле класса — игнорируются)
  - `equals()` / `hashCode()` — структурное равенство
  - `toString()` — `Person(name=Ivan, age=30)`
  - `copy()` — новый объект с изменением части полей
  - `component1()`, `component2()`, … — основа destructuring

**Value class:**
- Аннотация `@JvmInline` обязательна для JVM
- Строго **одно** `val`-свойство в конструкторе
- В байткоде экземпляр заменяется на примитив/базовый тип — zero-cost абстракция
- Нельзя: `open`, наследоваться от класса, иметь backing fields в теле, переопределять `equals`/`hashCode`
- Можно: реализовывать интерфейсы

**Code Snippet:**
```kotlin
// data class
data class Person(val name: String, val age: Int) {
    val description: String get() = "$name, $age лет" // не попадает в equals/copy
}

val p1 = Person("Ivan", 30)
val p2 = p1.copy(age = 31)        // Person(name=Ivan, age=31)
println(p1 == p2)                  // false — структурное сравнение

// Destructuring
val (name, age) = p1               // → component1(), component2()
for ((key, value) in map) { ... }  // работает с Map.Entry

// value class
@JvmInline
value class Kilometers(val distance: Double)

@JvmInline
value class UserId(val id: String)

fun fetchUser(id: UserId) { ... }  // нельзя перепутать с простой String
// В рантайме UserId "стирается" до String — нет аллокации объекта
```

**Pitfalls:**
- Свойства в **теле** data class не попадают в `equals`, `hashCode`, `copy` — только конструкторные
- `copy()` — поверхностное копирование: вложенные объекты не клонируются
- `value class` боксируется (создаётся объект) при nullable (`UserId?`) или использовании как generic
- Не путать `==` (структурное, через `equals`) и `===` (ссылочное)

**Connections:**
- [[Kotlin-sealed-classes]] — data class часто подкласс sealed
- [[Kotlin-null-safety]] — nullable value class → boxing
