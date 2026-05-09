---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Продвинутый UI (+Compose)
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Card и Surface

**Concept:**
`Surface` — низкоуровневый контейнер для задания формы, цвета и тени. `Card` — высокоуровневый Material-компонент на основе `Surface` со скруглёнными углами и тенью по умолчанию. `Card` используется для группировки данных в списках и карточках.

**Mechanism:**

| | `Surface` | `Card` |
|---|---|---|
| Уровень | Низкий (примитив) | Высокий (Material-компонент) |
| По умолчанию | Плоский, без стиля | Скруглённые углы + тень |
| Гибкость | Максимальная | Ограничена Material-гайдлайнами |
| Использование | Базовый строительный блок | Готовые карточки с данными |

**Elevation (тень):** задаёт физический подъём по оси Z. `0.dp` — нет тени. Чем выше значение — тем шире и мягче тень. В Material 3 тень дополняется **tonal elevation** (цветовой оттенок поверхности).

**Code Snippet:**
```kotlin
// Surface — базовый контейнер
Surface(
    modifier = Modifier.fillMaxSize(),
    color = MaterialTheme.colorScheme.background
) {
    // Весь экран на поверхности темы
    ScreenContent()
}

// Card — карточка с данными
Card(
    modifier = Modifier
        .fillMaxWidth()
        .padding(horizontal = 16.dp, vertical = 8.dp),
    shape = RoundedCornerShape(12.dp),
    elevation = CardDefaults.cardElevation(defaultElevation = 4.dp),
    colors = CardDefaults.cardColors(
        containerColor = MaterialTheme.colorScheme.surfaceVariant
    )
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("Заголовок", style = MaterialTheme.typography.titleMedium)
        Spacer(Modifier.height(8.dp))
        Text("Описание", style = MaterialTheme.typography.bodyMedium)
    }
}

// Кликабельная карточка
Card(
    onClick = { navController.navigate("detail/$id") },
    modifier = Modifier.fillMaxWidth()
) {
    ListItem(
        headlineContent = { Text(item.title) },
        supportingContent = { Text(item.subtitle) },
        leadingContent = {
            Icon(Icons.Default.Article, contentDescription = null)
        }
    )
}

// OutlinedCard — с рамкой вместо тени
OutlinedCard(modifier = Modifier.fillMaxWidth()) {
    Text("Контурная карточка", modifier = Modifier.padding(16.dp))
}
```

**Pitfalls:**
- `shape` обрезает контент, но не добавляет внутренних отступов — добавляй `Modifier.padding` внутри
- Контент может выходить за скруглённые углы если нет `padding` внутри контейнера
- В Material 3 `ElevatedCard` имеет тональный оттенок поверхности вместо явной тени — это дизайн-намерение

**Connections:**
- [[MaterialTheme]] — цвета `colorScheme.surface`, `surfaceVariant`
- [[LazyColumn-LazyRow]] — `Card` типично используется как элемент списка
- [[Modifier-основы]] — `shape`, `border`, `elevation`
