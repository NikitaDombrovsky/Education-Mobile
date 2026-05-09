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

# BroadcastReceiver

**Concept:**
BroadcastReceiver — компонент для реагирования на системные или пользовательские события (Intent). Может запустить приложение в ответ на события даже если оно не активно. Выполняется в **главном потоке**.

**Mechanism:**
- `onReceive()` — кратко, < 10 секунд; для длинных задач → запускай Service или `goAsync()`
- Два способа регистрации: статический (манифест) и динамический (в коде)
- **API 26+:** большинство неявных системных intent'ов нельзя регистрировать статически в манифесте

**Статическая регистрация (манифест):**
- Приёмник живёт даже без запущенного приложения
- Разрешены явные intent'ы + исключения: `BOOT_COMPLETED`, `TIMEZONE_CHANGED`, USB, SMS

**Динамическая регистрация (код):**
- Привязана к lifecycle компонента
- `registerReceiver()` / `unregisterReceiver()` — симметрично, иначе утечка

**Code Snippet:**
```kotlin
// Реализация
class NetworkChangeReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        when (intent.action) {
            ConnectivityManager.CONNECTIVITY_ACTION -> {
                val isOnline = isNetworkAvailable(context)
                // КРАТКО — это main thread!
            }
        }
    }
}

// Статическая регистрация (AndroidManifest.xml)
// Только для разрешённых системных событий
<receiver
    android:name=".BootReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>

// Динамическая регистрация
class MainActivity : AppCompatActivity() {
    private val receiver = NetworkChangeReceiver()

    override fun onStart() {
        super.onStart()
        val filter = IntentFilter(ConnectivityManager.CONNECTIVITY_ACTION)
        // API 33+: нужно указывать RECEIVER_EXPORTED или RECEIVER_NOT_EXPORTED
        registerReceiver(receiver, filter, RECEIVER_NOT_EXPORTED)
    }

    override fun onStop() {
        super.onStop()
        unregisterReceiver(receiver) // ОБЯЗАТЕЛЬНО
    }
}

// Отправка пользовательского broadcast
val intent = Intent("com.example.MY_ACTION").apply {
    putExtra("data", "value")
    setPackage(packageName) // явный intent — безопасно
}
sendBroadcast(intent)

// goAsync() — для чуть более долгих операций (< 10 сек)
class MyReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val pendingResult = goAsync()
        CoroutineScope(Dispatchers.IO).launch {
            try {
                doWork()
            } finally {
                pendingResult.finish() // ОБЯЗАТЕЛЬНО завершить
            }
        }
    }
}
```

**Ordered Broadcasts:**
- Получатели обрабатывают по очереди (по `android:priority`)
- Можно прервать цепочку: `abortBroadcast()`
- Можно передать данные следующему: `setResultData()`

**Современные альтернативы LocalBroadcastManager:**
- `SharedFlow` — для событий внутри приложения
- `LiveData` — с учётом lifecycle

**Pitfalls:**
- `onReceive()` → главный поток → никаких блокирующих операций
- Не сохраняй ссылку на Context из `onReceive` — он не Application context
- API 26+: статическая регистрация неявных intent'ов → тихо игнорируется системой
- `LocalBroadcastManager` — deprecated с AndroidX 1.1.0, используй SharedFlow

**Connections:**
- [[Service-foreground-background]] — запускай Service из onReceive для долгих задач
- [[WorkManager-background-tasks]] — лучше чем Receiver+Service для фоновых задач
- [[Coroutines-StateFlow-SharedFlow]] — SharedFlow как альтернатива внутри приложения
