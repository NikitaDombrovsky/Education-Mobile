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

# Platform APIs — Camera, Maps, WebView

**Concept:**
Для системных API без нативного Compose-компонента (WebView, MapView, CameraX) используется `AndroidView`. Это мост: `factory` создаёт View один раз, `update` синхронизирует состояние Compose → View при каждой рекомпозиции.

**Mechanism:**
- **WebView** — нет нативного composable, только через `AndroidView`
- **Maps** — Google Maps Compose (`MapEffect`) или через `AndroidView(factory = { MapView(...) })`
- **Camera** — CameraX через `PreviewView` внутри `AndroidView`, или через системный Intent (`ACTION_IMAGE_CAPTURE`)
- **Открытие ссылок** — через `Intent(ACTION_VIEW, Uri.parse(url))` на Android, `UIApplication.openURL` на iOS (KMP)

**Code Snippet:**
```kotlin
// WebView
@Composable
fun WebScreen(url: String) {
    var isLoading by remember { mutableStateOf(true) }

    Box {
        AndroidView(
            factory = { context ->
                WebView(context).apply {
                    settings.javaScriptEnabled = true
                    webViewClient = object : WebViewClient() {
                        override fun onPageFinished(view: WebView?, url: String?) {
                            isLoading = false
                        }
                    }
                }
            },
            update = { webView -> webView.loadUrl(url) },
            modifier = Modifier.fillMaxSize()
        )
        if (isLoading) CircularProgressIndicator(modifier = Modifier.align(Alignment.Center))
    }
}

// Google Maps Compose (библиотека maps-compose)
// implementation("com.google.maps.android:maps-compose:x.x.x")
@Composable
fun MapScreen(location: LatLng) {
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(location, 15f)
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState
    ) {
        Marker(state = MarkerState(position = location), title = "Моё местоположение")
    }
}

// Camera — системный Intent (простой вариант)
@Composable
fun CameraScreen() {
    var photoUri by remember { mutableStateOf<Uri?>(null) }

    val launcher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.TakePicture()
    ) { success ->
        if (success) { /* photoUri содержит фото */ }
    }

    Button(onClick = {
        val uri = createTempImageUri(context)
        photoUri = uri
        launcher.launch(uri)
    }) {
        Text("Сфотографировать")
    }
}

// CameraX — PreviewView через AndroidView
@Composable
fun CameraPreview() {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current

    AndroidView(
        factory = { ctx ->
            PreviewView(ctx).also { previewView ->
                val cameraProviderFuture = ProcessCameraProvider.getInstance(ctx)
                cameraProviderFuture.addListener({
                    val cameraProvider = cameraProviderFuture.get()
                    val preview = Preview.Builder().build().also {
                        it.setSurfaceProvider(previewView.surfaceProvider)
                    }
                    cameraProvider.bindToLifecycle(
                        lifecycleOwner,
                        CameraSelector.DEFAULT_BACK_CAMERA,
                        preview
                    )
                }, ContextCompat.getMainExecutor(ctx))
            }
        },
        modifier = Modifier.fillMaxSize()
    )
}

// Открытие внешней ссылки
fun openUrl(context: Context, url: String) {
    val intent = Intent(Intent.ACTION_VIEW, Uri.parse(url))
    context.startActivity(intent)
}
```

**Pitfalls:**
- CameraX требует разрешение `CAMERA` — проверяй перед запуском preview
- `WebView` — потенциальная XSS-уязвимость при `javaScriptEnabled = true` + ненадёжный контент. Используй `WebViewAssetLoader` для локального контента
- `update` в `AndroidView` вызывается при каждой рекомпозиции — избегай дорогих операций (не вызывай `loadUrl` без изменения URL)
- MapView имеет собственный lifecycle — нужен `rememberMapViewWithLifecycle()` паттерн

[TODO: Требуется уточнение] — CameraX API активно меняется, проверяй актуальную версию документации.

**Connections:**
- [[AndroidView-Interop]] — основы встраивания View в Compose
- [[Runtime-Permissions]] — Camera требует `CAMERA` разрешение
- [[Intent-явный-и-неявный]] — системный Intent для камеры и внешних ссылок
