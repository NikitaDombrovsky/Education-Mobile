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

# MaterialTheme

**Concept:**
Centralized система дизайна для Compose. Задаёт три глобальных параметра: **ColorScheme** (цвета), **Typography** (шрифты), **Shapes** (формы). Все Material-компоненты автоматически подхватывают значения из ближайшей темы через `CompositionLocal`.

**Mechanism:**
`MaterialTheme` оборачивает дерево компонентов и пробрасывает данные вниз через `CompositionLocalProvider` — без явной передачи через параметры. Любая вложенная функция может получить значения через `MaterialTheme.colorScheme.*`, `MaterialTheme.typography.*`, `MaterialTheme.shapes.*`.

**Code Snippet:**
```kotlin
// Объявление темы (обычно в Theme.kt)
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme

    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}

// Точка входа
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        setContent {
            AppTheme {
                Surface(color = MaterialTheme.colorScheme.background) {
                    NavHost(...)
                }
            }
        }
    }
}

// Получение значений внутри любой composable
@Composable
fun MyComponent() {
    val primary = MaterialTheme.colorScheme.primary
    val headline = MaterialTheme.typography.headlineMedium
    val shape = MaterialTheme.shapes.medium

    Text(
        text = "Заголовок",
        color = primary,
        style = headline
    )
}

// Кастомные цвета через CompositionLocal
data class ExtendedColors(val warning: Color, val success: Color)

val LocalExtendedColors = staticCompositionLocalOf {
    ExtendedColors(warning = Color.Unspecified, success = Color.Unspecified)
}

// Предоставление кастомных цветов
CompositionLocalProvider(
    LocalExtendedColors provides ExtendedColors(
        warning = Color(0xFFFFA000),
        success = Color(0xFF4CAF50)
    )
) {
    AppTheme { ... }
}

// Использование кастомных цветов
val warningColor = LocalExtendedColors.current.warning
```

**ColorScheme — ключевые роли (Material 3):**

| Роль | Назначение |
|---|---|
| `primary` | Основной цвет бренда |
| `onPrimary` | Текст/иконки на primary |
| `secondary` | Дополнительный акцент |
| `surface` | Фон карточек и листов |
| `onSurface` | Текст на surface |
| `error` | Цвет ошибок |
| `background` | Фон экрана |

**Pitfalls:**
- Темы можно вкладывать — компонент использует значения из **ближайшей** вышестоящей `MaterialTheme`
- `staticCompositionLocalOf` — для редко меняющихся данных (быстрее). `compositionLocalOf` — для часто меняющихся
- Не хардкодь цвета в компонентах — всегда используй `MaterialTheme.colorScheme.*`

**Connections:**
- [[Темы-Light-Dark-Dynamic-Color]] — конкретная реализация светлой/тёмной темы
- [[Text-стилизация]] — `MaterialTheme.typography` в `Text`
- [[Card-Surface]] — `MaterialTheme.colorScheme.surface`
