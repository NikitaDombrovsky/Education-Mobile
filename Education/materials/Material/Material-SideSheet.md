---
created_by: Nikita Dombrosky
sources:
  - Material/components/SideSheet.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — SideSheet

**Concept:**
Side Sheet — поверхность с дополнительным контентом, закреплённая сбоку экрана (обычно справа). Используется для одновременного просмотра основного контента и дополнительных деталей. Не рекомендован для узких экранов (мобильных телефонов).

**Mechanism:**

| Тип | Описание | Аналог в Compose |
|---|---|---|
| Standard | Сосуществует с основным контентом, не блокирует его | Кастомная реализация через `Row` + анимация |
| Modal | Перекрывает контент скримом, блокирует взаимодействие | Кастомный `ModalBottomSheet` / `Dialog` с gravity |
| Coplanar | Сжимает основной контент при раскрытии | Кастомная реализация |

Состояния:
- `EXPANDED` — полностью видим
- `HIDDEN` — скрыт
- `DRAGGING` / `SETTLING` — переходные (не задаются программно)

Цвет контейнера: `colorSurface` (standard) / `colorSurfaceContainerLow` (modal).
Форма: `shapeAppearanceLargeComponent`.
Поддерживает Predictive Back.

> В `androidx.compose.material3` нет нативного `SideSheet` composable. Необходима кастомная реализация.

**Code Snippet:**
```kotlin
// Кастомный SideSheet через AnimatedVisibility + Row
var sheetVisible by remember { mutableStateOf(false) }

Row(modifier = Modifier.fillMaxSize()) {
    // Основной контент
    Box(
        modifier = Modifier
            .weight(if (sheetVisible) 0.6f else 1f)
            .fillMaxHeight()
            .animateContentSize()
    ) {
        // Основной экранный контент
        Button(onClick = { sheetVisible = !sheetVisible }) {
            Text("Открыть панель")
        }
    }

    // SideSheet справа
    AnimatedVisibility(
        visible = sheetVisible,
        enter = slideInHorizontally { it },
        exit = slideOutHorizontally { it }
    ) {
        Surface(
            modifier = Modifier
                .width(320.dp)
                .fillMaxHeight(),
            color = MaterialTheme.colorScheme.surface,
            tonalElevation = 1.dp,
            shape = MaterialTheme.shapes.large.copy(
                topEnd = CornerSize(0.dp),
                bottomEnd = CornerSize(0.dp)
            )
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                Text("Панель деталей", style = MaterialTheme.typography.titleMedium)
                // Контент панели
            }
        }
    }
}
```

**Pitfalls:**
- В Compose M3 нет готового `SideSheet` — нужна кастомная реализация. Используй `AnimatedVisibility` + `slideInHorizontally`.
- Не используй Side Sheet на мобильных телефонах (узкие экраны) — используй `ModalBottomSheet` как альтернативу.
- При Coplanar-паттерне (сжатие контента) используй `animateContentSize()` или `animateFloatAsState` для плавной анимации ширины.
- Для модального режима обязательно добавляй scrim (затемнение) и обработку клика вне панели.

**Connections:**
- [[Bottom-Navigation-Drawer]] — модальный вариант снизу для мобильных
- [[AnimatedVisibility-AnimatedContent-Crossfade]] — анимация появления/скрытия
- [[Material-NavigationDrawer]] — боковая навигация (слева)
