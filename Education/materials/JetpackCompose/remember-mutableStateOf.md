---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# remember и mutableStateOf

**Concept:**
`mutableStateOf` создаёт реактивную обёртку над значением — Compose подписывается на неё при чтении и запускает рекомпозицию при изменении. `remember` даёт функции «память» между вызовами: объект создаётся один раз и переиспользуется при рекомпозиции. Без `remember` переменная сбрасывается при каждом перевызове.

**Mechanism:**
Данные хранятся в **Slot Table** — оптимизированной структуре внутри `Composer`. При компиляции плагин Compose добавляет скрытый параметр `Composer` в каждую функцию — через него и происходит доступ к Slot Table.

**State\<T\> vs MutableState\<T\>:**

| Тип | Доступ | Аналогия в Kotlin |
|---|---|---|
| `State<T>` | только чтение (`val value`) | `List<T>` |
| `MutableState<T>` | чтение и запись (`var value`) | `MutableList<T>` |

Наружу всегда отдавай `State<T>` — это запрещает внешнему коду менять состояние напрямую.

**Code Snippet:**
```kotlin
// Способ 1: через .value
@Composable
fun Counter() {
    val count: MutableState<Int> = remember { mutableStateOf(0) }

    Text(text = "Счёт: ${count.value}")
    Button(onClick = { count.value++ }) { Text("+") }
}

// Способ 2: делегат by (рекомендуется — синтаксис чище)
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    // count читается как Int, запись через = вызывает setValue()

    Text(text = "Счёт: $count")
    Button(onClick = { count++ }) { Text("+") }
}

// Инкапсуляция: наружу только State<T>
class MyViewModel : ViewModel() {
    private val _count = mutableStateOf(0)
    val count: State<Int> = _count  // только чтение снаружи

    fun increment() { _count.value++ }
}

// remember с ключом: пересоздаёт объект при изменении ключа
val items = remember(userId) { loadItemsFor(userId) }
```

**Pitfalls:**
- `remember` без `rememberSaveable` — состояние **теряется** при повороте экрана или пересоздании Activity
- Делегат `by` требует импорта: `import androidx.compose.runtime.getValue` и `setValue`
- `remember(key)` — пересоздаёт запомненный объект при изменении `key`. Используй когда вычисление зависит от входных параметров
- `mutableStateOf` внутри `ViewModel` без `remember` — допустимо, т.к. ViewModel сама переживает смену конфигурации

**Connections:**
- [[Рекомпозиция]] — mutableStateOf является триггером рекомпозиции
- [[rememberSaveable]] — сохранение состояния через смену конфигурации
- [[State-Hoisting]] — паттерн выноса состояния наружу
