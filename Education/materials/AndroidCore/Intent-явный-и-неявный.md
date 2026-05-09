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

# Intent — явный и неявный

**Concept:**
`Intent` — описание «намерения» выполнить действие. Activity не создаётся через конструктор — только через Intent. **Явный** — указываешь конкретный класс. **Неявный** — описываешь действие, система ищет обработчика.

**Mechanism:**
- **Явный Intent**: `Intent(context, TargetActivity::class.java)` — точный адресат
- **Неявный Intent**: `Intent(Intent.ACTION_VIEW, uri)` — система ищет подходящую Activity по `intent-filter` в манифесте
- Данные передаются через `extras` (Bundle) — ключ/значение
- Ограничение на размер Bundle: ~500KB–1MB, превышение → `TransactionTooLargeException`
- `android:exported="true"` — обязателен для Activity с `intent-filter` (с Android 12)

**Code Snippet:**
```kotlin
// Явный Intent — конкретная Activity
val explicitIntent = Intent(context, DetailActivity::class.java).apply {
    putExtra("item_id", 42)
    putExtra("item_title", "Заголовок")
}
startActivity(explicitIntent)

// Чтение extras в целевой Activity
class DetailActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val itemId = intent.getIntExtra("item_id", -1)
        val title = intent.getStringExtra("item_title")
    }
}

// Неявный Intent — открыть URL в браузере
val browserIntent = Intent(Intent.ACTION_VIEW, Uri.parse("https://google.com"))
startActivity(browserIntent)

// Поделиться текстом
val shareIntent = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(Intent.EXTRA_TEXT, "Текст для шаринга")
}
startActivity(Intent.createChooser(shareIntent, "Поделиться через"))

// Передача Parcelable объекта
@Parcelize
data class User(val id: Int, val name: String) : Parcelable

val intent = Intent(context, ProfileActivity::class.java).apply {
    putExtra("user", user) // Parcelable
}
val receivedUser: User? = intent.getParcelableExtra("user")

// Intent-filter в AndroidManifest.xml
// <activity android:name=".MainActivity" android:exported="true">
//     <intent-filter>
//         <action android:name="android.intent.action.MAIN" />
//         <category android:name="android.intent.category.LAUNCHER" />
//     </intent-filter>
//     <!-- Deep Link -->
//     <intent-filter>
//         <action android:name="android.intent.action.VIEW" />
//         <category android:name="android.intent.category.DEFAULT" />
//         <category android:name="android.intent.category.BROWSABLE" />
//         <data android:scheme="https" android:host="myapp.com" />
//     </intent-filter>
// </activity>

// Результат из Activity (современный способ)
val launcher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == RESULT_OK) {
        val data = result.data?.getStringExtra("result_key")
    }
}
launcher.launch(Intent(context, PickerActivity::class.java))
```

**Pitfalls:**
- Для крупных объектов не используй Intent extras — только ID, затем загружай через репозиторий
- `startActivityForResult` устарел → используй `ActivityResultContracts`
- Неявный Intent может упасть с `ActivityNotFoundException` если нет обработчика — проверяй через `resolveActivity()`
- `android:exported="false"` (по умолчанию) + intent-filter → краш на Android 12+

**Connections:**
- [[Activity-Lifecycle]] — Activity запускается через Intent
- [[Deep-Linking]] — Intent-filter для обработки внешних ссылок
- [[Runtime-Permissions]] — некоторые разрешения связаны с Intent (CALL_PHONE, CAMERA)
