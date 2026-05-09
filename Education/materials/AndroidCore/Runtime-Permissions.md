---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - JetpackCompose
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Runtime Permissions

**Concept:**
С Android 6.0 (API 23) опасные разрешения запрашиваются в рантайме — пользователь видит системный диалог. Декларация в `AndroidManifest.xml` обязательна для всех типов разрешений, но недостаточна для опасных.

**Mechanism:**
Два типа разрешений:
- **Normal** — `INTERNET`, `VIBRATE`: система выдаёт автоматически, только манифест
- **Dangerous** — `CAMERA`, `RECORD_AUDIO`, `READ_CONTACTS`, `POST_NOTIFICATIONS` (API 33+): нужен явный запрос

Если `targetSdk < 23` → поведение старое (автовыдача при установке). Если `targetSdk ≥ 23` → обязательный рантайм-запрос, иначе `SecurityException`.

**Code Snippet:**
```kotlin
// AndroidManifest.xml — декларация обязательна для всех типов
// <uses-permission android:name="android.permission.CAMERA" />
// <uses-permission android:name="android.permission.RECORD_AUDIO" />
// <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

// Запрос одного разрешения
@Composable
fun CameraScreen() {
    val context = LocalContext.current
    var hasPermission by remember {
        mutableStateOf(
            ContextCompat.checkSelfPermission(context, Manifest.permission.CAMERA)
                == PackageManager.PERMISSION_GRANTED
        )
    }

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { isGranted -> hasPermission = isGranted }

    if (hasPermission) {
        CameraPreview()
    } else {
        Column(horizontalAlignment = Alignment.CenterHorizontally) {
            Text("Для работы нужен доступ к камере")
            Button(onClick = { launcher.launch(Manifest.permission.CAMERA) }) {
                Text("Разрешить")
            }
        }
    }
}

// Несколько разрешений сразу
val multiLauncher = rememberLauncherForActivityResult(
    ActivityResultContracts.RequestMultiplePermissions()
) { permissions ->
    val cameraGranted = permissions[Manifest.permission.CAMERA] == true
    val micGranted = permissions[Manifest.permission.RECORD_AUDIO] == true
    if (cameraGranted && micGranted) startVideoCall()
}

Button(onClick = {
    multiLauncher.launch(arrayOf(
        Manifest.permission.CAMERA,
        Manifest.permission.RECORD_AUDIO
    ))
}) { Text("Начать видеозвонок") }

// POST_NOTIFICATIONS — Android 13+
fun requestNotificationPermission(context: Context, launcher: ManagedActivityResultLauncher<String, Boolean>) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        val granted = ContextCompat.checkSelfPermission(
            context, Manifest.permission.POST_NOTIFICATIONS
        ) == PackageManager.PERMISSION_GRANTED

        if (!granted) launcher.launch(Manifest.permission.POST_NOTIFICATIONS)
    }
}

// Проверка shouldShowRationale — объяснить зачем нужно разрешение
val activity = LocalContext.current as Activity
if (ActivityCompat.shouldShowRequestPermissionRationale(activity, Manifest.permission.CAMERA)) {
    // Пользователь уже отклонил — покажи объяснение перед повторным запросом
    RationaleDialog(onConfirm = { launcher.launch(Manifest.permission.CAMERA) })
}
```

**Pitfalls:**
- После второго отклонения системный диалог больше не появляется → направляй пользователя в `Settings`
- `shouldShowRequestPermissionRationale()` = `false` после второго отказа → проверяй это условие
- `INTERNET` — normal permission, не нужно запрашивать у пользователя
- В UI-тестах (Marathon) используй `grant_all_permissions: true` или UI Automator для диалогов
- Не запрашивай разрешения при старте приложения — только в момент реальной необходимости

**Connections:**
- [[Platform-APIs-Camera-Maps-WebView]] — Camera требует `CAMERA`, запись — `RECORD_AUDIO`
- [[Deep-Linking]] — похожая конфигурация AndroidManifest
- [[Intent-явный-и-неявный]] — `Intent.ACTION_APPLICATION_DETAILS_SETTINGS` для открытия Settings
