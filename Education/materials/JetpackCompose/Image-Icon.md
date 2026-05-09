---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
  - Продвинутый UI (+Compose)
tags:
  - JetpackCompose
  - Kotlin
  - Библиотеки
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Image и Icon

**Concept:**
`Image` — для отображения растровой и векторной графики. `Icon` — для небольших интерфейсных иконок из Material Icons или собственных векторных ресурсов. Оба требуют `contentDescription` для доступности.

**Mechanism:**
Изображения подаются через объект `Painter`. Для локальных ресурсов — `painterResource`, для сетевых — библиотека **Coil** (`rememberAsyncImagePainter`). Без явного `Modifier.size()` изображение может занять всё доступное пространство.

**Code Snippet:**
```kotlin
// Локальный ресурс
Image(
    painter = painterResource(R.drawable.avatar),
    contentDescription = "Аватар пользователя",
    modifier = Modifier
        .size(64.dp)
        .clip(CircleShape),
    contentScale = ContentScale.Crop
)

// Декоративное изображение (не нужно TalkBack)
Image(
    painter = painterResource(R.drawable.banner),
    contentDescription = null,
    modifier = Modifier.fillMaxWidth()
)

// Сетевое изображение через Coil
// implementation("io.coil-kt:coil-compose:x.x.x")
Image(
    painter = rememberAsyncImagePainter(
        model = "https://example.com/photo.jpg"
    ),
    contentDescription = "Фото профиля",
    modifier = Modifier
        .size(100.dp)
        .clip(RoundedCornerShape(8.dp))
)

// AsyncImage — более удобный API Coil
AsyncImage(
    model = user.avatarUrl,
    contentDescription = null,
    modifier = Modifier.size(56.dp).clip(CircleShape),
    contentScale = ContentScale.Crop,
    placeholder = painterResource(R.drawable.placeholder),
    error = painterResource(R.drawable.error_icon)
)

// Icon — Material иконки
Icon(
    imageVector = Icons.Default.Favorite,
    contentDescription = "В избранное",
    tint = MaterialTheme.colorScheme.primary
)

// Icon из ресурса
Icon(
    painter = painterResource(R.drawable.ic_custom),
    contentDescription = "Кастомная иконка"
)
```

**ContentScale — варианты масштабирования:**

| Значение | Поведение |
|---|---|
| `Crop` | Заполняет область, обрезает лишнее |
| `Fit` | Вписывает целиком, могут быть пустые поля |
| `FillBounds` | Растягивает до границ без сохранения пропорций |
| `Inside` | Как Fit, но не увеличивает маленькие изображения |
| `None` | Исходный размер без масштабирования |

**Pitfalls:**
- Всегда указывай `Modifier.size()` — без него изображение займёт всё доступное место
- `clip(CircleShape)` до `border()` — иначе рамка не обрежется по кругу
- `contentDescription = null` допустим только для декоративных изображений, не несущих смысла
- Coil кэширует изображения автоматически — не нужно управлять кэшем вручную

**Connections:**
- [[Modifier-основы]] — `clip`, `border`, `size`
- [[Accessibility-в-Compose]] — `contentDescription` для TalkBack
