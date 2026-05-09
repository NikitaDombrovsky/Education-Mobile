---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Kotlin/Kotlin.md
tags:
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Kotlin — обзор языка

**Concept:**
Kotlin — кроссплатформенный, статически типизированный язык общего назначения с выводом типов. Официальный язык Android-разработки, единственный поддерживаемый язык для Jetpack Compose.

**Mechanism:**
Kotlin полностью совместим с Java и работает поверх JVM. Вывод типов делает синтаксис лаконичнее Java при сохранении строгой типизации. Компилируется в JVM bytecode, JavaScript или нативный код (Kotlin/Native — для iOS и других платформ).

Jetpack Compose требует именно Kotlin, так как активно использует корутины и Kotlin Compiler Plugin — эти возможности недоступны в Java.

**Code Snippet:**
```kotlin
// Вывод типов — явное указание типа необязательно
val name = "Android"          // String выведен автоматически
val count: Int = 42           // явная аннотация типа (опционально)

// Null-safety встроена в систему типов
val nullable: String? = null  // String? — допускает null
val length = nullable?.length // safe call — вернёт null, не NPE

// Функции-расширения
fun String.isPalindrome(): Boolean = this == this.reversed()

// Data class — equals/hashCode/toString/copy генерируются автоматически
data class User(val id: Int, val name: String)

// Корутины — асинхронность без callbacks
// (требует отдельного импорта kotlinx.coroutines)
```

**Pitfalls:**
- `val` — неизменяемая ссылка, но объект по ссылке может быть mutable
- Kotlin/JVM и Kotlin/Native — разные рантаймы, не весь код переносим между ними
- Kotlin компилятор плагины (kapt/ksp) могут увеличивать время сборки

**Connections:**
- [[Coroutines]] — корутины как встроенный механизм асинхронности Kotlin
- [[Hilt-основы-DI]] — аннотации Kotlin активно используются в DI-фреймворках
- [[MVVM-и-MVI]] — архитектурные паттерны строятся на возможностях Kotlin
