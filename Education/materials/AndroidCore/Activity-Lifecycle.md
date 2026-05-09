---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Activity Lifecycle

**Concept:**
Activity — основная точка входа пользователя в Android-приложение. Система управляет её жизненным циклом через коллбэки. При изменении конфигурации (поворот, смена языка) Activity **полностью пересоздаётся** — теряются все поля класса.

**Mechanism:**
```
[Создание] → onCreate → onStart → onResume → [Активна, видима, интерактивна]
                                                     ↓
[Перекрытие]  ←────────────────────────── onPause (частично видима)
[Сворачивание] ←──────────────────── onStop (полностью невидима)
[Закрытие] ←──────────────────── onDestroy (уничтожается)
```

При конфигурационном изменении: `onPause → onStop → onDestroy → onCreate → onStart → onResume`

**Code Snippet:**
```kotlin
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // ▶ Инициализация, setContent {}, привязка ViewModel
        // savedInstanceState != null → Activity восстанавливается после смерти
        setContent { MyApp() }
    }

    override fun onStart() {
        super.onStart()
        // ▶ Activity начинает отображаться (ещё не интерактивна)
    }

    override fun onResume() {
        super.onResume()
        // ▶ Activity на переднем плане, полностью интерактивна
        // Запускай: камеру, анимации, обновления
    }

    override fun onPause() {
        super.onPause()
        // ▶ Activity частично перекрыта (диалог, другая Activity)
        // Останавливай: видео, GPS, ресурсоёмкие операции
        // ⚠️ Не делай тяжёлых операций — следующая Activity ждёт завершения
    }

    override fun onStop() {
        super.onStop()
        // ▶ Activity полностью невидима
        // Останавливай: сетевые опросы, синхронизацию
    }

    override fun onDestroy() {
        super.onDestroy()
        // ▶ Activity уничтожается
        // ⚠️ Вызов не гарантирован при принудительном завершении системой
    }

    // Сохранение состояния при пересоздании
    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        outState.putString("key", "value")
    }

    override fun onRestoreInstanceState(savedInstanceState: Bundle) {
        super.onRestoreInstanceState(savedInstanceState)
        val value = savedInstanceState.getString("key")
    }
}
```

**Pitfalls:**
- `onDestroy` **не гарантирован** при нехватке памяти — не полагайся на него для освобождения критических ресурсов
- `onPause` выполняется синхронно до запуска следующей Activity — избегай долгих операций
- Конфигурационные изменения пересоздают Activity: используй `ViewModel` для хранения данных между пересозданиями
- `savedInstanceState` ограничен ~500KB — для больших данных используй `ViewModel` + `SavedStateHandle`
- Запрет пересоздания через `android:configChanges` — крайняя мера, усложняет поддержку

**Connections:**
- [[ViewModel-в-Compose]] — переживает пересоздание Activity
- [[rememberSaveable]] — аналог onSaveInstanceState для composable
- [[Intent-явный-и-неявный]] — запуск Activity через Intent
