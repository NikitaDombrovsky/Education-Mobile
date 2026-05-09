---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Compose Performance: stable/unstable типы, `@Stable`, `@Immutable`

**Concept:**
Compose пропускает рекомпозицию composable-функций если их аргументы не изменились (Skipping). Это работает только для **стабильных** типов. `@Stable` / `@Immutable` — явное указание компилятору о стабильности.

**Mechanism:**

**Стабильный тип** — Compose может определить изменения без перепроверки:
- Все примитивы и String
- `data class` с `val` полями стабильных типов
- `@Immutable` классы
- `@Stable` мутабельные типы, уведомляющие об изменениях

**Нестабильный тип** — Compose не может гарантировать неизменность:
- Классы с `var` полями
- `List`, `Map`, `Set` — интерфейсы, реализация может быть мутабельной
- Лямбды — нет реализации `equals`, сравниваются по инстансу
- Классы из внешних библиотек без аннотаций

**Strong Skipping Mode (Kotlin 2.0 / Compose 1.5.4+):**
- По умолчанию включён
- Пропускает рекомпозицию если **ссылка** не изменилась, даже для нестабильных типов
- Уменьшает необходимость в `@Stable`/`@Immutable`

**Code Snippet:**
```kotlin
// Стабильный тип — автоматически (data class + val)
data class UserProfile(val name: String, val age: Int) // стабильный

// @Immutable — явное обещание: данные не изменятся после создания
@Immutable
data class ImmutableList<T>(val items: List<T>) // обёртка для List

// @Stable — мутабельный тип, но уведомляет об изменениях
@Stable
class ThemeColors(initialPrimary: Color) {
    var primary by mutableStateOf(initialPrimary) // Compose узнает об изменении
}

// Проблема: List — нестабильный тип без Strong Skipping
@Composable
fun UserList(users: List<User>) { // unstable! → рекомпозиция всегда
    // ...
}

// Решение 1: обёртка @Immutable
@Immutable
data class UserListWrapper(val users: List<User>)

@Composable
fun UserList(users: UserListWrapper) { // stable → skipping работает
    // ...
}

// Решение 2 (Kotlin 2.0+): ImmutableList из kotlinx-collections
implementation("org.jetbrains.kotlinx:kotlinx-collections-immutable:0.3.x")

@Composable
fun UserList(users: ImmutableList<User>) { // stable
    // ...
}

// remember для дорогих вычислений
@Composable
fun SortedList(items: List<String>) {
    val sortedItems = remember(items) {
        items.sortedBy { it } // пересчитывается только при изменении items
    }
    LazyColumn {
        items(sortedItems, key = { it }) { item ->
            Text(item)
        }
    }
}

// derivedStateOf — вычисляемое состояние
@Composable
fun ScrollToTopButton(listState: LazyListState) {
    val showButton by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 0 }
        // рекомпозиция только при переходе 0 → 1 или обратно
        // не при каждом скролле
    }
    if (showButton) { /* кнопка */ }
}

// Лямбды — проблема нестабильности
@Composable
fun Button(onClick: () -> Unit) { // onClick нестабилен!
    // Решение: remember { lambda } или используй Strong Skipping Mode
}

class ViewModel {
    // Стабильная лямбда через remember в Composable
    val onClick: () -> Unit = { /* ... */ } // в ViewModel OK — не пересоздаётся
}
```

**Инструменты диагностики:**
- **Compose Compiler Reports** — `./gradlew assembleDebug -PcomposeCompilerReports=true` → видно какие классы нестабильны
- **Layout Inspector** в Android Studio → Recomposition counts

**Pitfalls:**
- `List<T>` без обёртки/ImmutableList → функция не может быть пропущена (нестабильна)
- Лямбды создаются заново при каждой рекомпозиции → параметры функции нестабильны
- `@Immutable` — это обещание компилятору; если данные изменятся → баги рекомпозиции
- `derivedStateOf` обязательно в `remember { }` — иначе пересоздаётся на каждой рекомпозиции

**Connections:**
- [[Compose-Internals]] — три фазы, механизм skipping
- [[Kotlin-data-value-classes]] — data class — стабильный тип
