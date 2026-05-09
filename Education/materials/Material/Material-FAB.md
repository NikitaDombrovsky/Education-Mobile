---
created_by: Nikita Dombrosky
sources:
  - Material/components/FloatingActionButton.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Floating Action Button (FAB)

**Concept:**
FAB — плавающая кнопка основного действия экрана. Всегда содержит иконку и располагается поверх контента. Один из самых акцентных элементов UI.

**Mechanism:**

| Тип | Compose API | Размер | Когда использовать |
|---|---|---|---|
| Regular | `FloatingActionButton` | 56dp | Стандартный FAB |
| Small | `SmallFloatingActionButton` | 40dp | Компактные экраны |
| Large | `LargeFloatingActionButton` | 96dp | Крупные экраны, планшеты |
| Extended | `ExtendedFloatingActionButton` | 56dp высота | Когда нужна текстовая метка |

Цветовые варианты (через `containerColor`):
- Primary: `FloatingActionButtonDefaults.containerColor` → `colorPrimaryContainer`
- Secondary: `colorSecondaryContainer`
- Tertiary: `colorTertiaryContainer`
- Surface: `colorSurfaceContainerHigh`

UX-правила:
- Один FAB на экран — это главное действие
- Extended FAB — только когда текст добавляет контекст (не просто "+" → "Добавить задачу")
- FAB прячется при скролле вниз, появляется при скролле вверх

**Code Snippet:**
```kotlin
// Regular FAB в Scaffold
Scaffold(
    floatingActionButton = {
        FloatingActionButton(onClick = { /* добавить */ }) {
            Icon(Icons.Default.Add, contentDescription = "Добавить")
        }
    },
    floatingActionButtonPosition = FabPosition.End // или Center
) { paddingValues ->
    // контент
}

// Small FAB
SmallFloatingActionButton(onClick = {}) {
    Icon(Icons.Default.Edit, contentDescription = "Редактировать")
}

// Large FAB
LargeFloatingActionButton(onClick = {}) {
    Icon(Icons.Default.Add, contentDescription = "Добавить", modifier = Modifier.size(36.dp))
}

// Extended FAB (с текстом)
ExtendedFloatingActionButton(
    onClick = { /* действие */ },
    icon = { Icon(Icons.Default.Add, contentDescription = null) },
    text = { Text("Новая задача") }
)

// Extended FAB, схлопывающийся при скролле
val listState = rememberLazyListState()
val expanded by remember {
    derivedStateOf { listState.firstVisibleItemIndex == 0 }
}

ExtendedFloatingActionButton(
    onClick = {},
    expanded = expanded,
    icon = { Icon(Icons.Default.Add, contentDescription = null) },
    text = { Text("Добавить") }
)
```

**Pitfalls:**
- FAB размещается в слоте `floatingActionButton` у `Scaffold`, а не через `Modifier` — иначе он перекрывает контент
- `LargeFloatingActionButton` — иконка 36dp (не стандартные 24dp)
- Не использовать FAB для деструктивных действий (удалить) — только для созидательных

**Connections:**
- [[Scaffold-TopBar]] — FAB размещается в `Scaffold`
- [[Material-BottomAppBar]] — FAB может быть встроен в BottomAppBar
- [[Image-Icon]] — иконка внутри FAB
