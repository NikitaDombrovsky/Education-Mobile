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

# WorkManager — фоновые отложенные задачи

**Concept:**
WorkManager — Jetpack библиотека для гарантированного выполнения отложенных фоновых задач. Обёртка над `JobScheduler`. Задача выполнится даже после перезагрузки устройства или закрытия приложения.

**Mechanism:**
- `Worker` — синхронный, выполняется в фоновом потоке
- `CoroutineWorker` — suspend-функция, лучше для Android-проектов
- `doWork()` возвращает `Result.success()` / `failure()` / `retry()`
- `Constraints` — условия запуска (сеть, зарядка, место)
- Минимальный интервал для `PeriodicWorkRequest` — **15 минут**

**Когда использовать WorkManager:**
- Синхронизация с сервером
- Загрузка/выгрузка файлов
- Обработка данных в фоне
- Периодические задачи (не требуют точного времени)

**Когда НЕ использовать:**
- Немедленный ответ нужен → Coroutine в Service
- Точное время → AlarmManager
- UI-реакция → Coroutine в ViewModel

**Code Snippet:**
```kotlin
// CoroutineWorker — предпочтительный вариант
class SyncWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        return try {
            val data = inputData.getString("key") ?: return Result.failure()
            repository.sync(data)
            Result.success()
        } catch (e: Exception) {
            if (runAttemptCount < 3) Result.retry() else Result.failure()
        }
    }
}

// Constraints
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.CONNECTED)
    .setRequiresCharging(false)
    .setRequiresBatteryNotLow(true)
    .build()

// OneTimeWorkRequest
val syncRequest = OneTimeWorkRequestBuilder<SyncWorker>()
    .setConstraints(constraints)
    .setInputData(workDataOf("key" to "value"))
    .setBackoffCriteria(
        BackoffPolicy.EXPONENTIAL,
        WorkRequest.MIN_BACKOFF_MILLIS,
        TimeUnit.MILLISECONDS
    )
    .build()

WorkManager.getInstance(context).enqueue(syncRequest)

// PeriodicWorkRequest (минимум 15 мин)
val periodicSync = PeriodicWorkRequestBuilder<SyncWorker>(
    repeatInterval = 1,
    repeatIntervalTimeUnit = TimeUnit.HOURS
)
    .setConstraints(constraints)
    .build()

WorkManager.getInstance(context).enqueueUniquePeriodicWork(
    "periodic_sync",
    ExistingPeriodicWorkPolicy.KEEP, // KEEP или REPLACE
    periodicSync
)

// Chaining — последовательные и параллельные задачи
WorkManager.getInstance(context)
    .beginWith(listOf(downloadWork1, downloadWork2)) // параллельно
    .then(processWork)                               // после обоих
    .then(uploadWork)                                // последним
    .enqueue()

// Наблюдение за статусом
WorkManager.getInstance(context)
    .getWorkInfoByIdLiveData(syncRequest.id)
    .observe(lifecycleOwner) { workInfo ->
        when (workInfo?.state) {
            WorkInfo.State.SUCCEEDED -> showSuccess()
            WorkInfo.State.FAILED -> showError()
            WorkInfo.State.RUNNING -> showProgress()
            else -> Unit
        }
    }

// Отмена
WorkManager.getInstance(context).cancelWorkById(syncRequest.id)
WorkManager.getInstance(context).cancelUniqueWork("periodic_sync")
```

**Pitfalls:**
- `Worker.doWork()` уже в фоновом потоке — не нужен дополнительный Dispatchers.IO
- `CoroutineWorker.doWork()` — уже suspend, запускается на `Dispatchers.Default`
- `PeriodicWorkRequest` — min 15 мин, не для real-time задач
- `Result.retry()` без `setBackoffCriteria` → немедленный повтор (ExponentialBackoff)
- Без `enqueueUniqueWork` — возможно дублирование задач

**Connections:**
- [[Service-foreground-background]] — для немедленных длительных задач
- [[Coroutines]] — CoroutineWorker использует корутины
