---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
  - Библиотеки
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Coil — загрузка изображений в Compose

**Concept:**
Coil (Coroutines Image Loader) — современная библиотека загрузки изображений на Kotlin с корутинами. Автоматическое кэширование, поддержка KMP. Основной компонент для Compose — `AsyncImage`.

**Mechanism:**
- `AsyncImage` — асинхронная загрузка из сети/файла
- `ImageRequest` — тонкая настройка: crossfade, transformations, headers
- Автоматический memory cache + disk cache
- Поддержка форматов: JPEG, PNG, WebP, GIF, SVG (с расширением)

**Code Snippet:**
```kotlin
// build.gradle.kts
implementation("io.coil-kt.coil3:coil-compose:3.x.x")
implementation("io.coil-kt.coil3:coil-network-okhttp:3.x.x") // для сети

// Базовый AsyncImage
AsyncImage(
    model = "https://example.com/photo.jpg",
    contentDescription = "Фото пользователя",
    modifier = Modifier
        .size(60.dp)
        .clip(CircleShape),
    contentScale = ContentScale.Crop
)

// С ImageRequest — полная настройка
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(user.avatarUrl)
        .crossfade(true)                   // плавное появление
        .crossfade(300)                    // или с длительностью (мс)
        .placeholder(R.drawable.ic_avatar) // пока грузится
        .error(R.drawable.ic_error)        // при ошибке
        .build(),
    contentDescription = "Аватар ${user.name}",
    placeholder = painterResource(R.drawable.ic_avatar),
    error = painterResource(R.drawable.ic_broken_image),
    modifier = Modifier.size(48.dp)
)

// SubcomposeAsyncImage — кастомные состояния загрузки
SubcomposeAsyncImage(
    model = imageUrl,
    contentDescription = null
) {
    when (painter.state) {
        is AsyncImagePainter.State.Loading -> CircularProgressIndicator()
        is AsyncImagePainter.State.Error -> Icon(Icons.Default.BrokenImage, null)
        else -> SubcomposeAsyncImageContent()
    }
}

// rememberAsyncImagePainter — для non-Image composables
val painter = rememberAsyncImagePainter(
    model = ImageRequest.Builder(LocalContext.current)
        .data(imageUrl)
        .size(Size.ORIGINAL)
        .build()
)
Image(
    painter = painter,
    contentDescription = null,
    modifier = Modifier.fillMaxWidth()
)
```

**Pitfalls:**
- `contentDescription = null` допустимо для декоративных изображений, но обязательно для смысловых
- Без `contentScale = ContentScale.Crop` изображение может деформироваться
- `placeholder` через `ImageRequest.Builder` И как отдельный параметр — конфликт; используй один способ
- Большие изображения без явного `Modifier.size(...)` → загружаются в полном разрешении (память!)

**Connections:**
- [[Coroutines]] — Coil использует корутины под капотом
- [[Networking]] — Coil использует OkHttp для сетевых запросов
