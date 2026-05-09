---
created_by: Nikita Dombrosky
sources:
  - Material/components/BadgeDrawable.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Badge

**Concept:**
Badge — небольшой индикатор, отображаемый поверх иконки или другого элемента. Используется для отображения динамической информации: счётчик непрочитанных сообщений, уведомлений или просто точечный маркер.

**Mechanism:**

| Вариант | Описание |
|---|---|
| Без текста | Просто точка — сигнал о новом событии |
| С числом | Число до 999, далее показывается `999+` |
| С произвольным текстом | Короткая метка (например, "New") |

UX-правила:
- Badge располагается в верхнем правом углу якорного элемента (`TOP_END` по умолчанию)
- Использовать только с иконками навигации или action-кнопками
- Не показывать badge, когда информация уже обработана — скрывать его программно
- В Compose badge встроен в `BadgedBox` — обёртку над любым контентом

**Code Snippet:**
```kotlin
// Иконка с badge-счётчиком
BadgedBox(
    badge = {
        Badge {
            Text("99+")
        }
    }
) {
    Icon(
        imageVector = Icons.Default.Email,
        contentDescription = "Сообщения"
    )
}

// Простой точечный badge (без текста)
BadgedBox(
    badge = { Badge() }
) {
    Icon(
        imageVector = Icons.Default.Notifications,
        contentDescription = "Уведомления"
    )
}

// Условный показ badge
val hasNotifications = true
BadgedBox(
    badge = {
        if (hasNotifications) {
            Badge {
                Text("5")
            }
        }
    }
) {
    Icon(Icons.Default.Notifications, contentDescription = null)
}
```

**Pitfalls:**
- `BadgedBox` требует именно `Badge` в слоте `badge`, не произвольный `Text`
- Не забывать `contentDescription` на якорной иконке — badge сам по себе не читается TalkBack без контекста
- Очень длинный текст внутри `Badge` вызывает визуальные артефакты — ограничивать до 3-4 символов

**Connections:**
- [[Bottom-Navigation-Drawer]] — основной контекст применения badge
- [[Scaffold-TopBar]] — badges на action-кнопках TopBar
- [[Image-Icon]] — badge всегда обёртывает иконку через `BadgedBox`
