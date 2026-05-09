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

# pointerInput и мультитач

**Concept:**
`Modifier.pointerInput` — низкоуровневый вход для обработки любых касаний, включая мультитач. Внутри `PointerInputScope` вызываются детекторы жестов. `detectTransformGestures` — стандартный детектор для масштабирования, вращения и панорамирования двумя пальцами.

**Mechanism:**
`pointerInput(key)` запускает корутину-обработчик. При смене `key` — корутина перезапускается. Внутри доступны:
- `detectTransformGestures` — масштаб (`zoom`), вращение (`rotation`), сдвиг (`pan`) двумя пальцами
- `detectDragGestures` — одиночный drag
- `detectTapGestures` — касания
- `awaitPointerEventScope` — ручная обработка каждого `PointerEvent` (максимальный контроль)

Каждый `PointerInputChange` имеет `id` — уникальный идентификатор пальца. Это основа мультитач: разные `id` = разные пальца.

**Code Snippet:**
```kotlin
// detectTransformGestures — масштабирование + вращение + панорама
@Composable
fun TransformableImage() {
    var scale by remember { mutableFloatStateOf(1f) }
    var rotation by remember { mutableFloatStateOf(0f) }
    var offset by remember { mutableStateOf(Offset.Zero) }

    Box(
        modifier = Modifier
            .graphicsLayer(
                scaleX = scale,
                scaleY = scale,
                rotationZ = rotation,
                translationX = offset.x,
                translationY = offset.y
            )
            .pointerInput(Unit) {
                detectTransformGestures(
                    panZoomLock = false // разрешить одновременно pan + zoom
                ) { centroid, pan, zoom, rotationDelta ->
                    scale = (scale * zoom).coerceIn(0.5f, 5f) // ограничиваем зум
                    rotation += rotationDelta
                    offset += pan
                }
            }
    ) {
        Image(painter = painterResource(R.drawable.photo), contentDescription = null)
    }
}

// transformable — высокоуровневая обёртка над detectTransformGestures
@Composable
fun TransformableBox() {
    var scale by remember { mutableFloatStateOf(1f) }
    var rotation by remember { mutableFloatStateOf(0f) }
    var offset by remember { mutableStateOf(Offset.Zero) }

    val state = rememberTransformableState { zoomChange, offsetChange, rotationChange ->
        scale *= zoomChange
        rotation += rotationChange
        offset += offsetChange
    }

    Box(
        modifier = Modifier
            .graphicsLayer(scaleX = scale, scaleY = scale, rotationZ = rotation,
                           translationX = offset.x, translationY = offset.y)
            .transformable(state = state)
            .size(200.dp)
            .background(Color.Green)
    )
}

// awaitPointerEventScope — ручная обработка PointerEvent
Modifier.pointerInput(Unit) {
    awaitPointerEventScope {
        while (true) {
            val event = awaitPointerEvent()
            val changes = event.changes

            when (event.type) {
                PointerEventType.Press -> {
                    val fingersCount = changes.count { it.pressed }
                    // обработка по количеству пальцев
                }
                PointerEventType.Move -> {
                    changes.forEach { change ->
                        if (change.pressed) {
                            val position = change.position
                            change.consume()
                        }
                    }
                }
                PointerEventType.Release -> { /* палец поднят */ }
            }
        }
    }
}
```

**Pitfalls:**
- `pointerInput(Unit)` — ключ `Unit` означает, что корутина **не перезапускается** при рекомпозиции. Если обработчику нужны актуальные данные из state — передай их как ключи: `pointerInput(someKey)`
- `graphicsLayer` для трансформаций (scale, rotation, translation) — не меняет реальный layout, только визуал. `offset { }` или `Modifier.offset()` — меняет layout
- `detectTransformGestures` поглощает все события — вложенные жесты (scroll) могут конфликтовать
- При ограничении scale используй `coerceIn(min, max)` чтобы избежать отрицательного или нулевого масштаба
- `awaitPointerEventScope` — блокирующий бесконечный цикл; не вызывай suspend-функции внутри без `launch {}`

[TODO: Требуется уточнение] — поведение при одновременном распознавании нескольких жестов (pan + zoom + rotation в `panZoomLock = true`) на разных устройствах в источниках не описано.

**Connections:**
- [[Gesture-handling-свайп-drag]] — высокоуровневые жесты (clickable, drag, swipe)
- [[Modifier-продвинутый]] — graphicsLayer для GPU-трансформаций
- [[animate-AsState]] — анимация возврата к исходному положению после жеста
