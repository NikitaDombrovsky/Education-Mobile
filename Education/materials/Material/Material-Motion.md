---
created_by: Nikita Dombrosky
sources:
  - Material/theming/Motion.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Motion (Движение)

**Concept:**
M3 Motion — система анимаций основанная на easing-кривых и duration-слотах. Обеспечивает единообразный стиль движения во всём приложении: элементы "подчёркивают" (Emphasized) или "утилитарны" (Standard).

**Mechanism:**
**Easing-кривые (два семейства):**

| Кривая | Когда использовать |
|---|---|
| `EmphasizedEasing` | M3-стилизованные анимации на экране |
| `EmphasizedDecelerateEasing` | Элемент входит на экран |
| `EmphasizedAccelerateEasing` | Элемент уходит с экрана |
| `StandardEasing` | Утилитарные анимации (без акцента) |
| `LinearEasing` | Постоянная скорость (прогресс-бары) |

**Duration-слоты (миллисекунды):**

| Слот | Значение | Назначение |
|---|---|---|
| `Short1` | 50ms | Мгновенные изменения |
| `Short2` | 100ms | Мелкие компоненты |
| `Medium1` | 200ms | Средние компоненты |
| `Medium2` | 300ms | Стандарт для большинства |
| `Long1` | 450ms | Крупные переходы |
| `Long2` | 500ms | Экранные переходы |

**Code Snippet:**
```kotlin
// Emphasized easing для входящего элемента
val enterTransition = fadeIn(
    animationSpec = tween(
        durationMillis = 300,
        easing = EmphasizedDecelerateEasing  // входит плавно
    )
) + slideInVertically(
    animationSpec = tween(300, easing = EmphasizedDecelerateEasing),
    initialOffsetY = { it / 4 }
)

// Утилитарная анимация (стандартная)
val colorAnim by animateColorAsState(
    targetValue = if (isSelected) MaterialTheme.colorScheme.primary
                  else MaterialTheme.colorScheme.surface,
    animationSpec = tween(
        durationMillis = 200,  // Medium1
        easing = StandardEasing
    )
)

// Shared Element Transition использует Emphasized автоматически
```

**Pitfalls:**
- Не используй `LinearEasing` для UI-переходов — движение выглядит механическим
- Duration > 500ms воспринимается как медленное — используй `Long2` только для экранных переходов
- `EmphasizedEasing` — нелинейная кривая с быстрым стартом и мягким завершением, не путай со стандартной

**Connections:**
- [[animate-AsState]] — базовые анимации в Compose
- [[AnimatedVisibility-AnimatedContent-Crossfade]] — анимации появления/исчезновения
- [[Shared-Element-Transitions]] — переходы между экранами
