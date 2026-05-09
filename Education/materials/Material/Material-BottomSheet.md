---
created_by: Nikita Dombrosky
sources:
  - Material/components/BottomSheet.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — BottomSheet

**Concept:**
Bottom Sheet — панель, появляющаяся снизу экрана. Существует в двух режимах: модальный (блокирует основной контент) и стандартный (сосуществует с основным контентом).

**Mechanism:**

| Тип | Compose API | Сценарий |
|---|---|---|
| Modal | `ModalBottomSheet` | Выбор из списка, дополнительные настройки |
| Standard (persistent) | `BottomSheetScaffold` | Постоянный нижний блок (карты, плееры) |

Состояния Modal:
- `Hidden` → `PartiallyExpanded` → `Expanded`

Состояния Standard (`SheetState`):
- `Collapsed` (peek height) → `HalfExpanded` → `Expanded`

**Code Snippet:**
```kotlin
// Modal Bottom Sheet
var showSheet by remember { mutableStateOf(false) }

if (showSheet) {
    ModalBottomSheet(
        onDismissRequest = { showSheet = false }
    ) {
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp)
        ) {
            Text("Заголовок", style = MaterialTheme.typography.titleLarge)
            Spacer(Modifier.height(8.dp))
            Text("Содержимое панели")
            Spacer(Modifier.height(16.dp))
            Button(
                onClick = { showSheet = false },
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("Подтвердить")
            }
            // Нижний отступ для навигационной панели
            Spacer(Modifier.windowInsetsBottomHeight(WindowInsets.navigationBars))
        }
    }
}

// Standard (Persistent) Bottom Sheet
val scaffoldState = rememberBottomSheetScaffoldState()

BottomSheetScaffold(
    scaffoldState = scaffoldState,
    sheetContent = {
        Text("Контент нижней панели", modifier = Modifier.padding(16.dp))
    },
    sheetPeekHeight = 64.dp
) { paddingValues ->
    // Основной контент
}
```

**Pitfalls:**
- В `ModalBottomSheet` обязательно добавлять `Spacer` с `WindowInsets.navigationBars` в конце контента — иначе контент перекрывается системной навигацией
- Скроллируемый контент внутри sheet нужно оборачивать в `LazyColumn` — обычный `Column` со скроллом конфликтует с drag-жестом
- Не вызывать `ModalBottomSheet` напрямую без проверки `sheetState` — может привести к визуальным глюкам

**Connections:**
- [[Scaffold-TopBar]] — `BottomSheetScaffold` как альтернативный Scaffold
- [[LazyColumn-LazyRow]] — для скроллируемого контента внутри sheet
- [[remember-mutableStateOf]] — управление видимостью sheet
