---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Продвинутый UI (+Compose)
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# ConstraintLayout в Compose

**Concept:**
Отдельная библиотека для гибкого позиционирования элементов относительно друг друга и родительского контейнера. Используется в ~5% случаев — когда макет слишком сложен для `Column`/`Row`/`Box`.

> Важно: в Compose стандартные контейнеры уже работают по принципу однопроходного измерения, поэтому глубокая вложенность **не вызывает** проблем с производительностью. `ConstraintLayout` нужен не ради производительности, а ради сложных позиционных зависимостей.

**Mechanism:**
1. Каждому элементу присваивается **ссылка** через `createRefs()` / `createRefFor()`
2. К элементу применяется `Modifier.constrainAs(ref)` — внутри описываются привязки
3. Границы элементов связываются методами `linkTo()`: `top`, `bottom`, `start`, `end`
4. Поддерживаются **барьеры** (`createBarrier`) и **направляющие** (`createGuide`) — невидимые линии для выравнивания групп

**Code Snippet:**
```kotlin
// Зависимость: подключить библиотеку
// implementation("androidx.constraintlayout:constraintlayout-compose:1.x.x")

@Composable
fun ProfileCard() {
    ConstraintLayout(modifier = Modifier.fillMaxWidth()) {
        val (avatar, name, bio, button) = createRefs()

        Image(
            painter = painterResource(R.drawable.avatar),
            contentDescription = null,
            modifier = Modifier
                .size(64.dp)
                .constrainAs(avatar) {
                    top.linkTo(parent.top, margin = 16.dp)
                    start.linkTo(parent.start, margin = 16.dp)
                }
        )

        Text(
            text = "Никита",
            modifier = Modifier.constrainAs(name) {
                top.linkTo(avatar.top)
                start.linkTo(avatar.end, margin = 12.dp)
            }
        )

        Text(
            text = "Android разработчик",
            modifier = Modifier.constrainAs(bio) {
                top.linkTo(name.bottom, margin = 4.dp)
                start.linkTo(name.start)
            }
        )

        // Кнопка прикреплена к низу родителя
        Button(
            onClick = { },
            modifier = Modifier.constrainAs(button) {
                bottom.linkTo(parent.bottom, margin = 16.dp)
                end.linkTo(parent.end, margin = 16.dp)
            }
        ) {
            Text("Подписаться")
        }
    }
}

// Барьер — линия по самому широкому элементу из группы
val barrier = createEndBarrier(name, bio)
Text(
    text = "Действие",
    modifier = Modifier.constrainAs(action) {
        start.linkTo(barrier, margin = 8.dp)
    }
)
```

**Pitfalls:**
- Расчёт позиций математически сложнее стандартных контейнеров → небольшие накладные расходы при отрисовке
- Если интерфейс можно реализовать через `Column`/`Row`/`Box` — используй их
- `ConstraintLayout` требует отдельной зависимости (`constraintlayout-compose`)

**Connections:**
- [[Column-Row-Box]] — предпочтительные контейнеры для 95% случаев
- [[Modifier-основы]] — `constrainAs` является модификатором
