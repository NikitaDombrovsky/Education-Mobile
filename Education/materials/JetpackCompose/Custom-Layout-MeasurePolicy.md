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

# Custom Layout и MeasurePolicy

**Concept:**
Когда стандартных `Column`/`Row`/`Box` недостаточно — пишешь кастомный лейаут через composable `Layout`. Ты сам описываешь логику измерения и размещения дочерних элементов. В Compose лейаут всегда **однопроходный** — каждый дочерний элемент измеряется ровно один раз.

**Mechanism:**
Три фазы отрисовки Compose:
1. **Composition** — строится дерево `LayoutNode`
2. **Layout** — два подэтапа:
   - **Measure**: родитель передаёт дочерним `Constraints` (min/max ширина и высота), дочерние сообщают свой размер
   - **Place**: дочерние получают координаты `(x, y)` в родителе
3. **Drawing** — элементы рисуют себя на Canvas

> ⚠️ Измерять дочерний элемент дважды — `RuntimeException`. Это гарантия производительности даже при глубокой вложенности.

Если нужно «спросить размер» до реального measure — используй **Intrinsic Measurements** (`minIntrinsicWidth`, `maxIntrinsicHeight` и т.д.).

**Code Snippet:**
```kotlin
// Кастомный лейаут — вертикальный стек с фиксированным шагом
@Composable
fun StepLayout(
    step: Dp = 8.dp,
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit
) {
    val stepPx = with(LocalDensity.current) { step.roundToPx() }

    Layout(
        content = content,
        modifier = modifier
    ) { measurables, constraints ->
        // 1. Измеряем каждого ребёнка
        val placeables = measurables.map { measurable ->
            measurable.measure(constraints.copy(minHeight = 0))
        }

        // 2. Считаем итоговый размер контейнера
        val totalHeight = placeables.sumOf { it.height } + stepPx * (placeables.size - 1)
        val maxWidth = placeables.maxOf { it.width }

        // 3. Размещаем
        layout(width = maxWidth, height = totalHeight) {
            var y = 0
            placeables.forEach { placeable ->
                placeable.placeRelative(x = 0, y = y) // LTR/RTL-safe
                y += placeable.height + stepPx
            }
        }
    }
}

// Modifier.layout — кастомизация одного элемента (не контейнера)
fun Modifier.customOffset(x: Dp, y: Dp) = layout { measurable, constraints ->
    val placeable = measurable.measure(constraints)
    layout(placeable.width, placeable.height) {
        placeable.placeRelative(
            x = x.roundToPx(),
            y = y.roundToPx()
        )
    }
}

// Intrinsic — запрос «предпочтительного» размера до реального measure
// Используется в Row/Column для выравнивания по высоте
Row(modifier = Modifier.height(IntrinsicSize.Min)) {
    Divider(modifier = Modifier.fillMaxHeight().width(1.dp))
    Text("Текст")
}
```

**Pitfalls:**
- Нельзя вызывать `measurable.measure()` дважды — `RuntimeException`
- `placeRelative` учитывает RTL; `place` — нет. Используй `placeRelative` по умолчанию
- `constraints.copy(minHeight = 0)` — снимает нижнее ограничение если нужна гибкость
- Лямбда-версии модификаторов (`offset { }` вместо `offset()`) пропускают фазы Composition и Layout при анимации — важно для производительности
- `IntrinsicSize` делает доп. проход — не злоупотребляй в списках

**Connections:**
- [[SubcomposeLayout]] — когда нужно знать размер до composition
- [[Column-Row-Box]] — встроенные лейауты на базе тех же принципов
- [[Modifier-продвинутый]] — `graphicsLayer`, `drawBehind`, `layout`
