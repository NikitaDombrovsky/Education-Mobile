---
created_by: Nikita Dombrosky
sources:
  - Material/components/Switch.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Switch

**Concept:**
Switch — переключатель состояния одной настройки (вкл/выкл). Предпочтительный элемент управления для мобильных настроек, изменение применяется немедленно.

**Mechanism:**
Используй Switch когда:
- Нужно мгновенно включить/выключить одну настройку
- Изменение не требует подтверждения

Не используй вместо Checkbox (когда нужен список выборов) или RadioButton (когда нужен выбор одного из нескольких).

Switch поддерживает `thumbContent` — иконку внутри ползунка (M3).

**Code Snippet:**
```kotlin
var checked by remember { mutableStateOf(false) }

// Базовый Switch
Switch(
    checked = checked,
    onCheckedChange = { checked = it }
)

// С иконкой в ползунке (thumbContent)
Switch(
    checked = checked,
    onCheckedChange = { checked = it },
    thumbContent = {
        if (checked) {
            Icon(
                imageVector = Icons.Filled.Check,
                contentDescription = null,
                modifier = Modifier.size(SwitchDefaults.IconSize)
            )
        }
    }
)

// В Row с подписью
Row(
    verticalAlignment = Alignment.CenterVertically,
    modifier = Modifier.fillMaxWidth()
) {
    Text("Уведомления", modifier = Modifier.weight(1f))
    Switch(checked = checked, onCheckedChange = { checked = it })
}
```

**Pitfalls:**
- Switch применяет изменение **немедленно** — не используй для действий требующих подтверждения
- Не заменяй Checkbox на Switch в списках множественного выбора
- `thumbContent` должен быть небольшим — используй `SwitchDefaults.IconSize`

**Connections:**
- [[TextField-CheckBox-RadioButton-Switch]] — сравнение элементов управления
- [[remember-mutableStateOf]] — управление состоянием
- [[Accessibility-в-Compose]] — доступность переключателей
