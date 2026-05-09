---
created_by: Nikita Dombrosky
sources:
  - Material/components/LoadingIndicator.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — LoadingIndicator

**Concept:**
Компонент для отображения неопределённого ожидания процесса. Анимирует форму индикатора с возможной сменой цвета. Рекомендован как замена `CircularProgressIndicator` в режиме indeterminate, когда переход в determinate-режим не планируется.

**Mechanism:**

| Вариант | Описание | Когда использовать |
|---|---|---|
| Uncontained | Индикатор без контейнера | Встроен в контент |
| Contained | Индикатор в округлом контейнере | Нужен визуально обособленный элемент |

Правила:
- Используй только для **неопределённого** ожидания. Если процесс имеет прогресс — используй `LinearProgressIndicator` / `CircularProgressIndicator`.
- Для доступности задавай `contentDescription`.
- Для Contained-варианта: контраст между цветом индикатора и цветом контейнера должен быть не менее 3:1.

> В Compose M3 нативного `LoadingIndicator` composable пока нет — компонент относится к экспериментальному API Material Components (View). В Compose используй `CircularProgressIndicator` с `strokeWidth` или кастомную анимацию.

**Code Snippet:**
```kotlin
// Стандартный неопределённый индикатор в Compose M3
CircularProgressIndicator(
    modifier = Modifier.semantics { contentDescription = "Загрузка данных" },
    color = MaterialTheme.colorScheme.primary,
    strokeWidth = 4.dp
)

// Линейный неопределённый индикатор
LinearProgressIndicator(
    modifier = Modifier
        .fillMaxWidth()
        .semantics { contentDescription = "Загрузка" },
    color = MaterialTheme.colorScheme.primary,
    trackColor = MaterialTheme.colorScheme.primaryContainer
)
```

**Pitfalls:**
- `LoadingIndicator` как View-компонент не имеет прямого аналога-composable в `androidx.compose.material3` — не путай с `CircularProgressIndicator`.
- Не используй `LoadingIndicator` там, где прогресс можно отобразить точно — это вводит пользователя в заблуждение.
- В режиме Contained убедись в достаточном контрасте контейнера и индикатора.

**Connections:**
- [[Material-ProgressIndicator]] — determinate/indeterminate прогресс-индикаторы с точным значением
- [[Animation-AsState]] — альтернатива для кастомных анимаций загрузки
