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

# Gesture handling — клики, свайп, drag

**Concept:**
Жесты в Compose обрабатываются через модификаторы. Простые случаи — `clickable` / `combinedClickable`. Сложные (drag, свайп) — через `pointerInput` + детекторы жестов или высокоуровневый `anchoredDraggable`. Жесты меняют `MutableState` → триггерят рекомпозицию.

**Mechanism:**
- `clickable` — одиночный клик + ripple + доступность из коробки
- `combinedClickable` — одиночный / двойной клик / долгое нажатие
- `detectTapGestures` — низкоуровневый контроль касаний через `pointerInput`
- `detectDragGestures` — отслеживание перемещения пальца, возвращает `dragAmount: Offset`
- `anchoredDraggable` — высокоуровневый свайп между фиксированными точками (анкорами)

> ⚠️ **Порядок модификаторов важен**: `padding` до `clickable` — отступ кликабелен; `padding` после — нет.

**Code Snippet:**
```kotlin
// clickable — базовый клик
Box(
    modifier = Modifier
        .clickable(
            onClickLabel = "Открыть профиль" // для TalkBack
        ) {
            navController.navigate("profile")
        }
)

// combinedClickable — множественные жесты
Box(
    modifier = Modifier.combinedClickable(
        onClick = { /* обычный клик */ },
        onLongClick = { /* долгое нажатие — выделение */ },
        onDoubleClick = { /* двойной клик — лайк */ }
    )
)

// detectTapGestures — низкоуровневый контроль
Box(
    modifier = Modifier.pointerInput(Unit) {
        detectTapGestures(
            onTap = { offset -> /* позиция касания */ },
            onLongPress = { offset -> /* долгое нажатие */ },
            onDoubleTap = { offset -> /* двойной тап */ },
            onPress = { /* палец коснулся — ещё не отпустил */ }
        )
    }
)

// detectDragGestures — drag элемента
var offsetX by remember { mutableFloatStateOf(0f) }
var offsetY by remember { mutableFloatStateOf(0f) }

Box(
    modifier = Modifier
        .offset { IntOffset(offsetX.roundToInt(), offsetY.roundToInt()) }
        .pointerInput(Unit) {
            detectDragGestures { change, dragAmount ->
                change.consume() // поглощаем событие — не пропускаем выше
                offsetX += dragAmount.x
                offsetY += dragAmount.y
            }
        }
        .size(80.dp)
        .background(Color.Blue)
)

// SwipeToDismiss — свайп для удаления (высокоуровневый)
val dismissState = rememberSwipeToDismissBoxState(
    confirmValueChange = { value ->
        if (value == SwipeToDismissBoxValue.EndToStart) {
            onDelete()
            true
        } else false
    }
)

SwipeToDismissBox(
    state = dismissState,
    backgroundContent = {
        // Фон при свайпе (иконка удаления)
        Box(
            modifier = Modifier
                .fillMaxSize()
                .background(Color.Red),
            contentAlignment = Alignment.CenterEnd
        ) {
            Icon(Icons.Default.Delete, contentDescription = null, tint = Color.White)
        }
    }
) {
    // Основной контент карточки
    Card { ListItem(headlineContent = { Text("Элемент списка") }) }
}

// anchoredDraggable — свайп между фиксированными состояниями
enum class DragAnchors { Start, Center, End }

val anchors = DraggableAnchors {
    DragAnchors.Start at 0f
    DragAnchors.Center at 200f
    DragAnchors.End at 400f
}
val state = remember {
    AnchoredDraggableState(
        initialValue = DragAnchors.Center,
        anchors = anchors,
        positionalThreshold = { distance -> distance * 0.5f },
        velocityThreshold = { 100f },
        animationSpec = tween()
    )
}

Box(
    modifier = Modifier
        .offset { IntOffset(state.requireOffset().roundToInt(), 0) }
        .anchoredDraggable(state, Orientation.Horizontal)
)
```

**Pitfalls:**
- `change.consume()` в drag — обязательно, иначе событие получат родительские элементы (конфликт жестов)
- `clickable` добавляет ripple автоматически — для кастомного ripple используй `indication` параметр
- `swipeable` устарел → используй `anchoredDraggable` (Compose 1.6+)
- Жесты из `pointerInput` не добавляют семантику автоматически — для TalkBack добавь `Modifier.semantics { onClick(...) }`
- При вложенных жестах (список внутри draggable) управляй приоритетом через `nestedScroll`

**Connections:**
- [[pointerInput-мультитач]] — мультитач и масштабирование через pointerInput
- [[animate-AsState]] — анимация offset после отпускания пальца
- [[LazyColumn-LazyRow]] — nestedScroll при свайпе внутри списка
- [[Modifier-продвинутый]] — graphicsLayer для визуальных эффектов при drag
