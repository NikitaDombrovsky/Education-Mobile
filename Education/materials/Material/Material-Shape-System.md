---
created_by: Nikita Dombrosky
sources:
  - Material/theming/Shape.md
tags:
  - JetpackCompose
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Material 3 — Система форм (Shape)

**Concept:**
M3 определяет 5 форм (shape scale) — от None до ExtraLarge — назначаемых компонентам по их размеру и контексту. Форма компонентов — один из трёх столпов брендинга (наряду с цветом и типографикой).

**Mechanism:**
| Роль | Скругление | Применяется к |
|---|---|---|
| `None` | 0dp | — |
| `ExtraSmall` | 4dp | TextField, Menu items |
| `Small` | 8dp | Chip, Snackbar |
| `Medium` | 12dp | Card, небольшие FAB |
| `Large` | 16dp | BottomSheet header, NavigationDrawer |
| `ExtraLarge` | 28dp | FAB, Dialog |
| `Full` | 50% (круг) | IconButton, Badge |

**Code Snippet:**
```kotlin
// Кастомная схема форм
val AppShapes = Shapes(
    extraSmall = RoundedCornerShape(4.dp),
    small = RoundedCornerShape(8.dp),
    medium = RoundedCornerShape(16.dp),   // переопределяем Card
    large = RoundedCornerShape(24.dp),
    extraLarge = RoundedCornerShape(32.dp)
)

MaterialTheme(shapes = AppShapes) { ... }

// Использование токенов формы
Surface(
    shape = MaterialTheme.shapes.medium,
    tonalElevation = 2.dp
) {
    Text("Карточка с кастомной формой")
}

// Прямое использование RoundedCornerShape
Card(
    shape = RoundedCornerShape(topStart = 16.dp, topEnd = 16.dp)
) { ... }

// CutCornerShape
Card(shape = CutCornerShape(8.dp)) { ... }
```

**Pitfalls:**
- Не создавай `RoundedCornerShape` руками везде — используй `MaterialTheme.shapes.*` для консистентности
- Слишком большое скругление на маленьких компонентах (ExtraSmall с 16dp) — контент обрезается
- `Full` shape работает только если компонент квадратный — для прямоугольников даёт таблетку

**Connections:**
- [[MaterialTheme]] — точка применения схемы форм
- [[Material-Color-System]] — цвет и форма работают в связке
- [[Card-Surface]] — Card использует `MaterialTheme.shapes.medium` по умолчанию
