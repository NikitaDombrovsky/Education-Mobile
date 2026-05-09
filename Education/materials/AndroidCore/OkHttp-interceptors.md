---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
  - Networking
  - Библиотеки
created_at: 2026-05-09
updated_at: 2026-05-09
---

# OkHttp — интерсепторы, логирование, кеширование

**Concept:**
OkHttp — HTTP-клиент для Android/JVM. Фундамент под Retrofit. Интерсепторы (Interceptors) — механизм перехвата запросов/ответов для добавления headers, логирования, кэширования. Один экземпляр `OkHttpClient` на приложение.

**Mechanism:**

**Типы интерсепторов:**
| Тип | Когда срабатывает | Использование |
|---|---|---|
| Application (`addInterceptor`) | Всегда, один раз (в т.ч. из кэша) | Auth headers, логирование запросов |
| Network (`addNetworkInterceptor`) | Только реальный сетевой запрос | Сжатие, retry, TLS-детали |

**Code Snippet:**
```kotlin
// Auth Interceptor — добавляет token ко всем запросам
class AuthInterceptor(private val tokenProvider: () -> String) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val original = chain.request()
        val request = original.newBuilder()
            .header("Authorization", "Bearer ${tokenProvider()}")
            .addHeader("X-Platform", "Android")
            .build()
        return chain.proceed(request)
    }
}

// Logging Interceptor (через OkHttp Logging Interceptor library)
// implementation("com.squareup.okhttp3:logging-interceptor:4.x.x")
val loggingInterceptor = HttpLoggingInterceptor().apply {
    level = if (BuildConfig.DEBUG)
        HttpLoggingInterceptor.Level.BODY
    else
        HttpLoggingInterceptor.Level.NONE
}

// Retry Interceptor
class RetryInterceptor(private val maxRetries: Int = 3) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        var response = chain.proceed(chain.request())
        var retryCount = 0
        while (!response.isSuccessful && retryCount < maxRetries) {
            retryCount++
            response.close()
            response = chain.proceed(chain.request())
        }
        return response
    }
}

// Настройка OkHttpClient
val cache = Cache(
    directory = context.cacheDir,
    maxSize = 10L * 1024 * 1024 // 10 МБ
)

val okHttpClient = OkHttpClient.Builder()
    .addInterceptor(AuthInterceptor { tokenStorage.getToken() })
    .addInterceptor(loggingInterceptor)
    .addNetworkInterceptor(RetryInterceptor())
    .cache(cache)
    .connectTimeout(30, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .build()

// Интеграция с Retrofit
val retrofit = Retrofit.Builder()
    .baseUrl(BASE_URL)
    .client(okHttpClient)
    .addConverterFactory(GsonConverterFactory.create())
    .build()

// Query parameters через интерсептор
class ApiKeyInterceptor(private val apiKey: String) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val url = chain.request().url.newBuilder()
            .addQueryParameter("api_key", apiKey)
            .build()
        return chain.proceed(chain.request().newBuilder().url(url).build())
    }
}

// Certificate Pinning (защита от MITM)
val certificatePinner = CertificatePinner.Builder()
    .add("example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
    .build()

OkHttpClient.Builder()
    .certificatePinner(certificatePinner)
    .build()
```

**Pitfalls:**
- Один `OkHttpClient` на приложение — не создавай новый при каждом запросе (пул соединений!)
- `HttpLoggingInterceptor.Level.BODY` в production → утечка токенов/паролей в логах
- `chain.proceed()` нужно вызвать ровно один раз в интерсепторе (или больше при retry)
- Кэш работает только если сервер возвращает корректные `Cache-Control` заголовки

**Connections:**
- [[Retrofit]] — OkHttp как сетевой движок под Retrofit
- [[Hilt-основы-DI]] — OkHttpClient как Singleton через Hilt
