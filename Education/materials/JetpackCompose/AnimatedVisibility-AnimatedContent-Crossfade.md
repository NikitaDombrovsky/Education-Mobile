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

# AnimatedVisibility, AnimatedContent, Crossfade

**Concept:**
Три компонента для анимации **переходов между состояниями контента**. `AnimatedVisibility` — показ/скрытие одного элемента. `AnimatedContent` — замена одного контента другим. `Crossfade` — плавное растворение между двумя composable.

**Mechanism:**
- **AnimatedVisibility**: при `visible = false` элемент анимированно уходит, затем **полностью удаляется из композиции** (не просто `alpha = 0`). Не участвует в layout — это важное отличие от `Modifier.alpha(0f)`
- **AnimatedContent**: реагирует на `targetState`. При смене — старый контент выходит, новый входит с анимацией. Настраивается через `transitionSpec`
- **Crossfade**: упрощённый вариант для чистого fade-перехода без смещений
- **updateTransition**: синхронизирует несколько параметров анимации, зависящих от одного состояния

**Code Snippet:**
```kotlin
// AnimatedVisibility
var isVisible by remember { mutableStateOf(true) }

AnimatedVisibility(
    visible = isVisible,
    enter = fadeIn(animationSpec = tween(300)) + slideInVertically { -it },
    exit = fadeOut(animationSpec = tween(200)) + slideOutVertically { -it }
) {
    Card { Text("Я появляюсь и исчезаю") }
}

// Пресеты enter/exit:
// fadeIn() / fadeOut()
// slideInHorizontally { fullWidth } / slideOutHorizontally { fullWidth }
// slideInVertically { fullHeight } / slideOutVertically { fullHeight }
// expandIn() / shrinkOut()
// expandHorizontally() / shrinkHorizontally()
// scaleIn() / scaleOut()

// AnimatedContent — смена состояний экрана
sealed class ScreenState { object Loading : ScreenState(); data class Data(val text: String) : ScreenState() }

var state by remember { mutableStateOf<ScreenState>(ScreenState.Loading) }

AnimatedContent(
    targetState = state,
    transitionSpec = {
        fadeIn(tween(300)) togetherWith fadeOut(tween(150))
    },
    label = "screen_state"
) { targetState ->
    when (targetState) {
        is ScreenState.Loading -> CircularProgressIndicator()
        is ScreenState.Data -> Text(targetState.text)
    }
}

// Crossfade — простой fade между composable
var currentPage by remember { mutableStateOf(0) }

Crossfade(
    targetState = currentPage,
    animationSpec = tween(400),
    label = "page_crossfade"
) { page ->
    when (page) {
        0 -> HomeScreen()
        1 -> ProfileScreen()
        else -> SettingsScreen()
    }
}

// updateTransition — синхронная анимация нескольких свойств
var isExpanded by remember { mutableStateOf(false) }
val transition = updateTransition(targetState = isExpanded, label = "card_transition")

val cardHeight by transition.animateDp(label = "height") { expanded ->
    if (expanded) 200.dp else 80.dp
}
val cardColor by transition.animateColor(label = "color") { expanded ->
    if (expanded) MaterialTheme.colorScheme.primaryContainer
    else MaterialTheme.colorScheme.surface
}

Card(
    modifier = Modifier
        .height(cardHeight)
        .clickable { isExpanded = !isExpanded },
    colors = CardDefaults.cardColors(containerColor = cardColor)
) { /* контент */ }
```

**Pitfalls:**
- `AnimatedVisibility(visible = false)` **удаляет** элемент из дерева — `DisposableEffect` и `LaunchedEffect` внутри будут отменены
- Не используй `if (isVisible) { Content() }` без `AnimatedVisibility` — это мгновенное исчезновение без анимации
- В `AnimatedContent` используй `targetState` внутри лямбды, не внешнее состояние — иначе анимация сломается
- `togetherWith` заменил устаревший `with` в новых версиях Compose
- `updateTransition` предпочтительнее нескольких `animate*AsState` когда анимации должны стартовать синхронно

**Connections:**
- [[animate-AsState]] — анимация одиночных значений
- [[Валидация-форм]] — AnimatedVisibility для плавного появления ошибок
- [[Shared-Element-Transitions]] — продвинутые переходы между экранами
