---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Jetpack compose
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# @Composable-функция

**Concept:**
Базовый строительный блок UI в Jetpack Compose. Функция с аннотацией `@Composable` описывает фрагмент интерфейса — вместо создания объектов и вызова методов (`setText`, `setVisibility`) вы вызываете другие Composable-функции, выстраивая дерево компонентов. UI — это функция от состояния: `UI = f(state)`.

**Mechanism:**
Аннотация `@Composable` меняет тип функции на уровне компилятора: добавляется скрытый параметр `Composer`, через который фреймворк управляет деревом UI и Slot Table (памятью между вызовами). Функция всегда возвращает `Unit` — она не строит объект, а *описывает* экран. Вызов возможен только из другой Composable-функции.

Порядок параметров по Compose API Guidelines:
1. Обязательные параметры
2. `modifier: Modifier = Modifier`
3. Опциональные параметры
4. `content: @Composable () -> Unit` (trailing lambda)

**Code Snippet:**
```kotlin
// Минимальная Composable-функция
@Composable
fun Greeting(name: String) {
    Text(text = "Привет, $name!")
}

// С Modifier и опциональными параметрами
@Composable
fun UserCard(
    name: String,               // 1. обязательный
    modifier: Modifier = Modifier, // 2. modifier
    textColor: Color = Color.Black, // 3. опциональный
) {
    Text(text = name, color = textColor, modifier = modifier)
}

// С content-лямбдой
@Composable
fun Section(
    title: String,
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit,  // 4. trailing lambda
) {
    Column(modifier) {
        Text(title)
        content()
    }
}
```

**Pitfalls:**
- Имя функции — **PascalCase** (не camelCase): она визуальная сущность, а не действие
- Вызов только из `@Composable`-контекста — вызов из обычной функции → ошибка компиляции
- Функция вызывается на UI-потоке, до 120 раз/сек → **никаких тяжёлых вычислений** внутри
- Должна быть **идемпотентной**: одинаковые входные аргументы → идентичный результат
- **Никаких побочных эффектов** напрямую: для работы с внешним миром — `LaunchedEffect`, `SideEffect`, `DisposableEffect`

**Connections:**
- [[Рекомпозиция]] — когда и как фреймворк повторно вызывает функцию
- [[State-Hoisting]] — паттерн выноса состояния в параметры
- [[Modifier]] — цепочка трансформаций для декорирования компонента
- [[Side-Effects-API]] — `LaunchedEffect`, `DisposableEffect`, `SideEffect`
