---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Продвинутый UI (+Compose)
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Text — стилизация

**Concept:**
Базовый компонент для отображения текста. Имеет ~20 опциональных параметров стилизации. Интегрируется с `MaterialTheme` — автоматически получает цвета и шрифты через `CompositionLocal`.

**Mechanism:**
Стиль задаётся напрямую через параметры или через объект `TextStyle`, который группирует несколько атрибутов. Единица размера шрифта — **SP** (Scale-independent Pixels): автоматически масштабируется под системные настройки пользователя.

**Code Snippet:**
```kotlin
// Базовые параметры
Text(
    text = "Привет, Compose!",
    color = MaterialTheme.colorScheme.primary,
    fontSize = 18.sp,
    fontWeight = FontWeight.Bold,
    letterSpacing = 0.5.sp,
    modifier = Modifier.padding(16.dp)
)

// Через TextStyle
Text(
    text = "Заголовок",
    style = TextStyle(
        fontSize = 24.sp,
        fontWeight = FontWeight.Medium,
        color = Color.DarkGray
    )
)

// Стили из MaterialTheme (рекомендуется)
Text(
    text = "Тело статьи",
    style = MaterialTheme.typography.bodyLarge
)

// Градиентный текст через TextStyle.brush
Text(
    text = "Градиент",
    style = TextStyle(
        brush = Brush.linearGradient(
            colors = listOf(Color.Blue, Color.Cyan)
        )
    )
)

// Прозрачность цвета
Text(
    text = "Приглушённый",
    color = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.6f)
)
```

**Pitfalls:**
- Используй `MaterialTheme.typography.*` вместо хардкода размеров — это автоматически адаптируется к теме
- Размер в `sp`, не `dp` — `sp` учитывает настройки доступности пользователя
- Несколько `Text` без контейнера накладываются друг на друга — оборачивай в `Column`/`Row`
- Для семантики (TalkBack) текст добавляется в дерево автоматически — `contentDescription` не нужен

[TODO: Требуется уточнение] — AnnotatedString (стилизация отдельных частей строки) и параметр `overflow` в источниках не описаны.

**Connections:**
- [[MaterialTheme]] — типографика и цвета из темы
- [[Modifier-основы]] — padding, clickable на Text
- [[Accessibility-в-Compose]] — семантика текстовых элементов
