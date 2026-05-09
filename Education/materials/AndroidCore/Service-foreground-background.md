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

# Service: foreground и background

**Concept:**
Service — компонент Android для длительных фоновых операций без UI (музыкальный плеер, синхронизация, навигация). Выполняется в **главном потоке** — нужен Coroutine/Thread для тяжёлых операций. Регистрируется в AndroidManifest.

**Mechanism:**

**Типы Service:**
| Тип | Запуск | Уведомление | Использование |
|---|---|---|---|
| Started | `startService(intent)` | Нет | «Выстрелил и забыл» (загрузка файла) |
| Bound | `bindService(...)` | Нет | IPC с клиентом (Binder) |
| Foreground | `startForeground()` | **Обязательно** | Музыка, GPS, запись |

**Lifecycle:**
`onCreate()` → `onStartCommand()` (каждый запуск) → `onDestroy()`

Для Bound: + `onBind()` / `onUnbind()`

Сам останавливает себя: `stopSelf()`

**Background restrictions (API 26+):** если приложение не на переднем плане — фоновые службы быстро убиваются системой. Foreground service — обходной путь.

**Android 14+ (API 34):** обязательно указывать `foregroundServiceType` в манифесте.

**Code Snippet:**
```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />

<service
    android:name=".MusicService"
    android:foregroundServiceType="mediaPlayback"
    android:exported="false" />
```

```kotlin
// Foreground Service с корутинами
class MusicService : Service() {

    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.Main)

    override fun onCreate() {
        super.onCreate()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val notification = buildNotification()
        // API 34+: указываем тип
        startForeground(NOTIFICATION_ID, notification,
            ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK)

        serviceScope.launch {
            // Длительная операция в корутине, не блокирует Main
            playMusic()
        }

        return START_STICKY // перезапуститься после убийства системой
    }

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onDestroy() {
        serviceScope.cancel() // отменяем все корутины
        super.onDestroy()
    }

    private fun buildNotification(): Notification =
        NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle("Playing music")
            .setSmallIcon(R.drawable.ic_music)
            .build()
}

// Запуск foreground service
val intent = Intent(context, MusicService::class.java)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    context.startForegroundService(intent) // API 26+
} else {
    context.startService(intent)
}

// Bound Service с Binder
class LocationService : Service() {
    private val binder = LocalBinder()

    inner class LocalBinder : Binder() {
        fun getService(): LocationService = this@LocationService
    }

    override fun onBind(intent: Intent): IBinder = binder

    fun getLastLocation(): Location? = /* ... */ null
}
```

**onStartCommand return values:**
| Значение | Поведение |
|---|---|
| `START_STICKY` | Перезапуститься без Intent |
| `START_NOT_STICKY` | Не перезапускаться |
| `START_REDELIVER_INTENT` | Перезапуститься с оригинальным Intent |

**Pitfalls:**
- Service работает в **главном потоке** — всегда выноси тяжёлые операции в корутины/Thread
- Foreground service без уведомления → ANR/crash после 5 секунд
- API 34: без `foregroundServiceType` в манифесте → SecurityException
- Bound service: `bindService()` без `unbindService()` → утечка

**Connections:**
- [[WorkManager-background-tasks]] — предпочтительно для отложенных фоновых задач
- [[Coroutines]] — для асинхронности внутри Service
