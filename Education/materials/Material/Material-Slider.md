---
created_by: Nikita Dombrosky
sources:
  - Material/components/Slider.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Slider

**Concept:**
Слайдер позволяет пользователю выбрать значение из диапазона, перетаскивая ползунок. Бывает непрерывным (любое значение) и дискретным (фиксированные шаги). `RangeSlider` — вариант с двумя ползунками для задания диапазона.

**Mechanism:**

| Тип | Compose M3 | Описание |
|---|---|---|
| Continuous | `Slider` | Свободный выбор в диапазоне |
| Discrete | `Slider(steps = N)` | Фиксированные шаги |
| Range | `RangeSlider` | Два ползунка, диапазон |

Ключевые параметры:
- `value` / `onValueChange` — текущее значение и обработчик изменения
- `valueRange` — диапазон (по умолчанию `0f..1f`)
- `steps` — количество дискретных шагов (0 = непрерывный)
- Цвет активного трека: `colorPrimary`
- Цвет неактивного трека: `colorSurfaceContainerHighest`
- Цвет ползунка: `colorPrimary`

Режимы метки (`labelBehavior`):
- `floating` (по умолчанию) — метка над ползунком при выборе
- `withinBounds` — внутри границ слайдера
- `gone` — метка скрыта
- `visible` — всегда видима

**Code Snippet:**
```kotlin
// Непрерывный слайдер
var sliderValue by remember { mutableStateOf(0.3f) }

Slider(
    value = sliderValue,
    onValueChange = { sliderValue = it },
    valueRange = 0f..100f,
    modifier = Modifier
        .fillMaxWidth()
        .semantics { contentDescription = "Громкость: ${sliderValue.toInt()}" }
)

// Дискретный слайдер (4 шага между 0 и 100: 0, 25, 50, 75, 100)
var discreteValue by remember { mutableStateOf(0f) }

Slider(
    value = discreteValue,
    onValueChange = { discreteValue = it },
    valueRange = 0f..100f,
    steps = 3 // steps = количество делений между крайними значениями
)

// RangeSlider
var rangeValues by remember { mutableStateOf(20f..80f) }

RangeSlider(
    value = rangeValues,
    onValueChange = { rangeValues = it },
    valueRange = 0f..100f,
    modifier = Modifier.fillMaxWidth()
)
```

**Pitfalls:**
- `steps` в Compose — это количество **промежуточных** делений, а не общее количество позиций. `steps = 3` даёт позиции: 0, 25, 50, 75, 100 (5 позиций).
- Не задавай жёстко размер touch-target ползунка меньше 48dp — нарушение доступности.
- При `labelBehavior = LabelPosition.Always` (visible) и слайдере в `ScrollableColumn` метка не прокручивается вместе со скроллом — используй другой режим.
- Всегда добавляй `contentDescription` через `Modifier.semantics` для экранных читалок.

**Connections:**
- [[Animation-AsState]] — анимация значений на основе слайдера
- [[TextField-CheckBox-RadioButton-Switch]] — другие элементы ввода M3
