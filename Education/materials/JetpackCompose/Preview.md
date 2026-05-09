---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
  - Kotlin
  - Инструменты
created_at: 2026-04-23
updated_at: 2026-04-23
---

# @Preview

**Concept:**
Аннотация для визуализации Composable-функций прямо в Android Studio — без запуска эмулятора или устройства. Позволяет мгновенно видеть изменения UI в режиме Live Edit.

**Mechanism:**
- Ставится над `@Composable`-функцией, которая **не принимает обязательных параметров**
- Отображается во вкладке «Split» или «Design» в Android Studio
- При сборке релиза R8 **вырезает** все `@Preview`-функции — на размер APK не влияют
- Одну функцию можно пометить **несколькими** `@Preview` с разными параметрами

**Ключевые параметры аннотации:**

| Параметр | Назначение |
|---|---|
| `showBackground` | Показать фон под компонентом |
| `uiMode` | Светлая / тёмная тема |
| `fontScale` | Проверка масштаба шрифта |
| `locale` | Проверка локализации |
| `device` | Тип устройства (телефон, планшет, landscape) |

**Специальные режимы в IDE:**
- **UI Check Mode** — автоматически генерирует варианты для разных экранов, контрастности и нарушений цветового зрения, подсвечивает проблемы доступности
- **Interactive Mode** — нажимать кнопки и проверять жесты прямо в IDE
- **Run on Device** — запустить конкретный preview на эмуляторе одним кликом

**Code Snippet:**
```kotlin
// Базовый preview
@Preview(showBackground = true)
@Composable
private fun GreetingPreview() {
    Greeting(name = "Никита")
}

// Несколько preview — светлая и тёмная тема
@Preview(showBackground = true, uiMode = UI_MODE_NIGHT_NO, name = "Light")
@Preview(showBackground = true, uiMode = UI_MODE_NIGHT_YES, name = "Dark")
@Composable
private fun GreetingThemePreview() {
    AppTheme {
        Greeting(name = "Никита")
    }
}

// Preview с разными масштабами шрифта
@Preview(fontScale = 1f, name = "Normal font")
@Preview(fontScale = 1.5f, name = "Large font")
@Composable
private fun GreetingFontPreview() {
    Greeting(name = "Никита")
}
```

**Pitfalls:**
- Функция должна быть `private` — чтобы не загрязнять публичный API компонента
- Если компонент требует параметры — оберни его в отдельную preview-функцию с тестовыми данными
- `@Preview` не заменяет тестирование — это инструмент дизайна и документирования

**Connections:**
- [[Composable-функция]] — что именно preview визуализирует
- [[Темы-Light-Dark]] — оборачивай preview в `AppTheme` для корректного отображения
