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

# Interop — AndroidView и ComposeView

**Concept:**
Compose и View-система сосуществуют в одном приложении. `AndroidView` — мост из Compose в View (встраиваешь View в composable). `ComposeView` — мост из View в Compose (встраиваешь composable в XML/Fragment). Compose рисует всё через Skia на Canvas, без нативных View — за исключением явного interop.

**Mechanism:**
- `AndroidView(factory, update)` — `factory` вызывается один раз для создания View. `update` вызывается при каждой рекомпозиции для синхронизации состояния
- `AndroidViewBinding` — то же, но для работы с View Binding (XML-разметки)
- `ComposeView` — класс-наследник `View`, внутри которого живёт composable. Следит за жизненным циклом `LifecycleOwner`
- Глубокая вложенность (View → Compose → View → Compose) снижает производительность

**Code Snippet:**
```kotlin
// 1. AndroidView — встраиваем View в Compose
// Кейс: WebView (нет нативного composable)
@Composable
fun WebViewScreen(url: String) {
    AndroidView(
        factory = { context ->
            WebView(context).apply {
                settings.javaScriptEnabled = true
                webViewClient = WebViewClient()
            }
        },
        update = { webView ->
            // Вызывается при рекомпозиции
            webView.loadUrl(url)
        },
        modifier = Modifier.fillMaxSize()
    )
}

// Кейс: MapView
@Composable
fun MapScreen() {
    val mapView = rememberMapViewWithLifecycle()
    AndroidView(
        factory = { mapView },
        update = { view ->
            view.getMapAsync { googleMap ->
                // настройка карты
            }
        }
    )
}

// AndroidViewBinding — работа с View Binding
@Composable
fun LegacyFormScreen() {
    AndroidViewBinding(LegacyFormBinding::inflate) { binding ->
        // binding.editText, binding.button — доступны здесь
        binding.button.setOnClickListener { /* ... */ }
    }
}

// 2. ComposeView — встраиваем Compose в XML/Fragment

// В XML разметке:
// <androidx.compose.ui.platform.ComposeView
//     android:id="@+id/compose_view"
//     android:layout_width="match_parent"
//     android:layout_height="wrap_content" />

// В Fragment:
class MyFragment : Fragment() {
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        return ComposeView(requireContext()).apply {
            // Важно: без setViewCompositionStrategy
            // composable будет уничтожаться при onDestroyView неправильно
            setViewCompositionStrategy(
                ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed
            )
            setContent {
                MaterialTheme {
                    MyComposableScreen()
                }
            }
        }
    }
}

// В Activity — уже встроено через setContent {}
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyApp()
        }
    }
}
```

**Pitfalls:**
- В Fragment обязательно используй `setViewCompositionStrategy(DisposeOnViewTreeLifecycleDestroyed)` — иначе утечки памяти при nav back
- `factory` в `AndroidView` вызывается один раз — не читай `State` внутри. Всё реактивное — в `update`
- Глубокая вложенность снижает производительность — избегай View → Compose → View
- `AndroidView` не добавляет семантику автоматически — доступность View остаётся на стороне View-системы
- `rememberMapViewWithLifecycle()` — паттерн для View с собственным lifecycle (MapView, SurfaceView)

**Connections:**
- [[Jetpack-Compose-что-это]] — почему Compose рисует через Skia, а не View
- [[Platform-APIs-Camera-Maps-WebView]] — конкретные Platform API через AndroidView
- [[Рекомпозиция]] — когда вызывается `update` в AndroidView
