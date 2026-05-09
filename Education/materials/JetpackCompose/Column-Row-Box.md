---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Продвинутый UI (+Compose)
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Column, Row, Box

**Concept:**
Три базовых layout-контейнера Jetpack Compose, которые покрывают ~95% потребностей при построении интерфейса. Все три работают по принципу **однопроходного измерения** (single-pass measurement) — каждый элемент измеряется строго один раз.

**Mechanism:**

| Контейнер | Ориентация | Аналог в View | Особенность |
|---|---|---|---|
| `Column` | Вертикальная | `LinearLayout (vertical)` | Элементы сверху вниз |
| `Row` | Горизонтальная | `LinearLayout (horizontal)` | Элементы слева направо |
| `Box` | Наслоение (Z-axis) | `FrameLayout` | Каждый следующий элемент поверх предыдущего |

**Однопроходное измерение:** фреймворк запрещает измерять один элемент более одного раза. Попытка повторного измерения в рамках одного прохода → исключение в рантайме. Это делает глубокую вложенность безопасной для производительности (в отличие от XML).

**Code Snippet:**
```kotlin
// Column — вертикальный список
Column(
    modifier = Modifier.fillMaxWidth(),
    verticalArrangement = Arrangement.spacedBy(8.dp), // отступ между элементами
    horizontalAlignment = Alignment.CenterHorizontally
) {
    Text("Первый")
    Text("Второй")
    Text("Третий")
}

// Row — горизонтальный ряд
Row(
    modifier = Modifier.fillMaxWidth(),
    horizontalArrangement = Arrangement.SpaceBetween,
    verticalAlignment = Alignment.CenterVertically
) {
    Icon(Icons.Default.Home, contentDescription = null)
    Text("Главная")
    Icon(Icons.Default.ArrowForward, contentDescription = null)
}

// Box — наслоение элементов
Box(
    modifier = Modifier.size(100.dp),
    contentAlignment = Alignment.Center
) {
    Image(painter = painterResource(R.drawable.avatar), contentDescription = null)
    // Значок поверх аватара
    Badge(modifier = Modifier.align(Alignment.TopEnd)) { Text("3") }
}
```

**Параметры выравнивания:**
- `Column`: `verticalArrangement` (Top, Bottom, Center, SpaceBetween, SpaceAround, SpaceEvenly, `spacedBy(dp)`) + `horizontalAlignment` (Start, CenterHorizontally, End)
- `Row`: `horizontalArrangement` (те же) + `verticalAlignment` (Top, CenterVertically, Bottom)
- `Box`: `contentAlignment` (9 вариантов: TopStart, TopCenter, TopEnd, CenterStart, Center, и т.д.)

**Pitfalls:**
- `Arrangement.spacedBy(dp)` — самый удобный способ задать одинаковый отступ между всеми элементами
- `Box` с `propagateMinConstraints = true` заставляет дочерние элементы принимать минимальный размер самого `Box`
- Для элемента внутри `Box` можно использовать `Modifier.align(Alignment.X)` чтобы переопределить выравнивание конкретного дочернего элемента

**Connections:**
- [[Modifier-основы]] — все контейнеры принимают `modifier` первым параметром
- [[LazyColumn-LazyRow]] — ленивые версии для длинных списков
- [[ConstraintLayout-в-Compose]] — для сложных зависимостей между элементами
