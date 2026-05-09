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

# Firebase Authentication

**Concept:**
Firebase Auth — управление пользователями: регистрация, вход, состояние сессии. Скрывается за Repository паттерном — UI-слой не знает о Firebase SDK. Состояние авторизации → Flow/StateFlow в ViewModel.

**Mechanism:**
- `FirebaseAuth.getInstance()` — синглтон
- `currentUser` — текущий пользователь (null если не авторизован)
- `addAuthStateListener` — слушатель изменений состояния
- Токен Firebase → прикрепляется к сетевым запросам через OkHttp Interceptor
- Всё прячем за `AuthRepository` интерфейс

**Code Snippet:**
```kotlin
// build.gradle.kts
implementation("com.google.firebase:firebase-auth")
implementation("com.google.android.gms:play-services-auth:21.x.x") // для Google Sign-In

// Domain — интерфейс репозитория
interface AuthRepository {
    val currentUser: Flow<User?>
    suspend fun signInWithEmail(email: String, password: String): Result<User>
    suspend fun signInWithGoogle(idToken: String): Result<User>
    suspend fun signOut()
    suspend fun register(email: String, password: String): Result<User>
}

// Data — реализация
class FirebaseAuthRepository @Inject constructor() : AuthRepository {
    private val auth = Firebase.auth

    // Реактивное состояние через callbackFlow
    override val currentUser: Flow<User?> = callbackFlow {
        val listener = FirebaseAuth.AuthStateListener { firebaseAuth ->
            trySend(firebaseAuth.currentUser?.toUser())
        }
        auth.addAuthStateListener(listener)
        awaitClose { auth.removeAuthStateListener(listener) }
    }

    override suspend fun signInWithEmail(
        email: String,
        password: String
    ): Result<User> = withContext(Dispatchers.IO) {
        runCatching {
            val result = auth.signInWithEmailAndPassword(email, password).await()
            result.user?.toUser() ?: error("User is null")
        }
    }

    override suspend fun register(
        email: String,
        password: String
    ): Result<User> = withContext(Dispatchers.IO) {
        runCatching {
            val result = auth.createUserWithEmailAndPassword(email, password).await()
            result.user?.toUser() ?: error("User is null")
        }
    }

    override suspend fun signInWithGoogle(idToken: String): Result<User> {
        val credential = GoogleAuthProvider.getCredential(idToken, null)
        return withContext(Dispatchers.IO) {
            runCatching {
                val result = auth.signInWithCredential(credential).await()
                result.user?.toUser() ?: error("User is null")
            }
        }
    }

    override suspend fun signOut() {
        auth.signOut()
    }

    private fun FirebaseUser.toUser() = User(
        id = uid,
        email = email ?: "",
        displayName = displayName ?: ""
    )
}

// Google Sign-In в Activity/Composable
val googleSignInLauncher = rememberLauncherForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    val task = GoogleSignIn.getSignedInAccountFromIntent(result.data)
    try {
        val account = task.getResult(ApiException::class.java)
        val idToken = account.idToken ?: return@rememberLauncherForActivityResult
        viewModel.signInWithGoogle(idToken)
    } catch (e: ApiException) {
        // Handle error
    }
}

Button(onClick = {
    val signInIntent = GoogleSignIn.getClient(
        context,
        GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
            .requestIdToken(WEB_CLIENT_ID)
            .requestEmail()
            .build()
    ).signInIntent
    googleSignInLauncher.launch(signInIntent)
}) { Text("Sign in with Google") }

// Auth Token Interceptor для OkHttp
class AuthTokenInterceptor(
    private val authRepository: AuthRepository
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val token = runBlocking {
            Firebase.auth.currentUser?.getIdToken(false)?.await()?.token
        }
        val request = chain.request().newBuilder()
            .apply { token?.let { header("Authorization", "Bearer $it") } }
            .build()
        return chain.proceed(request)
    }
}
```

**[TODO: Требуется уточнение]**
- Рефрешинг Firebase токена (он истекает каждый час, `getIdToken(true)` для форс-обновления)
- Anonymous authentication синтаксис

**Pitfalls:**
- Не обращайся к `Firebase.auth` напрямую из ViewModel → только через Repository
- Токен Firebase истекает каждый час; используй `getIdToken(forceRefresh: Boolean)` в интерсепторе
- `currentUser` не null ≠ токен действителен; проверяй через `getIdToken`
- Google Sign-In: `WEB_CLIENT_ID` — это OAuth client ID для Web, не Android

**Connections:**
- [[OkHttp-interceptors]] — Auth token interceptor
- [[Hilt-основы-DI]] — инъекция AuthRepository
- [[Clean-Architecture-UseCases]] — AuthRepository в Domain layer
