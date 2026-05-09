---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/Kotlin/Ktor.md
tags:
  - Kotlin
  - Ktor
  - Ktor_Client
  - Networking
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Ktor — основы

**Concept:**
Ktor — фреймворк от JetBrains для построения асинхронных серверов и HTTP-клиентов на Kotlin. Построен поверх корутин — весь I/O неблокирующий «из коробки». Альтернатива Retrofit для Kotlin Multiplatform.

**Mechanism:**
Ktor использует плагинную архитектуру: базовый движок минимален, функциональность добавляется через `install()`. Для клиента — `HttpClient` с настраиваемыми engine (OkHttp на Android, CIO для KMP). Каждый запрос — suspend-функция, выполняется в корутине без блокировки потока.

Ключевые характеристики:
- **Coroutines-first**: нет callback API — только suspend-функции
- **Multiplatform**: один клиент для Android и iOS (через Kotlin/Native)
- **Гибкость**: подключай только нужные плагины (Serialization, Auth, Logging, ContentNegotiation)

**Code Snippet:**
```kotlin
// Добавить зависимости (build.gradle.kts):
// implementation("io.ktor:ktor-client-android:2.x.x")
// implementation("io.ktor:ktor-client-content-negotiation:2.x.x")
// implementation("io.ktor:ktor-serialization-kotlinx-json:2.x.x")

import io.ktor.client.*
import io.ktor.client.engine.android.*
import io.ktor.client.plugins.contentnegotiation.*
import io.ktor.client.request.*
import io.ktor.client.statement.*
import io.ktor.serialization.kotlinx.json.*

// Создание клиента
val client = HttpClient(Android) {
    install(ContentNegotiation) {
        json() // kotlinx.serialization
    }
}

// GET-запрос
suspend fun fetchUsers(): List<User> {
    return client.get("https://api.example.com/users").body()
}

// POST-запрос с телом
suspend fun createUser(user: User): User {
    return client.post("https://api.example.com/users") {
        contentType(ContentType.Application.Json)
        setBody(user)
    }.body()
}

// Закрытие клиента (важно!)
client.close()

// Использование в ViewModel
class UserViewModel : ViewModel() {
    fun loadUsers() = viewModelScope.launch {
        try {
            val users = fetchUsers()
            _uiState.value = UiState.Success(users)
        } catch (e: Exception) {
            _uiState.value = UiState.Error(e.message)
        }
    }
}
```

**Pitfalls:**
- `client.close()` обязателен — не закрытый клиент удерживает ресурсы (потоки, соединения)
- Инстанс `HttpClient` — тяжёлый объект, создавать один раз (синглтон через DI)
- Ktor клиент не добавляет автоматически retry-логику — реализуй через `HttpRequestRetry` плагин
- Десериализация требует `@Serializable` на data class и правильного плагина (`kotlinx.serialization`)

**Connections:**
- [[Retrofit]] — альтернативный HTTP-клиент, только для Android/JVM
- [[Coroutines]] — Ktor построен поверх корутин, все запросы — suspend-функции
- [[Hilt-основы-DI]] — `HttpClient` инжектируется как синглтон через Hilt
