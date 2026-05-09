---
created_by: Nikita Dombrosky
sources:
  - Material/components/Divider.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Divider

**Concept:**
`HorizontalDivider` / `VerticalDivider` — тонкая линия-разделитель для визуального разграничения контента. Декоративный элемент без семантики.

**Mechanism:**

| API | Направление | Применение |
|---|---|---|
| `HorizontalDivider` | Горизонтальная линия | Между строками списка, секциями |
| `VerticalDivider` | Вертикальная линия | Между колонками, в Row |

Параметры:
- `thickness` — толщина (по умолчанию `1.dp`)
- `color` — цвет (по умолчанию `MaterialTheme.colorScheme.outlineVariant`)
- `modifier` — `padding` для создания inset-эффекта

UX-правила:
- Использовать только когда whitespace недостаточно для разграничения
- Inset-вариант (с отступом слева) — для списков с иконками или аватарами
- Не использовать divider как бордер — для этого есть `OutlinedCard` / `Border`

**Code Snippet:**
```kotlin
// Полноширинный горизонтальный divider
HorizontalDivider()

// С кастомными параметрами
HorizontalDivider(
    modifier = Modifier.padding(horizontal = 16.dp),
    thickness = 1.dp,
    color = MaterialTheme.colorScheme.outlineVariant
)

// Inset divider (например, после строки списка с иконкой)
HorizontalDivider(
    modifier = Modifier.padding(start = 72.dp) // 56dp иконка + 16dp padding
)

// Вертикальный divider в Row
Row(
    modifier = Modifier.height(48.dp),
    verticalAlignment = Alignment.CenterVertically
) {
    Text("Слева")
    VerticalDivider(
        modifier = Modifier.padding(horizontal = 8.dp)
    )
    Text("Справа")
}

// Divider между секциями в LazyColumn
LazyColumn {
    item { SectionHeader("Раздел 1") }
    items(section1Items) { item ->
        ListItem(headlineContent = { Text(item) })
    }
    item { HorizontalDivider() }
    item { SectionHeader("Раздел 2") }
    items(section2Items) { item ->
        ListItem(headlineContent = { Text(item) })
    }
}
```

**Pitfalls:**
- В Compose M3 `Divider` переименован в `HorizontalDivider` — старое название deprecated
- `VerticalDivider` требует родителя с явной высотой — без `height` он не виден
- Не использовать `Spacer` с высотой как замену divider — это разные вещи (пространство vs линия)

**Connections:**
- [[LazyColumn-LazyRow]] — divider между элементами списка
- [[Column-Row-Box]] — `VerticalDivider` внутри `Row`
- [[Material-List]] — divider в компоненте `ListItem`
