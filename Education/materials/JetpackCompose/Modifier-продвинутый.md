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

# Modifier — продвинутое использование

**Concept:**
Лямбда-версии модификаторов позволяют читать состояние на фазах Layout или Draw — **минуя Composition**. Это ключевая оптимизация для анимаций: при изменении анимируемого значения не запускается рекомпозиция всей функции.

**Mechanism:**
Если значение читается внутри лямбда-блока модификатора (`drawBehind { }`, `graphicsLayer { }`, `offset { }`), Compose перезапускает только конкретную фазу. Стандартные модификаторы (`Modifier.alpha(value)`) читают значение при Composition → любое изменение вызывает рекомпозицию.

**Code Snippet:**
```kotlin
// drawBehind — рисование за контентом, только фаза Draw
@Composable
fun AnimatedHighlight(highlighted: Boolean) {
    val color by animateColorAsState(
        if (highlighted) Color.Yellow else Color.Transparent
    )
    Text(
        text = "Текст",
        modifier = Modifier.drawBehind {
            drawRect(color = color) // читается в Draw, рекомпозиции нет
        }
    )
}

// graphicsLayer — трансформации без рекомпозиции
@Composable
fun ScaleOnPress(onClick: () -> Unit) {
    val scale by animateFloatAsState(if (pressed) 0.95f else 1f)

    Box(
        modifier = Modifier
            .graphicsLayer {
                scaleX = scale  // только фаза Draw
                scaleY = scale
                shadowElevation = 8f
                shape = RoundedCornerShape(8.dp)
                clip = true
            }
            .clickable { onClick() }
    )
}

// offset лямбда-версия — только фаза Layout
@Composable
fun SlidingPanel(offsetX: State<Float>) {
    Box(
        modifier = Modifier.offset {
            IntOffset(offsetX.value.roundToInt(), 0) // Layout, без Composition
        }
    )
}

// drawWithCache — кэширование объектов рисования
Modifier.drawWithCache {
    val path = Path().apply { /* строим путь один раз */ }
    onDrawBehind {
        drawPath(path, color = Color.Blue) // переиспользуем path
    }
}

// Кастомный модификатор через extension-функцию
fun Modifier.dashedBorder(color: Color, strokeWidth: Dp, dashWidth: Dp): Modifier =
    this.drawBehind {
        val stroke = Stroke(
            width = strokeWidth.toPx(),
            pathEffect = PathEffect.dashPathEffect(
                floatArrayOf(dashWidth.toPx(), dashWidth.toPx())
            )
        )
        drawRoundRect(color = color, style = stroke)
    }

// Modifier.Node — максимально производительный кастомный модификатор
// (низкоуровневый API, предпочтителен для библиотек)
private class ClickTrackingNode(var onClick: () -> Unit) :
    PointerInputModifierNode, Modifier.Node() {
    override fun onPointerEvent(...) { /* обработка жеста */ }
    override fun sharePointerInputWithSiblings() = false
}
```

**Типы модификаторов по фазе:**

| Тип | Фаза | Примеры |
|---|---|---|
| Composition | Composition | `padding`, `size`, `fillMaxSize` |
| Layout | Layout | `layout { }`, `offset { }` (лямбда) |
| Draw | Draw | `drawBehind { }`, `drawWithContent { }`, `graphicsLayer { }` |
| Input | Все | `clickable`, `pointerInput` |
| Semantics | Composition | `semantics { }`, `clearAndSetSemantics { }` |

**Pitfalls:**
- `graphicsLayer` отрисовывает контент в отдельный GPU-слой — не злоупотребляй, это не бесплатно
- `drawWithCache` сбрасывает кэш при изменении размера элемента или зависимого состояния — не используй его для состояния, которое меняется часто
- `Modifier.Node` — предпочтительнее `composed { }` для сложных кастомных модификаторов. `composed` устарел

**Connections:**
- [[Modifier-основы]] — базовые модификаторы
- [[Рекомпозиция]] — оптимизация через лямбда-модификаторы напрямую связана с фазами
- [[animate-AsState]] — `animateColorAsState`, `animateFloatAsState` используются с лямбда-модификаторами
