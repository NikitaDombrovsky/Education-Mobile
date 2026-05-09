---
created_by: Nikita Dombrosky
sources:
  - Material/components/ProgressIndicator.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — ProgressIndicator

**Concept:**
Индикаторы прогресса отображают статус текущего процесса — определённый (с точным значением) или неопределённый (неизвестная продолжительность).

**Mechanism:**

| Тип | Вариант | Compose M3 |
|---|---|---|
| Linear | Determinate | `LinearProgressIndicator(progress = { value })` |
| Linear | Indeterminate | `LinearProgressIndicator()` без progress |
| Circular | Determinate | `CircularProgressIndicator(progress = { value })` |
| Circular | Indeterminate | `CircularProgressIndicator()` без progress |

Правила:
- В одном приложении используй только один тип для одного действия (линейный или круговой) — не меняй его в разных местах.
- Переход из indeterminate в determinate возможен через изменение параметра `progress`.
- Цвет индикатора: `colorPrimary`, цвет трека: `colorPrimaryContainer`.
- Толщина трека по умолчанию: `4dp`.

Ключевые атрибуты (View-система → Compose-параметры):
- `indicatorColor` → `color`
- `trackColor` → `trackColor`
- `trackThickness` → `strokeWidth`
- `trackCornerRadius` → через `StrokeCap`

**Code Snippet:**
```kotlin
// Линейный determinate
var progress by remember { mutableStateOf(0.3f) }

LinearProgressIndicator(
    progress = { progress },
    modifier = Modifier
        .fillMaxWidth()
        .semantics { contentDescription = "Загрузка: ${(progress * 100).toInt()}%" },
    color = MaterialTheme.colorScheme.primary,
    trackColor = MaterialTheme.colorScheme.primaryContainer
)

// Линейный indeterminate
LinearProgressIndicator(
    modifier = Modifier.fillMaxWidth(),
    color = MaterialTheme.colorScheme.primary
)

// Круговой determinate
CircularProgressIndicator(
    progress = { 0.75f },
    color = MaterialTheme.colorScheme.primary,
    trackColor = MaterialTheme.colorScheme.primaryContainer,
    strokeWidth = 4.dp
)

// Круговой indeterminate
CircularProgressIndicator(
    color = MaterialTheme.colorScheme.primary,
    modifier = Modifier.semantics { contentDescription = "Загрузка" }
)
```

**Pitfalls:**
- В Compose M3 `progress` — это лямбда `() -> Float`, а не просто `Float`. Используй `progress = { value }` для избежания лишних рекомпозиций.
- Не используй одновременно линейный и круговой индикатор для одного и того же действия в приложении.
- Всегда задавай `contentDescription` для доступности — экранные читалки не могут озвучить числовой прогресс без этого.
- Для очень тонкого (≤4dp) `LinearProgressIndicator` TalkBack может не отрисовать рамку фокуса — добавляй `paddingTop/Bottom`.

**Connections:**
- [[Material-LoadingIndicator]] — альтернатива для неопределённого ожидания
- [[Animation-AsState]] — анимация изменения значения прогресса
