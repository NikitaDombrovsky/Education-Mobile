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

# SubcomposeLayout

**Concept:**
`SubcomposeLayout` позволяет делать composition **зависимой от размера**. В обычном `Layout` дерево уже построено до measure. В `SubcomposeLayout` — дочерние composable создаются прямо внутри measure-блока, когда уже известны `Constraints`. Используется для адаптивного UI: «нарисуй один вариант для телефона, другой — для планшета».

> Обёртка высокого уровня — `BoxWithConstraints`. Внутри него доступны `maxWidth`, `maxHeight`, `minWidth`, `minHeight` прямо в scope composable-функции.

**Mechanism:**
- **Обычный `Layout`**: composition → layout (measure + place). Структура дерева зафиксирована до measure
- **`SubcomposeLayout`**: measure → composition (для каждого слота) → layout. Состав дерева решается во время measure
- `BoxWithConstraints` — высокоуровневый API поверх `SubcomposeLayout`, достаточный для большинства задач адаптивности
- Производительность ниже обычного `Layout` — используй только когда действительно нужен размер до composition

**Code Snippet:**
```kotlin
// BoxWithConstraints — адаптивный UI
@Composable
fun AdaptiveLayout() {
    BoxWithConstraints(modifier = Modifier.fillMaxSize()) {
        // maxWidth, maxHeight, minWidth, minHeight доступны здесь
        if (maxWidth < 600.dp) {
            // Телефон — одноколоночный layout
            PhoneLayout()
        } else {
            // Планшет — двухколоночный layout
            TabletLayout()
        }
    }
}

// Определение типа устройства
@Composable
fun ResponsiveScreen() {
    BoxWithConstraints {
        val isTablet = maxWidth > 600.dp
        val columns = if (isTablet) 3 else 1

        LazyVerticalGrid(columns = GridCells.Fixed(columns)) {
            items(list) { item -> ItemCard(item) }
        }
    }
}

// SubcomposeLayout напрямую — для сложных кастомных случаев
@Composable
fun TitleWithBody(
    title: @Composable () -> Unit,
    body: @Composable (titleHeight: Int) -> Unit,
    modifier: Modifier = Modifier
) {
    SubcomposeLayout(modifier = modifier) { constraints ->
        // 1. Сначала измеряем заголовок
        val titlePlaceables = subcompose("title", title).map {
            it.measure(constraints)
        }
        val titleHeight = titlePlaceables.maxOf { it.height }

        // 2. Тело знает высоту заголовка ещё до своего размещения
        val bodyPlaceables = subcompose("body") {
            body(titleHeight) // передаём высоту заголовка в composable!
        }.map { it.measure(constraints) }

        val totalHeight = titleHeight + bodyPlaceables.maxOf { it.height }

        layout(constraints.maxWidth, totalHeight) {
            titlePlaceables.forEach { it.placeRelative(0, 0) }
            bodyPlaceables.forEach { it.placeRelative(0, titleHeight) }
        }
    }
}
```

**Pitfalls:**
- `SubcomposeLayout` дороже обычного `Layout` — каждый слот компилируется отдельно
- Не используй если достаточно `BoxWithConstraints` — это проще и понятнее
- Ключи слотов (`"title"`, `"body"`) должны быть стабильными — иначе Compose будет пересоздавать composable при каждом recomposition
- Не читай `Constraints` вне `SubcomposeLayout`/`BoxWithConstraints` — они недоступны на фазе composition

**Connections:**
- [[Custom-Layout-MeasurePolicy]] — основы кастомных лейаутов
- [[Column-Row-Box]] — адаптивность через `weight` и `fillMaxWidth`
- [[Modifier-продвинутый]] — `onGloballyPositioned` для получения размера после layout
