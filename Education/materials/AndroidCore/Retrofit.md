---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - Retrofit
  - Networking
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Retrofit

**Concept:**
Retrofit — типобезопасный HTTP-клиент для Android. Описываешь API как интерфейс с аннотациями → Retrofit генерирует реализацию. Нативно поддерживает `suspend`-функции (Coroutines). Конвертация JSON ↔ объекты через Converter (Gson, Moshi, kotlinx.serialization).

**Mechanism:**
- `@GET`, `@POST`, `@PUT`, `@DELETE` — описывают HTTP-метод и путь
- `@Path` — подставляет значение в путь: `"users/{id}"`
- `@Query` — query-параметр: `?page=1`
- `@Body` — тело запроса (JSON)
- `@Header` / `@Headers` — заголовки запроса
- `OkHttpClient` — нижний уровень: интерцепторы, таймауты, логирование
- `Interceptor` — добавляет заголовки (авторизация), логирует трафик

**Code Snippet:**
```kotlin
// 1. API интерфейс
interface UserApi {
    @GET("users/{id}")
    suspend fun getUser(@Path("id") id: Int): UserDto

    @GET("users")
    suspend fun getUsers(
        @Query("page") page: Int,
        @Query("limit") limit: Int = 20
    ): List<UserDto>

    @POST("users")
    suspend fun createUser(@Body user: CreateUserRequest): UserDto

    @DELETE("users/{id}")
    suspend fun deleteUser(@Path("id") id: Int): Response<Unit>
}

// 2. OkHttpClient — логирование + авторизация
val okHttpClient = OkHttpClient.Builder()
    .addInterceptor { chain ->
        val request = chain.request().newBuilder()
            .addHeader("Authorization", "Bearer ${tokenStorage.getToken()}")
            .build()
        chain.proceed(request)
    }
    .addInterceptor(HttpLoggingInterceptor().apply {
        level = HttpLoggingInterceptor.Level.BODY // только в debug!
    })
    .connectTimeout(30, TimeUnit.SECONDS)
    .build()

// 3. Retrofit instance
val retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/") // обязательно заканчивать на /
    .client(okHttpClient)
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val api: UserApi = retrofit.create(UserApi::class.java)

// 4. Репозиторий с обработкой ошибок
class UserRepository(private val api: UserApi) {

    suspend fun getUser(id: Int): Result<User> = runCatching {
        api.getUser(id).toDomain()
    }

    suspend fun getUserSafe(id: Int): NetworkResult<User> = try {
        NetworkResult.Success(api.getUser(id).toDomain())
    } catch (e: HttpException) {
        NetworkResult.HttpError(code = e.code(), message = e.message())
    } catch (e: IOException) {
        NetworkResult.NetworkError
    }
}

sealed class NetworkResult<out T> {
    data class Success<T>(val data: T) : NetworkResult<T>()
    data class HttpError(val code: Int, val message: String?) : NetworkResult<Nothing>()
    object NetworkError : NetworkResult<Nothing>()
}

// 5. Hilt-модуль
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides @Singleton
    fun provideRetrofit(client: OkHttpClient): Retrofit = Retrofit.Builder()
        .baseUrl(BuildConfig.BASE_URL)
        .client(client)
        .addConverterFactory(GsonConverterFactory.create())
        .build()

    @Provides @Singleton
    fun provideUserApi(retrofit: Retrofit): UserApi = retrofit.create(UserApi::class.java)
}
```

**Pitfalls:**
- `baseUrl` обязательно заканчивается на `/`
- `HttpLoggingInterceptor.Level.BODY` в release — утечка данных пользователей
- Не перехватывай `CancellationException` в репозитории — Retrofit корректно отменяет запрос при отмене корутины
- DTO ↔ Domain маппинг только в репозитории — не тащи Retrofit-модели в ViewModel
- `@Body` не совместим с `@FormUrlEncoded` — для форм: `@Field`

**Connections:**
- [[Coroutines]] — suspend-функции в Retrofit
- [[MVVM-Hilt-в-Compose]] — Retrofit через Hilt DI
- [[Flow]] — `callbackFlow` для WebSocket-потоков
