---
created_by: Nikita Dombrosky
sources:
  - Material/components/Snackbar.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Snackbar

**Concept:**
Snackbar — кратковременное сообщение в нижней части экрана, информирующее пользователя о результате действия. Может содержать одну кнопку для отмены или перехода. Не блокирует UI.

**Mechanism:**

| Параметр | Значение |
|---|---|
| Позиция | Нижняя часть экрана (выше bottom nav) |
| Продолжительность | `Short` (~4s), `Long` (~10s), `Indefinite` |
| Действие | Одна текстовая кнопка |
| Контейнер | `colorSurfaceInverse` |
| Текст | `colorOnSurfaceInverse` |
| Кнопка действия | `colorPrimaryInverse` |

В Compose M3 Snackbar управляется через `SnackbarHostState` + `SnackbarHost` в `Scaffold`. Очередь сообщений обрабатывается автоматически.

**Code Snippet:**
```kotlin
val snackbarHostState = remember { SnackbarHostState() }
val scope = rememberCoroutineScope()

Scaffold(
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { paddingValues ->
    Column(modifier = Modifier.padding(paddingValues)) {
        Button(onClick = {
            scope.launch {
                val result = snackbarHostState.showSnackbar(
                    message = "Файл удалён",
                    actionLabel = "Отменить",
                    duration = SnackbarDuration.Long
                )
                if (result == SnackbarResult.ActionPerformed) {
                    // Пользователь нажал "Отменить"
                }
            }
        }) {
            Text("Удалить файл")
        }
    }
}
```

**Pitfalls:**
- `showSnackbar` — suspend-функция, запускай только через `rememberCoroutineScope()`, не в `onClick` напрямую.
- `SnackbarHostState` хранит очередь: одновременно отображается только одно сообщение, новые вытесняют предыдущие.
- Не показывай Snackbar для критических ошибок — используй `AlertDialog`. Snackbar для коротких информационных сообщений.
- При `SnackbarDuration.Indefinite` Snackbar остаётся до явного dismiss или ActionPerformed — обязательно обрабатывай.
- Snackbar должен располагаться выше `BottomNavigation` — это происходит автоматически при использовании `Scaffold`.

**Connections:**
- [[Scaffold-TopBar]] — интеграция SnackbarHost в Scaffold
- [[Material-AlertDialog]] — для критических сообщений, требующих решения
