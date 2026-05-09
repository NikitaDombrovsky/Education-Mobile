---
created_by: Nikita Dombrosky
sources:
  - Material/theming/Color.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Цветовая система

**Concept:**
M3 строится на ролевой цветовой системе: 3 акцентные группы (Primary, Secondary, Tertiary) по 4-5 ролей каждая + нейтральные роли. Разработчик задаёт seed-цвет, система генерирует полную палитру.

**Mechanism:**
Ключевые роли (каждая имеет пару `on*` — цвет текста поверх):

| Роль | Назначение |
|---|---|
| `primary` / `onPrimary` | Основной акцент, кнопки, активные состояния |
| `primaryContainer` / `onPrimaryContainer` | Фон компонентов с primary-акцентом |
| `secondary` / `onSecondary` | Дополнительный акцент |
| `tertiary` / `onTertiary` | Третичный акцент для контраста |
| `error` / `onError` | Ошибки и предупреждения |
| `surface` / `onSurface` | Карточки, листы, диалоги |
| `background` / `onBackground` | Фон экрана |
| `outline` | Границы полей, разделители |

Dynamic Color (Android 12+): цветовая схема генерируется из обоев пользователя.

**Code Snippet:**
```kotlin
// Кастомная схема
private val LightColorScheme = lightColorScheme(
    primary = Color(0xFF6650A4),
    onPrimary = Color(0xFFFFFFFF),
    primaryContainer = Color(0xFFEADDFF),
    onPrimaryContainer = Color(0xFF21005D),
    secondary = Color(0xFF625B71),
    onSecondary = Color(0xFFFFFFFF),
    error = Color(0xFFB3261E),
    surface = Color(0xFFFFFBFE),
    background = Color(0xFFFFFBFE),
)

// Dynamic Color с fallback
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context)
            else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }
    MaterialTheme(colorScheme = colorScheme, content = content)
}

// Использование токенов (всегда через MaterialTheme)
Surface(color = MaterialTheme.colorScheme.surfaceVariant) {
    Text(
        text = "Текст",
        color = MaterialTheme.colorScheme.onSurfaceVariant
    )
}
```

**Pitfalls:**
- Никогда не хардкодь цвета — используй только `MaterialTheme.colorScheme.*`
- Dynamic Color только Android 12+ — всегда нужен fallback на статическую схему
- `onPrimary` — цвет текста НА primary фоне, не рядом с ним
- `surface` и `background` часто одинаковые, но компоненты (Card, Dialog) используют `surface`

**Connections:**
- [[MaterialTheme]] — точка входа для всей цветовой системы
- [[Темы-Light-Dark-Dynamic-Color]] — реализация тёмной и динамической темы
- [[Material-Shape-System]] — второй столп визуальной системы M3
