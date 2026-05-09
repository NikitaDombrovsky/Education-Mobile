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

# Null safety: `?.`, `!!`, scope functions

**Concept:**
Kotlin разделяет типы на `String` (не-null) и `String?` (nullable). Проверки на null — на этапе компиляции, без накладных расходов в рантайме. Smart Cast: после `!= null`-проверки компилятор автоматически трактует переменную как не-null.

**Mechanism:**

**Операторы:**
| Оператор | Поведение |
|---|---|
| `?.` | Безопасный вызов: возвращает `null` если объект `null` |
| `?:` | Elvis: значение по умолчанию если слева `null` |
| `!!` | NPE если `null` — принудительное утверждение |
| `as?` | Безопасный каст: `null` вместо ClassCastException |

**Scope functions:**
| Функция | Ресивер | Возвращает | Паттерн |
|---|---|---|---|
| `let` | `it` | результат лямбды | `nullable?.let { }` — только если не null |
| `apply` | `this` | сам объект | конфигурация Builder-стиль |
| `run` | `this` | результат лямбды | инициализация + вычисление |
| `also` | `it` | сам объект | логирование, side-effects без прерывания цепочки |
| `with` | `this` (аргумент) | результат лямбды | группировка вызовов без `?.` |

**Code Snippet:**
```kotlin
// Операторы null safety
val name: String? = getName()
val length = name?.length          // Int? — null если name == null
val len = name?.length ?: 0        // Int — 0 если null
val upper = name ?: return         // ранний выход из функции
val bang = name!!.length           // NPE если null — избегать!

// Safe cast
val person = obj as? Person ?: return false // в equals()

// Smart Cast
if (name != null) {
    println(name.length) // Smart Cast: name — String (не String?)
}

// let — выполнение только если не null
email?.let { sendEmailTo(it) }

// apply — конфигурация объекта
val button = Button(context).apply {
    text = "Click me"
    isEnabled = true
    setOnClickListener { /* ... */ }
} // возвращает Button

// run — инициализация + результат
val result = StringBuilder().run {
    append("Hello ")
    append("World")
    toString() // возвращается результат
}

// also — side-effect без нарушения цепочки
val user = fetchUser()
    .also { log("Fetched: $it") }
    .also { analytics.track(it) }

// with — группировка без ?. / повторения имени
with(sharedPreferences.edit()) {
    putString("key", "value")
    putBoolean("flag", true)
    apply()
}

// lateinit — ненулевой var без немедленной инициализации
lateinit var binding: ActivityMainBinding

override fun onCreate(...) {
    binding = ActivityMainBinding.inflate(layoutInflater)
}

// Проверка на инициализацию
if (::binding.isInitialized) { /* ... */ }

// Платформенные типы (из Java) — String! — работай осторожно
val javaStr: String = JavaClass.getString() // может быть null в рантайме!
```

**Pitfalls:**
- `!!` — антипаттерн; используй только когда 100% уверен, что не null (например, сразу после инициализации)
- `lateinit` только для `var`, только reference types (не `Int`, `Boolean`)
- `let` и `run` — схожи: оба возвращают результат лямбды; разница в `it` vs `this`
- `apply` и `also` — схожи: оба возвращают ресивер; разница в `this` vs `it`
- Платформенные типы (`String!`) из Java не проверяются компилятором

**Connections:**
- [[Kotlin-delegation]] — `by lazy` — отложенная инициализация
- [[Kotlin-extension-functions]] — scope functions — это extension functions в stdlib
- [[Kotlin-sealed-classes]] — sealed + nullable в `when`
