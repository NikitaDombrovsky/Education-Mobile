---
created_by: Nikita Dombrosky
sources:
  - Material/components/Banner.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Banner

**Concept:**
Banner — информационная полоса, встраиваемая в содержимое страницы (не поверх него). Предназначена для важных, но не критичных сообщений, требующих действия пользователя.

**Mechanism:**

> [TODO: deprecated в M3] Компонент `Banner` отсутствует в официальной библиотеке `androidx.compose.material3`. В Material Design 3 его функцию выполняет компонент **`Snackbar`** (для кратких уведомлений) или кастомный `Card`/`Surface`-блок для встроенных предупреждений.

Актуальные аналоги в M3:

| Сценарий | Компонент M3 |
|---|---|
| Кратковременное уведомление | `Snackbar` |
| Встроенное предупреждение с кнопкой | Кастомный `Surface` + `Row` |
| Критическое сообщение с действием | `AlertDialog` |

UX-правила для замены:
- Если сообщение исчезает само — использовать `Snackbar`
- Если пользователь должен явно закрыть или отреагировать — использовать `AlertDialog`
- Если нужен встроенный баннер в layout — строить вручную на `Surface`

**Code Snippet:**
```kotlin
// Аналог Banner через кастомный Surface
Surface(
    modifier = Modifier.fillMaxWidth(),
    color = MaterialTheme.colorScheme.secondaryContainer,
    tonalElevation = 2.dp
) {
    Row(
        modifier = Modifier.padding(16.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Icon(
            imageVector = Icons.Default.Info,
            contentDescription = null,
            tint = MaterialTheme.colorScheme.onSecondaryContainer
        )
        Spacer(modifier = Modifier.width(12.dp))
        Text(
            text = "Нет подключения к интернету",
            style = MaterialTheme.typography.bodyMedium,
            modifier = Modifier.weight(1f)
        )
        TextButton(onClick = { /* retry */ }) {
            Text("Повторить")
        }
    }
}
```

**Pitfalls:**
- Не пытаться найти `Banner` в `androidx.compose.material3` — его там нет
- Не использовать Snackbar для постоянных сообщений — он автоматически скрывается

**Connections:**
- [[Card-Surface]] — базис для кастомного banner
- [[Column-Row-Box]] — компоновка содержимого баннера
- [[MaterialTheme]] — цвета `secondaryContainer` / `errorContainer` для баннеров
