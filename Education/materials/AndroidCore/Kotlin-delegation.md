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

# Делегирование: `by`, `Delegates.observable`, `lazy`

**Concept:**
Ключевое слово `by` в Kotlin реализует два паттерна: **делегирование интерфейсов** (класс передаёт реализацию другому объекту) и **делегирование свойств** (логика get/set передаётся делегату). Composit вместо наследования.

**Mechanism:**

**Делегирование интерфейсов:**
- `class MyClass(delegate: MyInterface) : MyInterface by delegate`
- Компилятор генерирует все методы интерфейса, вызывающие делегат
- Можно переопределить только нужные методы
- Работает с `final`-классами — альтернатива наследованию

**Делегирование свойств:**
- `val/var prop: Type by delegate`
- Компилятор создаёт скрытое вспомогательное поле с экземпляром делегата
- Обращение к свойству → вызов `delegate.getValue(thisRef, KProperty)` / `setValue`

**Стандартные делегаты:**
| Делегат | Описание |
|---|---|
| `lazy { }` | Вычисляется один раз при первом обращении, только `val`, потокобезопасен |
| `Delegates.observable` | Вызывает лямбду **после** каждого изменения |
| `Delegates.vetoable` | Вызывает лямбду **перед** изменением; `false` → отмена |
| `by map` | Хранилище значений в `Map`; имя свойства = ключ |

**Code Snippet:**
```kotlin
// Делегирование интерфейса
interface Printer { fun print() }
class RealPrinter : Printer { override fun print() = println("printing") }

class SmartPrinter(private val printer: Printer) : Printer by printer {
    // Все методы Printer делегируются printer
    // Можно переопределить отдельные:
    override fun print() { println("before"); printer.print() }
}

// lazy — инициализация при первом обращении
val viewModel: MyViewModel by lazy {
    ViewModelProvider(this)[MyViewModel::class.java]
}

// Delegates.observable — реакция на изменение
var name: String by Delegates.observable("initial") { prop, old, new ->
    println("$old → $new")
}
name = "Kotlin" // initial → Kotlin

// Delegates.vetoable — условное изменение
var age: Int by Delegates.vetoable(0) { _, _, new ->
    new >= 0 // false = значение не изменится
}
age = -1 // отклонено — age остается 0

// by Map — динамические свойства
class Config(private val map: Map<String, Any?>) {
    val host: String by map
    val port: Int by map
}
val config = Config(mapOf("host" to "localhost", "port" to 8080))

// Собственный делегат
class NotNullDelegate<T> : ReadWriteProperty<Any?, T> {
    private var value: T? = null
    override fun getValue(thisRef: Any?, property: KProperty<*>): T =
        value ?: error("Property ${property.name} not initialized")
    override fun setValue(thisRef: Any?, property: KProperty<*>, value: T) {
        this.value = value
    }
}
```

**Pitfalls:**
- `lazy` по умолчанию `LazyThreadSafetyMode.SYNCHRONIZED` — может быть лишним для однопоточных случаев, используй `lazy(LazyThreadSafetyMode.NONE)`
- `observable` вызывается **после** изменения — нельзя отменить
- Делегирование интерфейса: делегат передаётся в конструктор, его нельзя заменить позже
- `by map` работает через рефлексию по имени свойства — чувствителен к опечаткам в ключах

**Connections:**
- [[Kotlin-extension-functions]] — делегаты часто реализуются как extension
- [[ViewModel-в-Compose]] — `by viewModels()` — делегат для ViewModel
- [[DataStore]] — `by dataStore` — делегат для DataStore
