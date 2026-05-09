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

# Compose Internals: Slot Table, фазы (Composition / Layout / Draw)

**Concept:**
Compose работает в три фазы: Composition → Layout → Draw. Каждая фаза независима — изменение, затрагивающее только Draw, не вызывает повторный Layout. Slot Table хранит дерево UI. Smart Recomposition пропускает функции с неизменёнными аргументами.

**Mechanism:**

**Три фазы:**
| Фаза | Что делает | Оптимизация |
|---|---|---|
| **Composition** | Строит дерево composable-функций, определяет структуру | Skipping: пропускает функции с теми же аргументами |
| **Layout** | Измеряет элементы (Measure) и расставляет (Placement) | Один проход — нет проблем при вложенности |
| **Draw** | Отрисовывает на Canvas | Пропускает Composition + Layout если меняется только визуал |

**Slot Table:**
- Структура данных для хранения состояния дерева UI
- Компилятор добавляет `Composer` в каждую composable-функцию
- Composer управляет Slot Table: добавляет/удаляет/обновляет слоты
- Позиционная мемоизация: результаты функций кэшируются по позиции в дереве

**Recomposition:**
- Триггер: изменение `State<T>`, которое читает composable
- Планировщик объединяет несколько изменений в один кадр
- **Smart Recomposition**: аргументы не изменились → функция пропускается (`SkipToGroup`)

**Code Snippet:**
```kotlin
// State — триггер рекомпозиции
var count by remember { mutableStateOf(0) }
// При изменении count → рекомпозиция только функций, читающих count

// Позиционная мемоизация — remember привязан к позиции в дереве
@Composable
fun Counter(startFrom: Int) {
    var count by remember { mutableStateOf(startFrom) }
    // remember кэширует по позиции И по ключу
}

// Чтение State только в фазе Draw — пропускает Composition + Layout
@Composable
fun AnimatedBox(offset: State<Float>) {
    Box(
        Modifier
            // BAD: читаем State в Composition → рекомпозиция при каждом кадре
            // .offset(x = offset.value.dp)

            // GOOD: читаем State в Layout-фазе → только Layout + Draw
            .offset { IntOffset(x = offset.value.toInt(), y = 0) }
    )
}

// Оптимизация через лямбда-модификаторы
@Composable
fun AnimatedCircle(color: State<Color>, scale: State<Float>) {
    Canvas(
        Modifier
            .graphicsLayer {
                scaleX = scale.value  // читается в Draw — не тригерит Composition
                scaleY = scale.value
            }
            .drawBehind {
                drawCircle(color.value) // читается в Draw
            }
    ) {}
}

// derivedStateOf — вычисляемое состояние без лишних рекомпозиций
val isScrolled by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
// рекомпозиция только когда isScrolled меняет значение,
// а не при каждом скролле

// key() — явный ключ для позиционной мемоизации
LazyColumn {
    items(users, key = { it.id }) { user ->
        // key = user.id → remember корректно работает при перемещении элементов
        UserItem(user)
    }
}
```

**Схема оптимизации:**
```
Изменение State
    ↓
Только цвет/alpha?  → пропускает Composition + Layout → только Draw
Только позиция?     → пропускает Composition        → Layout + Draw  
Структура/текст?    → Composition + Layout + Draw (все три)
```

**Pitfalls:**
- Чтение `State` в теле composable-функции → рекомпозиция этой функции при каждом изменении
- Анимации: `Modifier.offset { }` вместо `Modifier.offset(x = value.dp)` — избегает лишней рекомпозиции
- `remember` без `key` → может вернуть старое значение при перестановке элементов списка
- `derivedStateOf` — оборачивай в `remember { }`, иначе создаётся заново при каждой рекомпозиции

**Connections:**
- [[Compose-Performance]] — стабильные типы и @Stable/@Immutable
- [[Kotlin-lambdas]] — лямбда-модификаторы как оптимизация
