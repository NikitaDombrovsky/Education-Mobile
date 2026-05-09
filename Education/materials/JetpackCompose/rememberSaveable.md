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

# rememberSaveable

**Concept:**
Версия `remember`, которая сохраняет состояние не только между рекомпозициями, но и при **пересоздании Activity** (поворот экрана, смена конфигурации) и **смерти процесса**. Аналог `onSaveInstanceState` из View System.

**Mechanism:**
Данные сохраняются в `Bundle` — стандартный механизм Android для хранения состояния UI. Работает автоматически с типами, которые Bundle поддерживает нативно. Для кастомных типов нужен **Saver**.

**Сравнение с remember:**

| | `remember` | `rememberSaveable` |
|---|---|---|
| Рекомпозиция | ✅ | ✅ |
| Поворот экрана | ❌ теряется | ✅ сохраняется |
| Смерть процесса | ❌ теряется | ✅ сохраняется |
| Хранилище | Slot Table | Bundle |
| Кастомные типы | любые | нужен Saver / Parcelable |

**Code Snippet:**
```kotlin
// Примитивы и строки — работают сразу
@Composable
fun SearchBar() {
    var query by rememberSaveable { mutableStateOf("") }

    TextField(
        value = query,
        onValueChange = { query = it },
        placeholder = { Text("Поиск...") }
    )
}

// Кастомный тип через Saver
data class Filter(val category: String, val minPrice: Int)

val FilterSaver = run {
    val categoryKey = "category"
    val priceKey = "minPrice"
    mapSaver(
        save = { mapOf(categoryKey to it.category, priceKey to it.minPrice) },
        restore = { Filter(it[categoryKey] as String, it[priceKey] as Int) }
    )
}

@Composable
fun FilterScreen() {
    var filter by rememberSaveable(stateSaver = FilterSaver) {
        mutableStateOf(Filter("Все", 0))
    }
}

// Parcelable — работает без Saver
@Parcelize
data class User(val id: Int, val name: String) : Parcelable

@Composable
fun UserScreen() {
    var user by rememberSaveable { mutableStateOf(User(1, "Никита")) }
}
```

**Pitfalls:**
- Bundle имеет **ограничение по размеру** (~1 МБ на весь процесс) — не сохраняй большие списки или бинарные данные
- Для больших данных используй `ViewModel` — она переживает смену конфигурации без Bundle
- `rememberLazyListState()` использует `rememberSaveable` под капотом — позиция прокрутки сохраняется бесплатно

**Connections:**
- [[remember-mutableStateOf]] — базовая версия без сохранения в Bundle
- [[ViewModel-в-Compose]] — альтернатива для больших объёмов данных
