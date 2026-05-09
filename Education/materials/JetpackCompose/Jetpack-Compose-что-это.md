---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Android — Вводная про платформу
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Jetpack Compose — что это и зачем

**Concept:**
Jetpack Compose — современный декларативный UI-фреймворк для Android на Kotlin. Вместо того чтобы описывать *как* изменить экран (`setText`, `setVisibility`), разработчик описывает *что* должно быть на экране для конкретного состояния. UI — это функция от состояния: `UI = f(state)`.

**Mechanism:**
Compose — **отдельная библиотека**, не вшитая в ОС Android. Это позволяет обновлять её независимо от версии системы и использовать новые возможности на старых устройствах.

**Почему заменили View System:**

| Проблема View System | Решение в Compose |
|---|---|
| Виджеты вшиты в ОС → цикл обновления полгода-год | Отдельная библиотека, обновляется независимо |
| Ручная синхронизация состояния (`setText` и т.д.) | Рекомпозиция: фреймворк сам обновляет UI при изменении состояния |
| Наследование → жёсткая связанность (`ImageButton`) | Композиция: UI из маленьких независимых функций |
| Многопроходное измерение → лаги при глубокой вложенности | Однопроходное измерение (single-pass measurement) |
| Разные копии состояния в разных частях экрана | Unidirectional Data Flow: данные вниз, события вверх |

**Code Snippet:**
```kotlin
// Императивный подход (View System) — КАК изменить
textView.text = "Привет"
textView.visibility = View.VISIBLE
button.isEnabled = false

// Декларативный подход (Compose) — ЧТО должно быть на экране
@Composable
fun Greeting(isLoggedIn: Boolean, name: String) {
    if (isLoggedIn) {
        Text(text = "Привет, $name!")
    }
}
```

**Pitfalls:**
- Compose **не заменяет** Activity/Fragment — они по-прежнему точки входа в приложение
- View System и Compose **совместимы**: можно встраивать Compose в XML и XML-вью в Compose
- `@Preview` в IDE работает без запуска эмулятора — это ключевое преимущество для скорости разработки

**Connections:**
- [[Composable-функция]] — основной строительный блок Compose
- [[Рекомпозиция]] — как фреймворк обновляет UI при изменении состояния
- [[Interop-AndroidView]] — встраивание XML-вью в Compose
