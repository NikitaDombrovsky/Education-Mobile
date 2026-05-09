---
created_by: Nikita Dombrosky
sources:
  - Material/theming/Dark.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Тёмная тема

**Concept:**
Тёмная тема в M3 — отдельная цветовая схема (`darkColorScheme`), автоматически переключаемая системой. Compose отслеживает системный режим через `isSystemInDarkTheme()`.

**Mechanism:**
Принципы тёмной темы M3:
- Не инвертируй светлую тему — используй отдельную `darkColorScheme`
- На OLED экранах тёмный фон экономит батарею
- Elevation в тёмной теме выражается через overlay (осветление поверхности), а не тень
- `surface` чуть светлее на высоких elevation через `tonalElevation`

**Code Snippet:**
```kotlin
private val DarkColorScheme = darkColorScheme(
    primary = Color(0xFFD0BCFF),
    onPrimary = Color(0xFF381E72),
    primaryContainer = Color(0xFF4F378B),
    onPrimaryContainer = Color(0xFFEADDFF),
    secondary = Color(0xFFCCC2DC),
    surface = Color(0xFF1C1B1F),
    background = Color(0xFF1C1B1F),
)

private val LightColorScheme = lightColorScheme(
    primary = Color(0xFF6650A4),
    onPrimary = Color(0xFFFFFFFF),
    // ...
)

@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme

    MaterialTheme(
        colorScheme = colorScheme,
        content = content
    )
}

// Elevation tonal overlay (автоматически в M3)
Surface(
    tonalElevation = 3.dp  // немного осветляет surface в тёмной теме
) { ... }
```

**Pitfalls:**
- Тёмная тема ≠ инвертирование — `primary` в тёмной теме светлее чем в светлой (P80 вместо P40)
- Не хардкодь белый/чёрный цвет — используй `onSurface`, `onBackground`
- `tonalElevation` работает только если цвет Surface — тёмный (в светлой теме эффект минимален)
- Картинки и иллюстрации в тёмной теме остаются как есть — не затемняй их автоматически

**Connections:**
- [[Темы-Light-Dark-Dynamic-Color]] — полная реализация смены тем в Compose
- [[Material-Color-System]] — светлая и тёмная цветовые схемы
- [[MaterialTheme]] — применение схемы
