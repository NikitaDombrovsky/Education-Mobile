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

# LazyColumn и LazyRow

**Concept:**
Компоненты для эффективного отображения длинных списков. В отличие от `Column`/`Row`, которые создают **все** элементы сразу, lazy-версии создают только те, что **видны на экране** в данный момент. Аналог `RecyclerView`, но требует значительно меньше кода.

**Mechanism:**
- Элементы создаются и уничтожаются по мере прокрутки — минимум памяти и нагрузки на UI
- Содержимое задаётся через специальный **DSL** (не обычный цикл for)
- `LazyColumn` — вертикальная прокрутка, `LazyRow` — горизонтальная
- Внутри одного блока можно смешивать разные типы элементов (заголовок, реклама, карточка)

**Code Snippet:**
```kotlin
// Базовый список
LazyColumn(
    modifier = Modifier.fillMaxSize(),
    contentPadding = PaddingValues(16.dp),     // отступы вокруг всего списка
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    // Одиночный элемент (заголовок)
    item {
        Text("Заголовок", style = MaterialTheme.typography.headlineMedium)
    }

    // Коллекция с ключами
    items(
        items = userList,
        key = { user -> user.id }  // важно для анимаций и оптимизации
    ) { user ->
        UserCard(user = user)
    }

    // Ещё один одиночный элемент (футер)
    item {
        Text("Конец списка")
    }
}

// Горизонтальный список
LazyRow(
    horizontalArrangement = Arrangement.spacedBy(12.dp)
) {
    items(categoryList, key = { it.id }) { category ->
        CategoryChip(category)
    }
}

// Управление прокруткой
val listState = rememberLazyListState()

LazyColumn(state = listState) {
    items(items) { item -> ItemRow(item) }
}

// Вернуться к началу по кнопке
val scope = rememberCoroutineScope()
Button(onClick = {
    scope.launch { listState.animateScrollToItem(0) }
}) {
    Text("Наверх")
}
```

**Pitfalls:**
- `key` — **обязателен** для корректной работы анимаций вставки/удаления и предотвращения лишних рекомпозиций при изменении порядка
- Передавай **immutable-коллекции** и `data class` с `val`-полями — это позволяет Compose эффективно пропускать рекомпозицию неизменённых элементов
- Никаких тяжёлых вычислений внутри элементов — они вызываются каждый раз, когда элемент появляется в зоне видимости
- `Modifier.animateItemPlacement()` на элементе — автоматическая анимация при его перемещении в списке

**Connections:**
- [[Column-Row-Box]] — простые контейнеры, когда список короткий и известен заранее
- [[remember-mutableStateOf]] — `rememberLazyListState` хранит позицию прокрутки
- [[Рекомпозиция]] — key и стабильные типы напрямую влияют на количество рекомпозиций
