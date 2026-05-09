---
created_by: Nikita Dombrosky
sources:
  - Material/components/RadioButton.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — RadioButton

**Concept:**
Радиокнопка позволяет пользователю выбрать один вариант из группы. Используй, когда все варианты должны быть видны одновременно. Если опции можно скрыть — предпочти `DropdownMenu`.

**Mechanism:**

| Состояние | Цвет кружка |
|---|---|
| Не выбран | `colorOnSurface` |
| Выбран | `colorPrimary` |
| Disabled | `colorOnSurface` с 38% alpha |

Правила:
- Всегда объединяй радиокнопки в логическую группу с общим состоянием.
- Только одна кнопка в группе может быть выбрана.
- Метка располагается рядом с кнопкой и также должна быть кликабельной (для удобства).
- Минимальный размер touch-target: `48dp`.

**Code Snippet:**
```kotlin
val options = listOf("Вариант А", "Вариант Б", "Вариант В")
var selectedOption by remember { mutableStateOf(options[0]) }

Column {
    options.forEach { option ->
        Row(
            verticalAlignment = Alignment.CenterVertically,
            modifier = Modifier
                .fillMaxWidth()
                .selectable(
                    selected = selectedOption == option,
                    onClick = { selectedOption = option },
                    role = Role.RadioButton
                )
                .padding(horizontal = 16.dp, vertical = 8.dp)
        ) {
            RadioButton(
                selected = selectedOption == option,
                onClick = null // onClick задан на Row, не на кнопке
            )
            Text(
                text = option,
                style = MaterialTheme.typography.bodyLarge,
                modifier = Modifier.padding(start = 16.dp)
            )
        }
    }
}
```

**Pitfalls:**
- `onClick = null` на `RadioButton` при наличии `selectable` на `Row` — правильный паттерн для доступности. Если передать `onClick` в обоих местах, TalkBack будет дублировать клик.
- Без `role = Role.RadioButton` на `Row` экранные читалки не объявят элемент как радиокнопку.
- Не ставь `RadioButton` без метки — всегда давай текстовое описание выбора.
- В Compose нет аналога `RadioGroup` из View-системы — управляй состоянием через общий `remember`.

**Connections:**
- [[TextField-CheckBox-RadioButton-Switch]] — общая заметка по элементам ввода
- [[Material-Menu]] — альтернатива при большом числе вариантов
