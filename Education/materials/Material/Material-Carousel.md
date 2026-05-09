---
created_by: Nikita Dombrosky
sources:
  - Material/components/Carousel.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Carousel

**Concept:**
Carousel — горизонтальный (или вертикальный) прокручиваемый список элементов с масштабирующим эффектом крайних элементов. В Compose M3 реализуется через `HorizontalMultiBrowseCarousel` и другие варианты из `material3`.

**Mechanism:**

| Стратегия | API | Описание |
|---|---|---|
| Multi-browse | `HorizontalMultiBrowseCarousel` | Несколько элементов разного размера, быстрый просмотр |
| Hero | `HorizontalUncontainedCarousel` | Один крупный элемент + подсказка следующего |
| Uncontained | `HorizontalUncontainedCarousel` | Элементы без принудительного изменения размера |

UX-правила:
- Multi-browse — для галерей фото, товаров
- Hero — для медиа-контента (фильмы, музыка)
- Элементы carousel должны быть визуально однородны
- Carousel не заменяет `LazyRow` для функциональных списков — только для медиа-акцентов

**Code Snippet:**
```kotlin
// HorizontalMultiBrowseCarousel (M3 Compose experimental)
val state = rememberCarouselState { 10 }

HorizontalMultiBrowseCarousel(
    state = state,
    modifier = Modifier
        .fillMaxWidth()
        .height(200.dp),
    preferredItemWidth = 186.dp,
    itemSpacing = 8.dp
) { index ->
    val imageResId = imageResIds[index % imageResIds.size]
    Image(
        painter = painterResource(imageResId),
        contentDescription = "Изображение $index",
        modifier = Modifier
            .height(200.dp)
            .maskClip(MaterialTheme.shapes.extraLarge),
        contentScale = ContentScale.Crop
    )
}

// HorizontalUncontainedCarousel (Hero-стиль)
HorizontalUncontainedCarousel(
    state = rememberCarouselState { items.size },
    modifier = Modifier
        .fillMaxWidth()
        .height(250.dp),
    itemWidth = 300.dp,
    itemSpacing = 8.dp
) { index ->
    Image(
        painter = painterResource(items[index].imageRes),
        contentDescription = items[index].title,
        modifier = Modifier
            .height(250.dp)
            .maskClip(MaterialTheme.shapes.extraLarge),
        contentScale = ContentScale.Crop
    )
}
```

**Pitfalls:**
- Carousel API в Compose M3 помечен как `@ExperimentalMaterial3Api` — требует явной opt-in аннотации
- `maskClip` обязателен для получения эффекта скругления/обрезки крайних элементов
- Не устанавливать `itemWidth = match_parent` — это ломает визуальный эффект масштабирования

**Connections:**
- [[LazyColumn-LazyRow]] — альтернатива для функциональных горизонтальных списков
- [[Image-Icon]] — контент элементов carousel
- [[MaterialTheme]] — `MaterialTheme.shapes.extraLarge` для скруглений
