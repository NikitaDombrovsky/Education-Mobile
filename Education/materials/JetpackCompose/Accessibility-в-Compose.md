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

# Accessibility в Compose

**Concept:**
Доступность в Compose строится на **семантическом дереве** — параллельной структуре, которая описывает UI для TalkBack и других assistive-технологий. Compose автоматически генерирует базовую семантику для стандартных компонентов. Разработчик дополняет её через `Modifier.semantics { }`.

**Mechanism:**
Compose маппит семантическое дерево в `AccessibilityNodeInfo` — формат, понятный системе Android. TalkBack читает узлы по умолчанию **слева направо, сверху вниз**. Порядок переопределяется через `isTraversalGroup` и `traversalIndex`.

**Code Snippet:**
```kotlin
// contentDescription — описание для иконок и изображений
Icon(
    imageVector = Icons.Default.Favorite,
    contentDescription = "Добавить в избранное" // обязательно для иконок без текста
)

// role — тип элемента
Box(
    modifier = Modifier
        .clickable { }
        .semantics { role = Role.Button }
)

// stateDescription — описание текущего состояния
var isExpanded by remember { mutableStateOf(false) }
Box(
    modifier = Modifier
        .clickable { isExpanded = !isExpanded }
        .semantics {
            stateDescription = if (isExpanded) "Свёрнуто" else "Развёрнуто"
            role = Role.Button
        }
)

// heading — заголовок для быстрой навигации TalkBack
Text(
    text = "Настройки аккаунта",
    modifier = Modifier.semantics { heading() }
)

// onClickLabel — подсказка к действию
Modifier.clickable(
    onClickLabel = "Открыть профиль пользователя"
) { }

// mergeDescendants — объединить дочерние узлы в один
// (TalkBack читает их как единый блок)
Row(
    modifier = Modifier.semantics(mergeDescendants = true) { }
) {
    Icon(Icons.Default.Star, contentDescription = null)
    Text("4.8 из 5")
}

// clearAndSetSemantics — скрыть элемент от TalkBack
Box(
    modifier = Modifier.clearAndSetSemantics { }
) {
    // Декоративный элемент — TalkBack его пропустит
    Icon(Icons.Default.Circle, contentDescription = null)
}

// Кастомный порядок обхода (traversalGroup + traversalIndex)
Column {
    Box(
        modifier = Modifier.semantics {
            isTraversalGroup = true // группируем содержимое
        }
    ) {
        Text(
            "Читать последним",
            modifier = Modifier.semantics { traversalIndex = 1f }
        )
        Text(
            "Читать первым",
            modifier = Modifier.semantics { traversalIndex = -1f } // отрицательный = раньше
        )
    }
}

// liveRegion — озвучка при изменении без взаимодействия пользователя
var status by remember { mutableStateOf("Загрузка...") }
Text(
    text = status,
    modifier = Modifier.semantics {
        liveRegion = LiveRegionMode.Polite // дождётся окончания текущей озвучки
        // LiveRegionMode.Assertive — прервёт текущую озвучку
    }
)

// customActions — действия в контекстном меню TalkBack
Box(
    modifier = Modifier.semantics {
        customActions = listOf(
            CustomAccessibilityAction("Поделиться") { share(); true },
            CustomAccessibilityAction("Удалить") { delete(); true }
        )
    }
)
```

**Pitfalls:**
- Иконки без `contentDescription` — TalkBack пропустит их молча. Если иконка декоративная — передай `null`
- `mergeDescendants = true` объединяет **всю** семантику вложенных элементов — проверь что ничего лишнего не попало
- `clearAndSetSemantics { }` полностью очищает семантику, включая семантику потомков
- `traversalIndex` работает только внутри `isTraversalGroup = true` контейнера
- `liveRegion` на часто меняющихся элементах (таймер) будет постоянно прерывать TalkBack — раздражает пользователей

**Connections:**
- [[UI-Testing-в-Compose]] — то же семантическое дерево используется в тестах
- [[Modifier-продвинутый]] — семантические модификаторы часть Modifier API
- [[Image-Icon]] — contentDescription для изображений
