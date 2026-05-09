---
created_by: Nikita Dombrosky
sources:
  - Material/components/DataTable.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — DataTable

**Concept:**
DataTable — компонент для отображения табличных данных с заголовками колонок, сортировкой и выбором строк.

**Mechanism:**

> [TODO: deprecated в M3] Компонент `DataTable` отсутствует в `androidx.compose.material3`. В Material Android (View) этот компонент также не был завершён. В Compose нет официального DataTable — таблицы строятся вручную.

Подходы для реализации таблиц в Compose:

| Подход | Когда использовать |
|---|---|
| `LazyColumn` + `Row` | Простая таблица с фиксированными колонками |
| Кастомный `Canvas`-рендеринг | Сложные таблицы с виртуализацией |
| Сторонние библиотеки | Готовые решения (например, `compose-table`) |

**Code Snippet:**
```kotlin
// Простая таблица на LazyColumn + Row
@Composable
fun SimpleTable(
    headers: List<String>,
    rows: List<List<String>>
) {
    Column {
        // Заголовок
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .background(MaterialTheme.colorScheme.surfaceVariant)
                .padding(horizontal = 16.dp, vertical = 12.dp)
        ) {
            headers.forEach { header ->
                Text(
                    text = header,
                    style = MaterialTheme.typography.labelLarge,
                    modifier = Modifier.weight(1f)
                )
            }
        }
        HorizontalDivider()
        // Строки
        LazyColumn {
            itemsIndexed(rows) { index, row ->
                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .background(
                            if (index % 2 == 0) MaterialTheme.colorScheme.surface
                            else MaterialTheme.colorScheme.surfaceContainerLow
                        )
                        .padding(horizontal = 16.dp, vertical = 12.dp)
                ) {
                    row.forEach { cell ->
                        Text(
                            text = cell,
                            style = MaterialTheme.typography.bodyMedium,
                            modifier = Modifier.weight(1f)
                        )
                    }
                }
                HorizontalDivider()
            }
        }
    }
}
```

**Pitfalls:**
- Нет официального M3 DataTable — не ждать появления из коробки
- Для больших таблиц с горизонтальным скроллом использовать `horizontalScroll` на `Row`
- Фиксированные ширины колонок через `Modifier.width()` надёжнее, чем `Modifier.weight()` при горизонтальном скролле

**Connections:**
- [[LazyColumn-LazyRow]] — основа для рендеринга строк таблицы
- [[Column-Row-Box]] — компоновка ячеек
- [[Material-Divider]] — разделители между строками
