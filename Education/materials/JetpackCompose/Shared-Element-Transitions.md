---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Shared Element Transitions

**Concept:**
Shared Element Transition — анимация, при которой элемент визуально «перелетает» с одного экрана на другой (например, фото из списка в детальный экран). В Compose реализован через `SharedTransitionLayout` + модификаторы `sharedElement` / `sharedBounds`. Доступен с Compose 1.7+ / Navigation 2.8+.

[TODO: Требуется уточнение] — источники не покрывают эту тему. Данные основаны на официальном API Material 3.

**Mechanism:**
- `SharedTransitionLayout` — обёртка, которая координирует анимации между composable
- `sharedElement(state, animatedVisibilityScope)` — анимирует **точный элемент** (одинакового типа и размера на обоих экранах): иконки, аватары
- `sharedBounds(state, animatedVisibilityScope)` — анимирует **контейнер** с трансформацией размера: карточка → экран
- `rememberSharedContentState(key)` — ключ связывает элементы на разных экранах. Ключи должны совпадать
- Работает в связке с `AnimatedVisibility` или `NavHost`

**Code Snippet:**
```kotlin
// Полный пример: список → детальный экран
@Composable
fun SharedElementDemo() {
    var showDetail by remember { mutableStateOf(false) }

    SharedTransitionLayout {
        AnimatedContent(targetState = showDetail, label = "shared_transition") { isDetail ->
            if (!isDetail) {
                // Экран списка
                Card(
                    onClick = { showDetail = true },
                    modifier = Modifier.sharedBounds(
                        sharedContentState = rememberSharedContentState(key = "card"),
                        animatedVisibilityScope = this@AnimatedContent
                    )
                ) {
                    Row {
                        AsyncImage(
                            model = "https://example.com/photo.jpg",
                            contentDescription = null,
                            modifier = Modifier
                                .size(64.dp)
                                .sharedElement(
                                    state = rememberSharedContentState(key = "image"),
                                    animatedVisibilityScope = this@AnimatedContent
                                )
                        )
                        Text("Заголовок")
                    }
                }
            } else {
                // Детальный экран
                Column(
                    modifier = Modifier.sharedBounds(
                        sharedContentState = rememberSharedContentState(key = "card"),
                        animatedVisibilityScope = this@AnimatedContent
                    )
                ) {
                    AsyncImage(
                        model = "https://example.com/photo.jpg",
                        contentDescription = null,
                        modifier = Modifier
                            .fillMaxWidth()
                            .height(300.dp)
                            .sharedElement(
                                state = rememberSharedContentState(key = "image"),
                                animatedVisibilityScope = this@AnimatedContent
                            )
                    )
                    Text("Полное описание...")
                    Button(onClick = { showDetail = false }) { Text("Назад") }
                }
            }
        }
    }
}

// Интеграция с Navigation
// В NavHost каждый composable получает AnimatedContentScope
NavHost(navController, startDestination = "list") {
    composable("list") {
        // this — AnimatedContentScope
        SharedTransitionLayout {
            ListScreen(
                onItemClick = { id -> navController.navigate("detail/$id") },
                animatedVisibilityScope = this@composable
            )
        }
    }
    composable("detail/{id}") {
        SharedTransitionLayout {
            DetailScreen(animatedVisibilityScope = this@composable)
        }
    }
}
```

**Pitfalls:**
- Ключи `rememberSharedContentState(key = ...)` должны **точно совпадать** на обоих экранах — иначе анимация не сработает
- `sharedElement` — для элементов **одного типа и размера** (иконки, аватары). `sharedBounds` — для контейнеров с изменением размера
- `animatedVisibilityScope` нельзя передать за пределы `SharedTransitionLayout` / `AnimatedContent`
- При интеграции с Navigation — `SharedTransitionLayout` должен оборачивать весь `NavHost`, а не отдельные экраны
- Фича стабилизирована в Compose 1.7+ — в более ранних версиях доступна как experimental API (`@ExperimentalSharedTransitionApi`)

**Connections:**
- [[AnimatedVisibility-AnimatedContent-Crossfade]] — AnimatedContent как основа для Shared Element
- [[Navigation-NavController-NavHost]] — интеграция переходов с навигационным графом
- [[animate-AsState]] — базовые анимации значений
