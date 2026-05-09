---
created_by: Nikita Dombrosky
sources:
  - Material/components/ImageList.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — ImageList

**Concept:**
ImageList — сетка изображений с возможностью разных размеров ячеек. Используется для галерей, каталогов товаров и медиатек.

**Mechanism:**

> [TODO: deprecated в M3] Компонент `ImageList` отсутствует в официальной библиотеке `androidx.compose.material3`. В Compose сетки изображений реализуются через `LazyVerticalGrid` и `LazyHorizontalGrid`.

Подходы в Compose:

| Вариант | API | Описание |
|---|---|---|
| Равномерная сетка | `LazyVerticalGrid(GridCells.Fixed(n))` | Одинаковые ячейки |
| Адаптивная сетка | `LazyVerticalGrid(GridCells.Adaptive(minSize))` | Ширина адаптируется к экрану |
| Staggered (разная высота) | `LazyVerticalStaggeredGrid` | Pinterest-стиль |

**Code Snippet:**
```kotlin
// Стандартная сетка 2 колонки
LazyVerticalGrid(
    columns = GridCells.Fixed(2),
    contentPadding = PaddingValues(8.dp),
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp),
    modifier = Modifier.fillMaxSize()
) {
    items(imageUrls) { url ->
        Card(
            modifier = Modifier.aspectRatio(1f),
            onClick = {}
        ) {
            AsyncImage(
                model = url,
                contentDescription = null,
                modifier = Modifier.fillMaxSize(),
                contentScale = ContentScale.Crop
            )
        }
    }
}

// Адаптивная сетка (мин. ширина ячейки 150dp)
LazyVerticalGrid(
    columns = GridCells.Adaptive(minSize = 150.dp),
    contentPadding = PaddingValues(8.dp),
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    items(photos) { photo ->
        AsyncImage(
            model = photo.url,
            contentDescription = photo.description,
            modifier = Modifier
                .fillMaxWidth()
                .aspectRatio(1f)
                .clip(MaterialTheme.shapes.medium),
            contentScale = ContentScale.Crop
        )
    }
}

// Staggered Grid (разная высота элементов)
LazyVerticalStaggeredGrid(
    columns = StaggeredGridCells.Fixed(2),
    contentPadding = PaddingValues(8.dp),
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalItemSpacing = 8.dp
) {
    items(photos) { photo ->
        AsyncImage(
            model = photo.url,
            contentDescription = null,
            modifier = Modifier
                .fillMaxWidth()
                .wrapContentHeight()
                .clip(MaterialTheme.shapes.medium),
            contentScale = ContentScale.Crop
        )
    }
}
```

**Pitfalls:**
- `LazyVerticalGrid` не поддерживает элементы разной ширины без `span` — использовать `item(span = { GridItemSpan(maxLineSpan) })` для полноширинных элементов
- `aspectRatio(1f)` внутри сетки обязателен для квадратных ячеек — без него высота может быть некорректной
- `LazyVerticalStaggeredGrid` — экспериментальный API (`@ExperimentalFoundationApi`)

**Connections:**
- [[LazyColumn-LazyRow]] — базовые lazy-списки
- [[Image-Icon]] — отображение изображений в ячейках
- [[MaterialTheme]] — `MaterialTheme.shapes.medium` для скругления углов
