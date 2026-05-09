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

# Extension functions и properties

**Concept:**
Extension functions — добавление новых методов к существующим классам без наследования. Компилируются в статические методы; объект-получатель передаётся первым аргументом.

**Mechanism:**
- Расширение НЕ имеет доступа к `private`/`protected` членам класса
- Диспетчеризация **статическая** — по типу переменной на этапе компиляции, а не по типу объекта в рантайме → переопределить нельзя
- При конфликте с методом класса (одинаковая сигнатура) — **всегда побеждает метод класса**
- Extension property не может иметь backing field — только вычисляемое значение через `get`/`set`
- Скомпилированный Java-класс: `FileNameKt.functionName(receiver, args...)`

**Code Snippet:**
```kotlin
// Extension function
fun String.lastChar(): Char = this[this.length - 1]
// или: this не обязателен
fun String.lastChar(): Char = get(length - 1)

println("Kotlin".lastChar()) // n

// Extension property (нет backing field — только get/set)
val String.numVowels: Int
    get() = count { it.lowercaseChar() in "aeiou" }

// Расширение для nullable
fun String?.isNullOrBlankExt(): Boolean = this == null || this.isBlank()

// infix — вызов без точки и скобок
infix fun Int.times(str: String) = str.repeat(this)
val result = 3 times "Kotlin " // "Kotlin Kotlin Kotlin "

// Статическая диспетчеризация — ловушка
open class View
class Button : View()

fun View.showKind() = println("View")
fun Button.showKind() = println("Button")

val v: View = Button()
v.showKind() // "View" — по статическому типу View, не Button!

// Расширение для companion object (аналог статики)
class MyClass {
    companion object
}
fun MyClass.Companion.create(): MyClass = MyClass()
MyClass.create() // вызов как статический
```

**Pitfalls:**
- Нет доступа к `private`/`protected` → расширения не нарушают инкапсуляцию
- Статическая диспетчеризация — расширения **не полиморфны**, не переопределяются
- Метод класса всегда побеждает расширение с той же сигнатурой
- Нужно импортировать расширение в другом файле — не глобальный доступ

**Connections:**
- [[Kotlin-inline]] — inline extension functions без накладных расходов
- [[Kotlin-scope-functions]] — `let`, `run`, `also`, `apply`, `with` — примеры расширений из stdlib
