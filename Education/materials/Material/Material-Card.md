---
created_by: Nikita Dombrosky
sources:
  - Material/components/Card.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Card

**Concept:**
`Card` — контейнер для группировки связанного контента об одном объекте. Три варианта отличаются уровнем акцента: Elevated (тень), Filled (заливка), Outlined (граница).

**Mechanism:**

| Тип | Compose API | Фон | Применение |
|---|---|---|---|
| Elevated | `ElevatedCard` | `colorSurfaceContainerLow` + тень | Выделение на нейтральном фоне |
| Filled | `Card` (default) | `colorSurfaceContainerHighest` | Группировка без акцента |
| Outlined | `OutlinedCard` | `colorSurface` + рамка | Разграничение без фона |

UX-правила:
- Карточки кликабельные — всегда передавать `onClick`
- Рекомендуемый отступ между карточками в списке — 8dp
- Не вкладывать карточки друг в друга

**Code Snippet:**
```kotlin
// Filled Card (по умолчанию)
Card(
    modifier = Modifier
        .fillMaxWidth()
        .padding(8.dp),
    onClick = { /* действие */ }
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("Заголовок", style = MaterialTheme.typography.titleMedium)
        Spacer(Modifier.height(8.dp))
        Text(
            "Вспомогательный текст",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

// Elevated Card
ElevatedCard(
    modifier = Modifier.fillMaxWidth().padding(8.dp),
    onClick = {}
) {
    Text("Elevated Card", modifier = Modifier.padding(16.dp))
}

// Outlined Card
OutlinedCard(
    modifier = Modifier.fillMaxWidth().padding(8.dp),
    onClick = {}
) {
    Text("Outlined Card", modifier = Modifier.padding(16.dp))
}

// Card с медиа
Card(
    modifier = Modifier.fillMaxWidth().padding(8.dp),
    onClick = {}
) {
    AsyncImage(
        model = "https://example.com/image.jpg",
        contentDescription = null,
        modifier = Modifier.fillMaxWidth().height(194.dp),
        contentScale = ContentScale.Crop
    )
    Column(modifier = Modifier.padding(16.dp)) {
        Text("Заголовок", style = MaterialTheme.typography.titleMedium)
        Text(
            "Описание",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}
```

**Pitfalls:**
- `Card` без `onClick` не имеет ripple-анимации и не является интерактивным — всегда указывать `onClick` если карточка кликабельна
- Внутренний padding задаётся вручную через `Modifier.padding` внутри контента — сам `Card` его не добавляет
- Не использовать `Card` как замену `Surface` для статичных блоков — это избыточно

**Connections:**
- [[Card-Surface]] — детальное сравнение Card и Surface
- [[LazyColumn-LazyRow]] — вывод списков карточек
- [[MaterialTheme]] — цвета карточек через `colorScheme.surfaceContainerHighest`
- [[Image-Icon]] — медиа-контент внутри карточки
