---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - Kotlin
  - Room
  - DB
created_at: 2026-04-23
updated_at: 2026-04-23
---

# Room

**Concept:**
Room — ORM-обёртка над SQLite от Android Jetpack. Компилирует SQL-запросы во время сборки (ошибки в запросах → краш сборки, не рантайма). Нативно поддерживает `suspend`-функции и `Flow` для реактивных запросов.

**Mechanism:**
Три основных компонента:
- `@Entity` — таблица в БД (data class)
- `@Dao` — интерфейс с SQL-запросами
- `@Database` — точка входа: регистрирует Entity и Dao, управляет версией схемы

Миграции: при изменении схемы нужно предоставить `Migration` объект. Без миграции и `fallbackToDestructiveMigration()` → краш при обновлении.

**Code Snippet:**
```kotlin
// 1. Entity — таблица
@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    @ColumnInfo(name = "user_name") val name: String,
    val email: String,
    val createdAt: Long = System.currentTimeMillis()
)

// ForeignKey
@Entity(
    tableName = "posts",
    foreignKeys = [ForeignKey(
        entity = UserEntity::class,
        parentColumns = ["id"],
        childColumns = ["user_id"],
        onDelete = ForeignKey.CASCADE
    )],
    indices = [Index("user_id")]
)
data class PostEntity(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val userId: Int,
    val content: String
)

// 2. DAO — запросы
@Dao
interface UserDao {
    @Query("SELECT * FROM users")
    fun observeAll(): Flow<List<UserEntity>> // Flow — реактивный запрос

    @Query("SELECT * FROM users WHERE id = :id")
    suspend fun getById(id: Int): UserEntity?

    @Query("SELECT * FROM users WHERE user_name LIKE '%' || :query || '%'")
    fun search(query: String): Flow<List<UserEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(user: UserEntity): Long // возвращает rowId

    @Insert
    suspend fun insertAll(users: List<UserEntity>)

    @Update
    suspend fun update(user: UserEntity)

    @Delete
    suspend fun delete(user: UserEntity)

    @Query("DELETE FROM users WHERE id = :id")
    suspend fun deleteById(id: Int)

    // Transaction — атомарная операция
    @Transaction
    suspend fun replaceAll(users: List<UserEntity>) {
        deleteAll()
        insertAll(users)
    }

    @Query("DELETE FROM users")
    suspend fun deleteAll()
}

// 3. Database
@Database(
    entities = [UserEntity::class, PostEntity::class],
    version = 2,
    exportSchema = true // сохраняет схему в json для истории миграций
)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
    abstract fun postDao(): PostDao
}

// TypeConverter — для нестандартных типов
class Converters {
    @TypeConverter
    fun fromList(list: List<String>): String = Json.encodeToString(list)

    @TypeConverter
    fun toList(string: String): List<String> = Json.decodeFromString(string)
}

// 4. Создание БД (Hilt)
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app_db")
            .addMigrations(MIGRATION_1_2)
            .build()

    @Provides
    fun provideUserDao(db: AppDatabase): UserDao = db.userDao()
}

// Миграция схемы
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE users ADD COLUMN phone TEXT DEFAULT NULL")
    }
}

// 5. Репозиторий
class UserRepository(private val dao: UserDao) {
    fun observeUsers(): Flow<List<User>> = dao.observeAll()
        .map { entities -> entities.map { it.toDomain() } }

    suspend fun saveUser(user: User) = dao.insert(user.toEntity())
}
```

**Pitfalls:**
- `Flow`-запросы в DAO **не** требуют `suspend` — Room сам управляет подпиской
- `@Insert`/`@Update`/`@Delete` требуют `suspend` или возвращают `Single`/`Observable` (RxJava)
- Без `exportSchema = true` и `addMigrations()` — при смене версии все данные удалятся
- `@Transaction` нужен для нескольких DAO-операций в одном атомарном блоке
- Не держи `AppDatabase` живым без `@Singleton` — создание БД дорого

**Connections:**
- [[Flow]] — `Flow<List<T>>` из DAO для реактивных запросов
- [[Coroutines]] — suspend функции в DAO
- [[MVVM-Hilt-в-Compose]] — Room через Hilt DI
- [[DataStore]] — для простых key-value данных вместо Room
