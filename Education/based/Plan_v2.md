---
created_by: Nikita Dombrosky
created_at: 2026-05-09
updated_at: 2026-05-09
tags:
  - Заметки
---

# План v2 — Чего не хватает

> Текущий статус: 89 заметок готово (все планы выполнены 2026-05-09)  
> Этот файл — план расширения по приоритетам

---

## Приоритет 🔴 Высокий (для собеседований)

### Kotlin — язык

| # | Заметка | Статус |
|---|---------|--------|
| 52 | Sealed classes и sealed interfaces | ✅ |
| 53 | Data classes и value classes | ✅ |
| 54 | Extension functions и properties | ✅ |
| 55 | Generics: variance (in/out), reified | ✅ |
| 56 | Делегирование: `by`, `Delegates.observable`, `lazy` | ✅ |
| 57 | Companion object и object declarations | ✅ |
| 58 | Inline / crossinline / noinline | ✅ |
| 59 | Null safety: `?.`, `!!`, scope functions (let/run/also/apply/with) | ✅ |
| 60 | Лямбды, higher-order functions, функциональные типы | ✅ |

### Coroutines — продвинутый уровень

| # | Заметка | Статус |
|---|---------|--------|
| 61 | Channel — горячий поток данных | ✅ |
| 62 | StateFlow vs SharedFlow — отличия и когда что | ✅ |
| 63 | Иерархия CoroutineScope и SupervisorJob | ✅ |
| 64 | Обработка исключений: CoroutineExceptionHandler, try/catch | ✅ |
| 65 | async/await и structured concurrency | ✅ |

### Архитектура — продвинутый уровень

| # | Заметка | Статус |
|---|---------|--------|
| 66 | Clean Architecture: Use Cases и Domain layer | ✅ |
| 67 | Repository pattern — самостоятельная заметка | ✅ |

---

## Приоритет 🟡 Средний (реальные проекты)

### Android-компоненты

| # | Заметка | Статус |
|---|---------|--------|
| 68 | Service: foreground и background | ✅ |
| 69 | BroadcastReceiver | ✅ |
| 70 | WorkManager — фоновые отложенные задачи | ✅ |
| 71 | Tasks & Back Stack + BackHandler в Compose | ✅ |
| 72 | Fragment — использование в гибридных приложениях | ✅ |

### Библиотеки

| # | Заметка | Статус |
|---|---------|--------|
| 73 | Coil — загрузка изображений в Compose | ✅ |
| 74 | Paging 3 — пагинация списков | ✅ |
| 75 | OkHttp — интерсепторы, логирование, кеширование | ✅ |
| 76 | Koin — DI как альтернатива Hilt | ✅ |

### Compose — внутренности и производительность

| # | Заметка | Статус |
|---|---------|--------|
| 77 | Compose Internals: Slot Table, фазы (Composition / Layout / Draw) | ✅ |
| 78 | Compose Performance: stable/unstable типы, `@Stable`, `@Immutable` | ✅ |
| 79 | Baseline Profiles — ускорение старта приложения | ✅ |

### Тестирование

| # | Заметка | Статус |
|---|---------|--------|
| 80 | Unit testing: JUnit5 + Mockk | ✅ |
| 81 | Espresso — UI-тестирование View-based экранов | ✅ |

---

## Приоритет 🟢 Низкий (инструменты и продакшн)

### Firebase / Google Services

| # | Заметка | Статус |
|---|---------|--------|
| 82 | Firebase Crashlytics + Analytics | ✅ |
| 83 | FCM — Push Notifications | ✅ |
| 84 | Firebase Authentication | ✅ |
| 85 | Уведомления (Notifications) — каналы, локальные и push | ✅ |

### Продакшн

| # | Заметка | Статус |
|---|---------|--------|
| 86 | ProGuard / R8 — минификация и обфускация | ✅ |
| 87 | Build variants, flavors, BuildConfig — управление окружениями | ✅ |
| 88 | App signing + Google Play — релизный процесс, AAB | ✅ |
| 89 | Splash Screen API — Jetpack SplashScreen | ✅ |

---

**Итого новых заметок: 38**  
**Общий итог после завершения: 89 заметок**

---

## Полезные ссылки

### Роадмапы

- [skydoves/android-developer-roadmap](https://github.com/skydoves/android-developer-roadmap) — визуальный роадмап всей экосистемы Android
- [roadmap.sh/android](https://roadmap.sh/android) — интерактивный community-driven роадмап
- [amitshekhariitbhu/android-developer-roadmap](https://github.com/amitshekhariitbhu/android-developer-roadmap) — текстовый роадмап от автора популярных шпаргалок
- [Philipp Lackner: Android & KMP Roadmap 2025 (YouTube)](https://www.classcentral.com/course/youtube-the-beginner-to-industry-ready-roadmap-for-android-kmp-development-in-2025-421706) — видео-роадмап от beginner до production

### Jetpack Compose

- [Jetpack Compose for Android Developers](https://developer.android.com/courses/jetpack-compose/course) — официальный курс Google с codelabs
- [Jetpack Compose Internals (Jorge Castillo)](https://composeinternals.com/) — внутренняя механика Compose: Slot Table, фазы, компилятор
- [Compose Masterclass — Philipp Lackner](https://pl-coding.com/compose-masterclass/) — глубокий разбор Compose Runtime и Compiler
- [Practical Jetpack Compose](https://www.practicaljetpackcompose.com/) — 12 независимых проектов, широкий охват API
- [Awesome Jetpack Compose Resources (GitHub)](https://github.com/androiddevnotes/awesome-jetpack-compose-learning-resources) — курируемый список библиотек, туториалов и примеров

### Kotlin — язык

- [Kotlin Docs — JetBrains](https://kotlinlang.org/docs/home.html) — официальная документация
- [Kotlin Learning Guide — JetBrains Academy Blog](https://blog.jetbrains.com/education/2024/04/04/kotlin-learning-guide/) — полный роадмап по уровням: beginner → advanced
- [Kotlin Advanced Topics — Medium](https://medium.com/@navinprasad/kotlin-advanced-topics-b0786f63a814) — generics, delegation, multiplatform, annotation processing

### Coroutines — продвинутый уровень

- [Coroutines Overview — kotlinlang.org](https://kotlinlang.org/docs/coroutines-overview.html) — официальная документация
- [Coroutines and Channels Tutorial — kotlinlang.org](https://kotlinlang.org/docs/coroutines-and-channels.html) — официальный туториал по Channels
- [Job и SupervisorJob — Complete Guide](https://proandroiddev.com/job-and-supervisorjob-in-kotlin-coroutines-a-complete-guide-2a6af5c4beba) — детальный разбор иерархии Job и обработки ошибок
- [StateFlow API Reference](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/) — официальная документация
- [Ultimate Guide: Flow, StateFlow, SharedFlow](https://medium.com/@alamiin345/ultimate-guide-to-kotlin-coroutines-in-android-flow-stateflow-and-sharedflow-explained-e1ff473574ec) — сравнение hot/cold потоков

### Clean Architecture

- [android10/Android-CleanArchitecture (GitHub)](https://github.com/android10/Android-CleanArchitecture) — классический референсный репозиторий по подходу Uncle Bob
- [Clean Architecture Android 2025 — Step-by-Step](https://vinitls.wordpress.com/2025/11/07/clean-architecture-in-android-step-by-step-implementation-2025-guide/) — практическое руководство с Kotlin, Coroutines, Hilt, Compose
- [Modern Android App Architecture 2025](https://medium.com/design-bootcamp/modern-android-app-architecture-with-clean-code-principles-2025-edition-95f4c2afeadb) — модульная, тестируемая архитектура

### Подготовка к собеседованиям

- [android-interview-questions — Amit Shekhar (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions) — самый известный cheat sheet для Android-собеседований
- [Top 50 Android Interview Q&A — GeeksforGeeks](https://www.geeksforgeeks.org/top-50-android-interview-questions-answers-sde-i-to-sde-iii/) — вопросы по уровням: SDE I → SDE III
- [Advanced Android Interview (Mid/Senior)](https://medium.com/@ranjeet123/advanced-android-interview-questions-for-mid-to-senior-level-developers-dd6130024ecb) — фокус на архитектуру, performance, async
- [InterviewBit — Android Questions](https://www.interviewbit.com/android-interview-questions/) — структурированный банк: basic / intermediate / advanced

### Библиотеки

- [Paging 3 — официальная документация](https://developer.android.com/topic/libraries/architecture/paging/v3-overview) — полный гайд по Paging 3
- [Pagination: Zero to Production (Medium)](https://medium.com/@ramadan123sayed/pagination-in-jetpack-compose-the-complete-guide-paging-3-from-zero-to-production-pagingsource-9a6db1b5be39) — PagingSource, RemoteMediator, LazyColumn, load states, retry
- [5 Steps to Paging3 with Compose — kt.academy](https://blog.kotlin-academy.com/5-steps-to-use-paging3-library-with-jetpack-compose-6ecbceda6ff9) — лаконичный пошаговый гайд
- [Coil Compose — официальная документация](https://coil-kt.github.io/coil/compose/) — AsyncImage, ImageRequest, кастомизация
- [coil-kt/coil (GitHub)](https://github.com/coil-kt/coil) — репозиторий с примерами и changelog
- [Loading Images — Android Developers](https://developer.android.com/develop/ui/compose/graphics/images/loading) — Google-документация по загрузке изображений в Compose
