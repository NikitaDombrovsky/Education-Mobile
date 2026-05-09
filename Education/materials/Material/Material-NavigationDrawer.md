---
created_by: Nikita Dombrosky
sources:
  - Material/components/NavigationDrawer.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — NavigationDrawer

**Concept:**
Навигационный ящик предоставляет доступ к разделам приложения. Бывает двух типов: стандартный (сосуществует с контентом) и модальный (перекрывает контент с затемнением). На мобильных устройствах рекомендован модальный тип.

**Mechanism:**

| Тип | Compose M3 | Применение |
|---|---|---|
| Modal (модальный) | `ModalNavigationDrawer` | Мобильные устройства, перекрывает контент |
| Standard (стандартный) | `PermanentNavigationDrawer` | Планшеты и десктоп, сосуществует с контентом |
| Bottom Sheet Drawer | `BottomDrawer` | Альтернатива на мобильных |

Ключевые элементы:
- Контейнер: `colorSurfaceContainerLow`, max-width `280dp`
- Активный элемент: `colorSecondaryContainer` / `colorOnSecondaryContainer`
- Неактивный элемент: `colorOnSurfaceVariant`
- Разделители добавляются автоматически между группами элементов
- Поддерживает Predictive Back

**Code Snippet:**
```kotlin
val drawerState = rememberDrawerState(initialValue = DrawerValue.Closed)
val scope = rememberCoroutineScope()

ModalNavigationDrawer(
    drawerState = drawerState,
    drawerContent = {
        ModalDrawerSheet {
            // Заголовок (опционально)
            Text(
                text = "Моё приложение",
                modifier = Modifier.padding(16.dp),
                style = MaterialTheme.typography.headlineSmall
            )
            HorizontalDivider()
            // Элементы навигации
            NavigationDrawerItem(
                label = { Text("Входящие") },
                selected = true,
                icon = { Icon(Icons.Default.Inbox, contentDescription = null) },
                onClick = { scope.launch { drawerState.close() } }
            )
            NavigationDrawerItem(
                label = { Text("Избранное") },
                selected = false,
                icon = { Icon(Icons.Default.Favorite, contentDescription = null) },
                onClick = { scope.launch { drawerState.close() } }
            )
        }
    }
) {
    // Основной контент экрана
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Входящие") },
                navigationIcon = {
                    IconButton(onClick = { scope.launch { drawerState.open() } }) {
                        Icon(Icons.Default.Menu, contentDescription = "Открыть меню")
                    }
                }
            )
        }
    ) { paddingValues ->
        // Контент
    }
}
```

**Pitfalls:**
- `ModalNavigationDrawer` должен быть корневым элементом экрана — не вкладывай его внутрь `Scaffold`.
- Используй `rememberCoroutineScope()` для открытия/закрытия drawer — операции `drawerState.open()/close()` являются suspend-функциями.
- Не используй `PermanentNavigationDrawer` на мобильных устройствах — он не поддерживает жест смахивания.
- `NavigationDrawerItem` автоматически стилизует активный и неактивный состояния — не переопределяй цвета вручную без необходимости.

**Connections:**
- [[Bottom-Navigation-Drawer]] — нижний навигационный компонент
- [[Navigation-NavController-NavHost]] — навигация между экранами
- [[Scaffold-TopBar]] — Scaffold с TopBar для гамбургер-кнопки
- [[Material-NavigationRail]] — NavigationRail для планшетов
