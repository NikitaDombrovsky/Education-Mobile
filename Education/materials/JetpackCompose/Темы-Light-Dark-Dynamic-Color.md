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

# Темы: Light/Dark + Dynamic Color (Material 3)

**Concept:**
В Material 3 тема — это функция `AppTheme`, которая выбирает `ColorScheme` на основе системных настроек. **Dynamic Color** (Android 12+) автоматически генерирует палитру из обоев пользователя. `isSystemInDarkTheme()` определяет текущий режим без перезапуска Activity.

**Mechanism:**
`isSystemInDarkTheme()` — composable-функция, подписанная на системный параметр. При смене темы система вызывает рекомпозицию → `MaterialTheme` получает новый `ColorScheme` → все компоненты обновляются автоматически.

**Code Snippet:**
```kotlin
// Определение цветовых схем
private val LightColorScheme = lightColorScheme(
    primary = Color(0xFF6650A4),
    onPrimary = Color(0xFFFFFFFF),
    secondary = Color(0xFF625B71),
    surface = Color(0xFFFFFBFE),
    background = Color(0xFFFFFBFE),
    // ... остальные роли
)

private val DarkColorScheme = darkColorScheme(
    primary = Color(0xFFD0BCFF),
    onPrimary = Color(0xFF381E72),
    secondary = Color(0xFFCCC2DC),
    surface = Color(0xFF1C1B1F),
    background = Color(0xFF1C1B1F),
    // ...
)

// Тема с поддержкой Dynamic Color
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        // Dynamic Color — только Android 12+ (API 31+)
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context)
            else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}

// Плавная анимация при смене темы
@Composable
fun AppTheme(...) {
    val animatedColorScheme = colorScheme.copy(
        primary = animateColorAsState(colorScheme.primary).value,
        surface = animateColorAsState(colorScheme.surface).value,
        // ... другие ключевые цвета
    )
    MaterialTheme(colorScheme = animatedColorScheme, ...)
}

// Использование в preview
@Preview(uiMode = UI_MODE_NIGHT_YES, name = "Dark")
@Preview(uiMode = UI_MODE_NIGHT_NO, name = "Light")
@Composable
private fun MyComponentPreview() {
    AppTheme { MyComponent() }
}
```

**Pitfalls:**
- Dynamic Color доступен только на **Android 12+ (API 31)**. На более ранних версиях — fallback на `LightColorScheme`/`DarkColorScheme`
- При использовании Dynamic Color бренд-цвета не гарантируются — система генерирует палитру из обоев. Продумай fallback для брендинга
- Для XML-ресурсов в Compose используй `colorResource(id)` — не `Color.parseColor`
- Вложенные темы: каждый компонент берёт цвета из **ближайшей** `MaterialTheme` в дереве

**Connections:**
- [[MaterialTheme]] — структура темы и ColorScheme
- [[Preview]] — тестирование тёмной темы через `uiMode`
- [[Accessibility-в-Compose]] — Dynamic Color учитывает контраст для доступности
