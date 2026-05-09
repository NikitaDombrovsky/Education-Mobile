---
created_by: Nikita Dombrosky
sources:
  - Jetpack Compose — ШМР Android 2024
  - Jetpack Compose — ШМР Android 2025
tags:
  - AndroidCore
  - JetpackCompose
  - Библиотеки
created_at: 2026-05-09
updated_at: 2026-05-09
---

# Paging 3 — пагинация списков

**Concept:**
Paging 3 — Jetpack библиотека для постраничной загрузки данных. Загружает данные по мере скролла, автоматически управляет состояниями загрузки (`LoadState`). Интегрируется с Room, Retrofit, LazyColumn.

**Mechanism:**
- `PagingSource` — источник страниц (сеть или БД)
- `Pager` — координирует загрузку, создаёт `PagingData<T>` Flow
- `LazyPagingItems` — Compose-обёртка для LazyColumn
- `RemoteMediator` — network+DB: сеть → кэш → отдача из кэша (offline-first)
- `LoadState` — состояния: `Loading`, `NotLoading`, `Error`

**Состояния LoadState:**
- `loadState.refresh` — первоначальная загрузка / refresh
- `loadState.append` — загрузка следующей страницы
- `loadState.prepend` — загрузка предыдущей страницы

**Code Snippet:**
```kotlin
// build.gradle.kts
implementation("androidx.paging:paging-runtime:3.x.x")
implementation("androidx.paging:paging-compose:3.x.x")

// PagingSource — источник данных
class NewsPagingSource(
    private val api: NewsApi
) : PagingSource<Int, Article>() {

    override suspend fun load(params: LoadParams<Int>): LoadResult<Int, Article> {
        val page = params.key ?: 1
        return try {
            val response = api.getArticles(page = page, pageSize = params.loadSize)
            LoadResult.Page(
                data = response.articles,
                prevKey = if (page == 1) null else page - 1,
                nextKey = if (response.articles.isEmpty()) null else page + 1
            )
        } catch (e: IOException) {
            LoadResult.Error(e)
        } catch (e: HttpException) {
            LoadResult.Error(e)
        }
    }

    override fun getRefreshKey(state: PagingState<Int, Article>): Int? {
        return state.anchorPosition?.let { anchor ->
            state.closestPageToPosition(anchor)?.prevKey?.plus(1)
                ?: state.closestPageToPosition(anchor)?.nextKey?.minus(1)
        }
    }
}

// Repository
class NewsRepository(private val api: NewsApi) {
    fun getNewsPaged(): Flow<PagingData<Article>> = Pager(
        config = PagingConfig(
            pageSize = 20,
            enablePlaceholders = false,
            prefetchDistance = 3 // начать загрузку за 3 элемента до конца
        ),
        pagingSourceFactory = { NewsPagingSource(api) }
    ).flow
        .cachedIn(/* viewModelScope */) // [TODO: передаётся из ViewModel]
}

// ViewModel
class NewsViewModel(private val repository: NewsRepository) : ViewModel() {
    val news: Flow<PagingData<Article>> = repository.getNewsPaged()
        .cachedIn(viewModelScope) // кэш при rotation
}

// Compose UI
@Composable
fun NewsScreen(viewModel: NewsViewModel = viewModel()) {
    val lazyPagingItems = viewModel.news.collectAsLazyPagingItems()

    LazyColumn {
        items(
            count = lazyPagingItems.itemCount,
            key = lazyPagingItems.itemKey { it.id }
        ) { index ->
            val article = lazyPagingItems[index]
            if (article != null) {
                ArticleItem(article)
            }
        }

        // Состояния загрузки
        when (val appendState = lazyPagingItems.loadState.append) {
            is LoadState.Loading -> item { CircularProgressIndicator() }
            is LoadState.Error -> item {
                TextButton(onClick = { lazyPagingItems.retry() }) {
                    Text("Повторить")
                }
            }
            else -> Unit
        }
    }

    // Refresh state
    when (val refreshState = lazyPagingItems.loadState.refresh) {
        is LoadState.Loading -> Box(Modifier.fillMaxSize()) {
            CircularProgressIndicator(Modifier.align(Alignment.Center))
        }
        is LoadState.Error -> ErrorScreen(
            message = (refreshState.error as? HttpException)?.message ?: "Ошибка",
            onRetry = { lazyPagingItems.refresh() }
        )
        else -> Unit
    }
}
```

**[TODO: Требуется уточнение]**
- `RemoteMediator` — детальная реализация network+Room caching
- `LoadStateAdapter` для RecyclerView (View-based)

**Pitfalls:**
- Не забывать `cachedIn(viewModelScope)` — иначе данные пересоздаются при rotation
- `items(count = lazyPagingItems.itemCount)` — правильный синтаксис; не `items(lazyPagingItems)`
- `lazyPagingItems[index]` может вернуть null для placeholder'ов
- `PagingSource` не является Singleton — новый экземпляр при каждом refresh

**Connections:**
- [[Room]] — Room PoP поддерживает PagingSource из коробки
- [[Retrofit]] — сетевой источник данных
- [[Coroutines-StateFlow-SharedFlow]] — cachedIn использует SharedFlow
