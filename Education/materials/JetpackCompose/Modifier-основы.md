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

# Modifier — основы

**Concept:**
`Modifier` — объект для декорирования и изменения поведения Composable-функций. Задаёт размеры, отступы, фон, кликабельность, семантику и многое другое. Работает как **цепочка трансформаций**: каждый вызов возвращает новый объект, не изменяя предыдущий.

**Mechanism:**
По Compose API Guidelines, `modifier` должен быть **первым опциональным параметром** функции со значением `Modifier` по умолчанию. Это позволяет вызывающему коду легко декорировать любой компонент снаружи.

**Порядок модификаторов критически важен** — они применяются последовательно слева направо (сверху вниз). Итоговый результат зависит от порядка цепочки.

**Code Snippet:**
```kotlin
// Базовое использование
Text(
    text = "Привет",
    modifier = Modifier
        .padding(16.dp)
        .background(Color.LightGray)
        .clickable { /* обработка нажатия */ }
)

// Пример влияния порядка: padding до clickable
// → кликабельна только внутренняя область (без отступов)
Modifier.padding(16.dp).clickable { }

// padding после clickable
// → отступы входят в кликабельную зону
Modifier.clickable { }.padding(16.dp)

// Пример влияния порядка: background и padding
Modifier
    .background(Color.Red)  // фон занимает всю область ДО padding
    .padding(16.dp)          // затем добавляется отступ внутри

Modifier
    .padding(16.dp)          // сначала отступ
    .background(Color.Red)  // фон только внутри отступа
```

**Основные категории модификаторов:**

**Размер и позиция:**
```kotlin
Modifier.size(100.dp)                   // ширина и высота
Modifier.width(200.dp).height(50.dp)    // раздельно
Modifier.fillMaxSize()                  // занять всё доступное
Modifier.fillMaxWidth(fraction = 0.5f)  // половина ширины
Modifier.padding(16.dp)                 // отступ со всех сторон
Modifier.padding(horizontal = 16.dp, vertical = 8.dp)
Modifier.offset(x = 8.dp, y = 4.dp)    // смещение без влияния на соседей
Modifier.weight(1f)                     // вес внутри Row/Column
```

**Визуальные эффекты:**
```kotlin
Modifier.background(Color.Blue, shape = RoundedCornerShape(8.dp))
Modifier.border(2.dp, Color.Black, CircleShape)
Modifier.clip(CircleShape)              // обрезка по форме
Modifier.alpha(0.5f)                    // прозрачность
Modifier.graphicsLayer { rotationZ = 45f } // поворот, тень, масштаб
```

**Интерактивность:**
```kotlin
Modifier.clickable { viewModel.onItemClick() }
Modifier.clickable(
    interactionSource = remember { MutableInteractionSource() },
    indication = null  // убрать ripple-эффект
) { }
Modifier.horizontalScroll(rememberScrollState()) // прокрутка
```

**Семантика (для TalkBack и тестов):**
```kotlin
Modifier.semantics { contentDescription = "Кнопка отправки" }
Modifier.clearAndSetSemantics { contentDescription = "Своё описание" }
```

**Pitfalls:**
- `clip` перед `offset` — обрезает смещённый элемент. `offset` перед `clip` — нет
- Лямбда-версии модификаторов (`offset { }`, `drawBehind { }`) читают состояние только на этапе layout/draw, **минуя рекомпозицию** — используй их для анимаций и производительности
- `Modifier` — immutable, все методы возвращают новый объект

**Connections:**
- [[Composable-функция]] — modifier всегда второй параметр по гайдлайнам
- [[Column-Row-Box]] — `weight` работает только внутри Row/Column
- [[Modifier-продвинутое-использование]] — `drawBehind`, `graphicsLayer`, кастомные модификаторы
