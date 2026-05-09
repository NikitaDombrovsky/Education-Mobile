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

# animate*AsState

**Concept:**
`animate*AsState` — декларативный API для простых анимаций одного значения. Функция возвращает `State<T>`, чьё `.value` автоматически плавно меняется от текущего к целевому при каждой рекомпозиции с новым `targetValue`. Анимация живёт пока живёт composable.

**Mechanism:**
Функция запоминает предыдущее значение. При смене `targetValue` — запускает анимацию, генерируя промежуточные значения каждый кадр → каждый кадр триггерит рекомпозицию. Выполняется на UI-треде, поэтому логика внутри должна быть лёгкой.

Параметр `animationSpec` задаёт характер анимации:
| Spec | Поведение |
|---|---|
| `tween(durationMillis)` | Фиксированная длительность + easing-кривая |
| `spring(dampingRatio, stiffness)` | Физика пружины, нет фиксированной длины, эффект «отскока» |
| `keyframes { }` | Точные значения в конкретные моменты времени |
| `infiniteRepeatable(...)` | Бесконечный цикл (пульсация, мигание) |

**Code Snippet:**
```kotlin
// animateDpAsState — размер/отступы
@Composable
fun AnimatedBox() {
    var isLarge by remember { mutableStateOf(false) }

    val size by animateDpAsState(
        targetValue = if (isLarge) 128.dp else 64.dp,
        animationSpec = spring(
            dampingRatio = Spring.DampingRatioMediumBouncy,
            stiffness = Spring.StiffnessLow
        ),
        label = "box_size" // для отладки в Android Studio
    )

    Box(
        modifier = Modifier
            .size(size)
            .background(Color.Blue)
            .clickable { isLarge = !isLarge }
    )
}

// animateColorAsState — цвет
val backgroundColor by animateColorAsState(
    targetValue = if (isSelected) MaterialTheme.colorScheme.primary
                  else MaterialTheme.colorScheme.surface,
    animationSpec = tween(durationMillis = 300),
    label = "bg_color"
)

// animateFloatAsState — прозрачность, вращение
val alpha by animateFloatAsState(
    targetValue = if (isVisible) 1f else 0f,
    animationSpec = tween(durationMillis = 200),
    label = "alpha"
)

// animateContentSize — автоматическая анимация изменения размера контейнера
var expanded by remember { mutableStateOf(false) }
Column(
    modifier = Modifier
        .animateContentSize(animationSpec = tween(300))
        .clickable { expanded = !expanded }
) {
    Text("Заголовок")
    if (expanded) {
        Text("Скрытый текст, который появляется плавно...")
    }
}

// Бесконечная пульсация (infiniteRepeatable)
val infiniteTransition = rememberInfiniteTransition(label = "pulse")
val scale by infiniteTransition.animateFloat(
    initialValue = 1f,
    targetValue = 1.2f,
    animationSpec = infiniteRepeatable(
        animation = tween(600),
        repeatMode = RepeatMode.Reverse
    ),
    label = "scale"
)
```

**Pitfalls:**
- `animate*AsState` — для **одного** значения; для нескольких синхронных — используй `updateTransition`
- Без `label` Android Studio не сможет отобразить анимацию в Animation Inspector
- `spring` не имеет фиксированной длительности — анимация может быть дольше `tween`
- `animateContentSize` должен быть на контейнере, не на дочернем элементе
- Читай `.value` только в фазе composition/draw — не в лямбдах обработки событий

**Connections:**
- [[AnimatedVisibility-AnimatedContent-Crossfade]] — анимация появления/переходов контента
- [[Gesture-handling-свайп-drag]] — комбинация анимации с жестами
- [[Modifier-продвинутый]] — graphicsLayer для анимации через GPU
