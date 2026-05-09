---
created_by: Nikita Dombrosky
sources:
  - Material/theming/Typography.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Типографика

**Concept:**
M3 определяет 15 текстовых стилей (type scale) сгруппированных в 5 ролей: Display, Headline, Title, Body, Label. Каждая роль — 3 размера (Large, Medium, Small).

**Mechanism:**
| Роль | Размеры | Назначение |
|---|---|---|
| `displayLarge/Medium/Small` | 57/45/36sp | Крупные декоративные заголовки |
| `headlineLarge/Medium/Small` | 32/28/24sp | Заголовки экранов и секций |
| `titleLarge/Medium/Small` | 22/16/14sp | Заголовки компонентов, AppBar |
| `bodyLarge/Medium/Small` | 16/14/12sp | Основной текст контента |
| `labelLarge/Medium/Small` | 14/12/11sp | Кнопки, подписи, теги |

**Code Snippet:**
```kotlin
// Использование стилей через MaterialTheme
Text(
    text = "Заголовок страницы",
    style = MaterialTheme.typography.headlineMedium
)

Text(
    text = "Основной текст статьи",
    style = MaterialTheme.typography.bodyLarge
)

Text(
    text = "КНОПКА",
    style = MaterialTheme.typography.labelLarge
)

// Кастомизация типографики
val AppTypography = Typography(
    headlineMedium = TextStyle(
        fontFamily = FontFamily(Font(R.font.roboto_medium)),
        fontWeight = FontWeight.Medium,
        fontSize = 28.sp,
        lineHeight = 36.sp,
        letterSpacing = 0.sp
    ),
    bodyLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.5.sp
    )
)

// Применение в теме
MaterialTheme(typography = AppTypography) { ... }
```

**Pitfalls:**
- Не хардкодь `fontSize` — используй `MaterialTheme.typography.*`
- `labelLarge` для кнопок уже применяется автоматически — не переопределяй без причины
- `displayLarge` (57sp) — только для декоративных элементов, не для основного текста
- `lineHeight` влияет на читаемость многострочного текста — не занижай

**Connections:**
- [[MaterialTheme]] — точка применения типографики
- [[Text-стилизация]] — дополнительные способы стилизации текста в Compose
- [[Material-Color-System]] — цвет текста через `onSurface`, `onBackground`
