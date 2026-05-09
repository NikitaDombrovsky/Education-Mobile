---
created_by: Nikita Dombrosky
sources:
  - Material/components/Tooltip.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Tooltip

**Concept:**
Tooltip — всплывающая подсказка, поясняющая назначение элемента UI. Появляется при долгом нажатии (PlainTooltip) или содержит заголовок и действие (RichTooltip).

**Mechanism:**
| Вариант | Когда использовать |
|---|---|
| `PlainTooltip` | Короткая текстовая подсказка для иконок/кнопок |
| `RichTooltip` | Подробная подсказка с заголовком и ссылкой/действием |

Используется с `TooltipBox` — обёртка управляющая показом.

**Code Snippet:**
```kotlin
// Plain Tooltip (простой)
TooltipBox(
    positionProvider = TooltipDefaults.rememberPlainTooltipPositionProvider(),
    tooltip = {
        PlainTooltip {
            Text("Добавить в избранное")
        }
    },
    state = rememberTooltipState()
) {
    IconButton(onClick = { }) {
        Icon(Icons.Default.FavoriteBorder, contentDescription = "Избранное")
    }
}

// Rich Tooltip (с заголовком и действием)
val tooltipState = rememberTooltipState(isPersistent = true)
val scope = rememberCoroutineScope()

TooltipBox(
    positionProvider = TooltipDefaults.rememberRichTooltipPositionProvider(),
    tooltip = {
        RichTooltip(
            title = { Text("Избранное") },
            action = {
                TextButton(onClick = { scope.launch { tooltipState.dismiss() } }) {
                    Text("Подробнее")
                }
            }
        ) {
            Text("Сохраняет элемент для быстрого доступа")
        }
    },
    state = tooltipState
) {
    IconButton(onClick = { }) {
        Icon(Icons.Default.Favorite, contentDescription = "Избранное")
    }
}
```

**Pitfalls:**
- `isPersistent = true` в `rememberTooltipState` — RichTooltip остаётся открытым пока пользователь не закроет. Для PlainTooltip не нужно
- Не дублируй `contentDescription` и текст Tooltip — используй `contentDescription = null` если Tooltip уже даёт описание
- Tooltip не отображается на Android < API 21 корректно без тестирования

**Connections:**
- [[Accessibility-в-Compose]] — contentDescription как альтернатива Tooltip для a11y
- [[Image-Icon]] — иконки, для которых чаще всего нужны Tooltip
