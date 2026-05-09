---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
  - JetpackCompose
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Splash Screen API — Jetpack SplashScreen

**Concept:**
Android 12+ (API 31) ввёл системный Splash Screen: иконка по центру на фоне `windowSplashScreenBackground`. Jetpack `SplashScreen` библиотека обеспечивает обратную совместимость до API 23. Старый подход с отдельной Activity → **антипаттерн** (создаёт задержку, не используй).

**Mechanism:**
- Системный splash screen отображается **автоматически** при старте app
- `installSplashScreen()` — вызывается до `setContentView()`, возвращает `SplashScreen`
- `setKeepOnScreenCondition { }` — держит splash пока выполняется инициализация
- `setOnExitAnimationListener { }` — кастомная анимация при скрытии

**Code Snippet:**
```kotlin
// build.gradle.kts
implementation("androidx.core:core-splashscreen:1.x.x")

// themes.xml (res/values/themes.xml)
<style name="Theme.App.Starting" parent="Theme.SplashScreen">
    <!-- Фон splash screen -->
    <item name="windowSplashScreenBackground">@color/splashBackground</item>
    <!-- Иконка (центр экрана) -->
    <item name="windowSplashScreenAnimatedIcon">@drawable/ic_logo</item>
    <!-- Время показа анимированной иконки (max 1000ms) -->
    <item name="windowSplashScreenAnimationDuration">500</item>
    <!-- Фон иконки (для adaptive icons) -->
    <item name="windowSplashScreenIconBackgroundColor">@color/iconBackground</item>
    <!-- Основная тема после splash -->
    <item name="postSplashScreenTheme">@style/Theme.App</item>
</style>

// AndroidManifest.xml
<activity
    android:name=".MainActivity"
    android:theme="@style/Theme.App.Starting">

// MainActivity.kt — ОБЯЗАТЕЛЬНО до setContentView()
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        val splashScreen = installSplashScreen()

        super.onCreate(savedInstanceState)

        // Держать splash пока данные не загружены
        splashScreen.setKeepOnScreenCondition {
            !viewModel.isReady.value // splash показывается пока false
        }

        // Кастомная exit-анимация
        splashScreen.setOnExitAnimationListener { splashScreenView ->
            val slideUp = ObjectAnimator.ofFloat(
                splashScreenView.view,
                View.TRANSLATION_Y,
                0f,
                -splashScreenView.view.height.toFloat()
            ).apply {
                duration = 300
                interpolator = AnticipateInterpolator()
            }
            slideUp.doOnEnd { splashScreenView.remove() }
            slideUp.start()
        }

        setContent {
            MyApp()
        }
    }
}

// ViewModel — флаг готовности
class MainViewModel : ViewModel() {
    private val _isReady = MutableStateFlow(false)
    val isReady: StateFlow<Boolean> = _isReady.asStateFlow()

    init {
        viewModelScope.launch {
            loadInitialData()
            _isReady.value = true
        }
    }
}
```

**[TODO: Требуется уточнение]**
- Анимированные векторные иконки (AVD) в `windowSplashScreenAnimatedIcon`
- Поведение на Android 12+ vs compat API (различия в анимации)

**Старый подход (НЕ использовать):**
```kotlin
// АНТИПАТТЕРН: отдельная SplashActivity с Thread.sleep
// Создаёт лишнюю задержку, нарушает UX guidelines
```

**Pitfalls:**
- `installSplashScreen()` — **до** `super.onCreate()` или до `setContentView()`, иначе не работает
- `windowSplashScreenAnimationDuration` max 1000ms; система игнорирует большие значения
- `setKeepOnScreenCondition` — вызывается на каждом кадре, должен быть быстрым
- Без `postSplashScreenTheme` → тема Splash Screen останется после закрытия splash

**Connections:**
- [[Activity-Lifecycle]] — onCreate порядок вызовов
- [[Coroutines-StateFlow-SharedFlow]] — StateFlow для isReady
