---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Уведомления (Notifications) — каналы, локальные и push

**Concept:**
Notification Channels (API 26+) — обязательная группировка уведомлений по категориям. Пользователь управляет настройками канала (звук, вибрация, важность). `NotificationCompat` — обратная совместимость. API 33+ — разрешение `POST_NOTIFICATIONS`.

**Mechanism:**
- Канал создаётся один раз при старте приложения (безопасно вызывать повторно)
- `NotificationCompat.Builder(context, channelId)` — построитель уведомления
- `NotificationManager.notify(id, notification)` — отображение
- Тот же ID → обновление существующего уведомления
- `PendingIntent` — определяет что происходит при нажатии

**Важность канала:**
| Уровень | Поведение |
|---|---|
| `IMPORTANCE_HIGH` | Звук + шторка появляется сверху |
| `IMPORTANCE_DEFAULT` | Звук, без шторки |
| `IMPORTANCE_LOW` | Без звука |
| `IMPORTANCE_MIN` | Без иконки в статусбаре |

**Code Snippet:**
```kotlin
// Создание каналов — вызвать при старте приложения
fun createNotificationChannels(context: Context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        val manager = context.getSystemService(NotificationManager::class.java)

        // Основной канал
        NotificationChannel(
            "main_channel",
            "Основные уведомления",
            NotificationManager.IMPORTANCE_DEFAULT
        ).apply {
            description = "Новости и обновления"
            enableLights(true)
            lightColor = Color.BLUE
        }.also { manager.createNotificationChannel(it) }

        // Важные уведомления
        NotificationChannel(
            "important_channel",
            "Важные уведомления",
            NotificationManager.IMPORTANCE_HIGH
        ).apply {
            description = "Требуют немедленного внимания"
        }.also { manager.createNotificationChannel(it) }
    }
}

// Построение и отображение уведомления
fun showNotification(context: Context, title: String, body: String) {
    // PendingIntent — действие при нажатии
    val intent = Intent(context, MainActivity::class.java).apply {
        flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP
        putExtra("notification_source", "main")
    }
    val pendingIntent = PendingIntent.getActivity(
        context, 0, intent,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )

    val notification = NotificationCompat.Builder(context, "main_channel")
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle(title)
        .setContentText(body)
        .setLargeIcon(BitmapFactory.decodeResource(context.resources, R.drawable.ic_logo))
        .setContentIntent(pendingIntent)
        .setAutoCancel(true)          // убрать после нажатия
        .setPriority(NotificationCompat.PRIORITY_DEFAULT)
        .setStyle(NotificationCompat.BigTextStyle().bigText(body)) // расширенный текст
        .build()

    // Разрешение API 33+
    if (ActivityCompat.checkSelfPermission(
            context, Manifest.permission.POST_NOTIFICATIONS
        ) == PackageManager.PERMISSION_GRANTED
    ) {
        NotificationManagerCompat.from(context)
            .notify(NOTIFICATION_ID, notification)
    }
}

// Прогресс-уведомление (для загрузки)
fun showProgressNotification(context: Context, progress: Int) {
    val notification = NotificationCompat.Builder(context, "main_channel")
        .setSmallIcon(R.drawable.ic_download)
        .setContentTitle("Загрузка...")
        .setProgress(100, progress, false) // max, progress, indeterminate
        .setOngoing(true) // нельзя смахнуть
        .build()

    NotificationManagerCompat.from(context).notify(DOWNLOAD_NOTIFICATION_ID, notification)

    if (progress == 100) {
        // Убрать уведомление о прогрессе, показать финальное
        NotificationManagerCompat.from(context).cancel(DOWNLOAD_NOTIFICATION_ID)
    }
}

// Запрос разрешения (API 33+)
@Composable
fun RequestNotificationPermission() {
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { /* granted/denied */ }

    LaunchedEffect(Unit) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            launcher.launch(Manifest.permission.POST_NOTIFICATIONS)
        }
    }
}
```

**Pitfalls:**
- Без `NotificationChannel` на API 26+ — уведомление тихо игнорируется системой
- `PendingIntent.FLAG_IMMUTABLE` обязателен для API 31+; без него — исключение
- Один ID для всех push → уведомления заменяют друг друга; используй уникальные ID
- `IMPORTANCE_HIGH` можно снизить в настройках, но нельзя повысить после первого создания

**Connections:**
- [[FCM-Push-Notifications]] — отображение push через NotificationManager
- [[Service-foreground-background]] — Foreground Service требует постоянного уведомления
