---
created_by: Nikita Dombrosky
sources:
  - Material/components/MaterialTextView.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Text (TextView)

**Concept:**
`MaterialTextView` — производная от `AppCompatTextView` для View-системы, которая добавляет поддержку `lineHeight` из `TextAppearance`-стилей. В Compose аналогом является composable `Text`, который нативно поддерживает все типографические токены M3.

**Mechanism:**

| View-система | Compose M3 |
|---|---|
| `MaterialTextView` / `TextView` | `Text` |
| `android:textAppearance` | `style = MaterialTheme.typography.*` |
| `android:lineHeight` | `lineHeight = X.sp` |

Типографическая шкала M3 (используется как `style` в `Text`):
- `displayLarge / Medium / Small` — крупные заголовки экрана
- `headlineLarge / Medium / Small` — заголовки секций
- `titleLarge / Medium / Small` — заголовки карточек, диалогов
- `bodyLarge / Medium / Small` — основной текст
- `labelLarge / Medium / Small` — кнопки, чипы, метки

**Code Snippet:**
```kotlin
// Базовое использование
Text(
    text = "Привет, Material 3",
    style = MaterialTheme.typography.bodyLarge,
    color = MaterialTheme.colorScheme.onSurface
)

// Заголовок секции
Text(
    text = "Заголовок",
    style = MaterialTheme.typography.titleMedium,
    color = MaterialTheme.colorScheme.onSurfaceVariant
)

// С кастомной высотой строки
Text(
    text = "Многострочный текст",
    style = MaterialTheme.typography.bodyMedium.copy(
        lineHeight = 24.sp
    )
)
```

**Pitfalls:**
- В Compose нет `MaterialTextView` — только `Text`. Не пытайся использовать View через `AndroidView`, если можно обойтись composable.
- Не задавай цвет текста хардкодом: используй `MaterialTheme.colorScheme.*` для корректной работы темы.
- `style` и `fontSize` можно комбинировать через `.copy()`, но будь осторожен с переопределением токенов темы.

**Connections:**
- [[Material-Typography]] — полная типографическая шкала M3
- [[MaterialTheme]] — точка доступа к цветам, типографике, шейпам
