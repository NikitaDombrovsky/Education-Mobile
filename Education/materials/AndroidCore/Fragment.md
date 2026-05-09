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

# Fragment — использование в гибридных приложениях

**Concept:**
Fragment — контроллер UI, которому Activity делегирует управление экраном или его частью. Всегда живёт внутри Activity-хоста. Ключевая роль: повторное использование UI и поддержка гибридных Compose+View приложений.

**Mechanism:**

**Lifecycle фрагмента:**
```
onAttach → onCreate → onCreateView → onViewCreated
→ onStart → onResume
→ onPause → onStop
→ onDestroyView → onDestroy → onDetach
```

- `onCreateView` — инфлейт XML разметки (View-based)
- `onViewCreated` — настройка наблюдателей LiveData/Flow, слушателей
- `onDestroyView` — view уничтожается, но объект Fragment может жить в back stack
- Аргументы → через `Bundle` в `arguments`, не через конструктор

**FragmentManager:**
- `supportFragmentManager` — из Activity
- `parentFragmentManager` / `childFragmentManager` — из Fragment
- Транзакции: `add`, `replace`, `remove` + `commit()`

**Code Snippet:**
```kotlin
// Создание фрагмента — паттерн newInstance
class DetailFragment : Fragment() {

    companion object {
        private const val ARG_ID = "item_id"

        fun newInstance(id: String) = DetailFragment().apply {
            arguments = bundleOf(ARG_ID to id)
        }
    }

    private val itemId: String by lazy {
        requireArguments().getString(ARG_ID)!!
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Инициализация без UI
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View = inflater.inflate(R.layout.fragment_detail, container, false)

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // Настройка UI и наблюдателей
        viewLifecycleOwner.lifecycleScope.launch {
            viewModel.uiState.collect { render(it) }
        }
    }
}

// FragmentManager — транзакции
supportFragmentManager.beginTransaction()
    .replace(R.id.fragment_container, DetailFragment.newInstance("123"))
    .addToBackStack("detail") // добавить в back stack
    .commit()

// Поиск фрагмента
val fragment = supportFragmentManager.findFragmentByTag("detail")
val fragment2 = supportFragmentManager.findFragmentById(R.id.fragment_container)

// Возврат по тегу
supportFragmentManager.popBackStack("home", 0)

// Гибридный Compose внутри Fragment
class HomeFragment : Fragment() {
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View = ComposeView(requireContext()).apply {
        // Важно: setViewCompositionStrategy для корректного lifecycle
        setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
        setContent {
            MaterialTheme {
                HomeScreen(viewModel = viewModel())
            }
        }
    }
}

// Fragment как interlayer: навигация от Compose к Fragment
// NavHostFragment для Compose Navigation в fragment-based приложении
// В nav_graph.xml:
// <fragment android:name="androidx.navigation.fragment.NavHostFragment" ... />
```

**Pitfalls:**
- Не передавай данные через конструктор — Fragment может пересоздаться системой без твоего конструктора
- `view.findViewById` только после `onCreateView`; лучше ViewBinding
- `getActivity()` может вернуть null — используй `requireActivity()`
- `onDestroyView` ≠ `onDestroy` — Fragment живёт, view уничтожается (утечки через view references)
- `ComposeView` без `setViewCompositionStrategy` → Composition не удаляется при `onDestroyView`

**Connections:**
- [[Activity-Lifecycle]] — lifecycle хоста определяет lifecycle Fragment
- [[Tasks-BackStack-BackHandler]] — addToBackStack для навигации
- [[JetpackCompose-Navigation]] — Navigation Compose как альтернатива Fragment-навигации
