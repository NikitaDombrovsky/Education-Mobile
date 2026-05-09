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

# Deep Linking

**Concept:**
Deep Link — механизм перехода напрямую на конкретный экран приложения по внешней ссылке (из браузера, мессенджера, уведомления). В Jetpack Compose Navigation каждый composable-маршрут может быть привязан к URI-шаблону через параметр `deepLinks`.

> Диплинки критически важны для **UI-тестов**: открыть нужный экран по ссылке быстрее, чем симулировать N шагов навигации вручную.

**Mechanism:**
Когда система получает `Intent` с URI, `NavHost` сопоставляет URI с шаблонами `deepLinks` всех composable-узлов. При совпадении — NavController автоматически переходит на нужный экран и извлекает аргументы из URI.

Два типа диплинков:
- **Explicit** — `Intent` с явным указанием компонента (из кода самого приложения)
- **Implicit** — URI из браузера/другого приложения, обрабатывается через `intent-filter` в `AndroidManifest.xml`

**Code Snippet:**
```kotlin
// 1. AndroidManifest.xml — регистрируем intent-filter
// <activity android:name=".MainActivity">
//     <intent-filter>
//         <action android:name="android.intent.action.VIEW" />
//         <category android:name="android.intent.category.DEFAULT" />
//         <category android:name="android.intent.category.BROWSABLE" />
//         <data android:scheme="https" android:host="myapp.com" />
//     </intent-filter>
// </activity>

// 2. Навигационный граф — привязываем URI к маршруту
NavHost(navController = navController, startDestination = "home") {
    composable("home") { HomeScreen() }

    composable(
        route = "product/{productId}",
        arguments = listOf(
            navArgument("productId") { type = NavType.IntType }
        ),
        deepLinks = listOf(
            navDeepLink { uriPattern = "https://myapp.com/product/{productId}" }
        )
    ) { backStackEntry ->
        val productId = backStackEntry.arguments?.getInt("productId") ?: return@composable
        ProductScreen(productId = productId)
    }

    // Несколько URI-шаблонов для одного экрана
    composable(
        route = "user/{userId}",
        deepLinks = listOf(
            navDeepLink { uriPattern = "https://myapp.com/user/{userId}" },
            navDeepLink { uriPattern = "myapp://user/{userId}" }  // кастомная схема
        )
    ) { backStackEntry ->
        val userId = backStackEntry.arguments?.getString("userId")
        UserScreen(userId = userId)
    }
}

// 3. Открытие внешней ссылки из приложения (не диплинк — просто Intent)
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://example.com"))
context.startActivity(intent)

// 4. Программный переход по диплинку внутри приложения
val uri = Uri.parse("https://myapp.com/product/42")
navController.navigate(uri)
```

**Pitfalls:**
- `BROWSABLE` category обязательна — без неё браузер не сможет открыть приложение
- `DEFAULT` category обязательна — без неё система не запустит Activity при implicit Intent
- URI-шаблон в `navDeepLink` должен совпадать с шаблоном маршрута (`{productId}` в обоих)
- Для `https`-схемы Google требует верификации домена через **Digital Asset Links** — без неё система покажет выбор приложения
- Кастомная схема (`myapp://`) работает без верификации, но уязвима для перехвата другими приложениями
- Диплинк не сохраняет Back Stack автоматически — пользователь попадает сразу на экран без истории (настраивается через `NavDeepLinkBuilder`)

**Connections:**
- [[Navigation-NavController-NavHost]] — NavController и NavHost, основа для диплинков
- [[Navigation-аргументы-вложенные-графы]] — аргументы извлекаются из URI аналогично route-аргументам
