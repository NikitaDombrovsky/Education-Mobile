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

# Companion object и object declarations

**Concept:**
`object` — одновременно объявление класса и создание его единственного экземпляра (синглтон). `companion object` — синглтон внутри класса, заменяющий `static` из Java. `object expression` — анонимный объект на месте (аналог анонимного класса Java).

**Mechanism:**

| | object declaration | companion object | object expression |
|---|---|---|---|
| Синглтон | да | да | нет (новый при каждом вызове) |
| Имя | есть | опционально | нет |
| Конструктор | нет | нет | нет |
| Доступ к private внешнего класса | нет | **да** | да (если в методе класса) |
| Байткод | статическое поле `INSTANCE` | статическое поле `Companion` | анонимный класс |

**Из Java:** `ClassName.INSTANCE.method()` для object, `ClassName.Companion.method()` для companion (если нет `@JvmStatic`)

**Code Snippet:**
```kotlin
// object declaration — синглтон
object Singleton {
    val name = "App"
    fun doWork() = println("Working")
}
Singleton.doWork() // доступ через имя

// companion object — аналог static
class MyClass {
    private val secret = "hidden"

    companion object Factory {        // имя опционально
        fun create(): MyClass = MyClass()
        const val TAG = "MyClass"     // compile-time константа
    }
}
MyClass.create()       // через имя класса
MyClass.TAG            // константа

// companion object реализует интерфейс
interface JsonParser {
    fun fromJson(json: String): Any
}
class User(val name: String) {
    companion object : JsonParser {
        override fun fromJson(json: String): User = User(json)
    }
}

// @JvmStatic — для Java-совместимости
class Utils {
    companion object {
        @JvmStatic
        fun help() = println("static-like from Java")
    }
}
// Java: Utils.help() — без .Companion

// object expression — анонимный объект
val clickListener = object : View.OnClickListener {
    override fun onClick(v: View?) { println("clicked") }
}

// Без наследования — просто анонимный объект
val point = object {
    val x = 10
    val y = 20
}
println(point.x) // 10

// Изменяет val переменные (в отличие от Java)
var count = 0
val counter = object : Runnable {
    override fun run() { count++ } // OK — не final-ограничение
}
```

**Pitfalls:**
- `companion object` — один на класс; нельзя создать второй
- Инициализируется при **первой загрузке класса** — не ленивый
- `object expression` не является синглтоном — каждый раз новый объект
- Анонимный объект как возвращаемый тип `public`-метода: тип теряется, доступны только члены родительского типа
- `const val` — только примитивы и String в `companion object` или верхнем уровне

**Connections:**
- [[Kotlin-extension-functions]] — расширения для companion object
- [[Kotlin-sealed-classes]] — `object` как подкласс sealed (синглтон-состояние)
- [[Hilt-основы-DI]] — `@Module @InstallIn companion object`
