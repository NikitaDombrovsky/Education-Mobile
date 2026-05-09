---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
  - Инструменты
created_at: 2026-05-09
updated_at: 2026-05-09
---

# FCM — Push Notifications

**Concept:**
FCM (Firebase Cloud Messaging) — стандарт push-уведомлений в Android-экосистеме Google Play. Каждое устройство получает уникальный FCM-токен. Сервер отправляет сообщение через FCM → Firebase доставляет на устройство → приложение обрабатывает в `FirebaseMessagingService`.

**Mechanism:**
- `FirebaseMessagingService` — сервис для обработки входящих сообщений
- `onNewToken(token)` — новый/обновлённый FCM-токен (отправить на backend)
- `onMessageReceived(message)` — входящее push-сообщение (приложение на переднем плане или data message)
- **Android 13+ (API 33):** требуется runtime-разрешение `POST_NOTIFICATIONS`
- **Android 8+ (API 26):** обязательны Notification Channels

**Два типа сообщений FCM:**
| Тип | Поведение |
|---|---|
| Notification message | FCM показывает уведомление сам, `onMessageReceived` только на foreground |
| Data message | Всегда через `onMessageReceived`, приложение показывает уведомление само |

**Code Snippet:**
```kotlin
// build.gradle.kts
implementation("com.google.firebase:firebase-messaging")

// FirebaseMessagingService
class MyFirebaseMessagingService : FirebaseMessagingService() {

    // Новый токен — отправляем на backend
    override fun onNewToken(token: String) {
        super.onNewToken(token)
        // Сохранить и отправить на сервер
        sendTokenToServer(token)
    }

    // Входящее сообщение (foreground + data messages)
    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        super.onMessageReceived(remoteMessage)

        // Data payload
        val data = remoteMessage.data
        val title = data["title"] ?: remoteMessage.notification?.title ?: return
        val body = data["body"] ?: remoteMessage.notification?.body ?: return

        showNotification(title, body)
    }

    private fun showNotification(title: String, body: String) {
        val channelId = "default_channel"
        createNotificationChannel(channelId)

        val intent = Intent(this, MainActivity::class.java).apply {
            flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
        }
        val pendingIntent = PendingIntent.getActivity(
            this, 0, intent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )

        val notification = NotificationCompat.Builder(this, channelId)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(title)
            .setContentText(body)
            .setContentIntent(pendingIntent)
            .setAutoCancel(true)
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .build()

        NotificationManagerCompat.from(this)
            .notify(System.currentTimeMillis().toInt(), notification)
    }

    private fun createNotificationChannel(channelId: String) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                channelId,
                "Основные уведомления",
                NotificationManager.IMPORTANCE_HIGH
            ).apply {
                description = "Важные уведомления приложения"
            }
            getSystemService(NotificationManager::class.java)
                .createNotificationChannel(channel)
        }
    }
}

// AndroidManifest.xml
<service
    android:name=".MyFirebaseMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>

// Запрос разрешения (Android 13+)
val requestPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted ->
    if (!isGranted) { /* объяснить пользователю */ }
}

if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    requestPermissionLauncher.launch(Manifest.permission.POST_NOTIFICATIONS)
}

// Получение текущего токена
FirebaseMessaging.getInstance().token.addOnCompleteListener { task ->
    if (task.isSuccessful) {
        val token = task.result
        sendTokenToServer(token)
    }
}

// Подписка на топик (не нужен токен)
FirebaseMessaging.getInstance().subscribeToTopic("news")
    .addOnCompleteListener { /* ... */ }
```

**[TODO: Требуется уточнение]**
- Обработка notification messages в background state (поведение FCM по умолчанию)
- TTL и приоритет сообщений на стороне FCM

**Pitfalls:**
- Notification message в background → система показывает сама, `onMessageReceived` не вызывается
- Data message всегда через `onMessageReceived` — больше контроля
- Токен может меняться → backend должен уметь обновлять его
- `PendingIntent.FLAG_IMMUTABLE` обязателен для API 31+

**Connections:**
- [[Notifications-channels]] — детали Notification Channels
- [[Service-foreground-background]] — обработка в background через Service
