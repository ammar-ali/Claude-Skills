---
name: android-architecture
description: Overall Android app architecture with MVVM, the repository pattern, unidirectional state, coroutines/Flow, dependency injection, WorkManager and testing, using XML Views (ViewBinding, RecyclerView). Use when asked to structure a new Android app, add a feature or screen in the right layer, decide where code belongs, refactor an Activity/Fragment with too much logic, introduce ViewModels or repositories, or review an app's architecture. Not tied to any one project.
---

# Android architecture: MVVM + repository (XML Views)

## 1. The idea in one paragraph
Three layers, dependencies point **inward only**: **UI** (Activity/Fragment, XML, adapters) shows state and forwards user actions -> **ViewModel** holds screen state, runs the screen's logic and calls the data layer -> **Data** (repositories + data sources) owns where data comes from and how it is stored. The UI knows the ViewModel; the ViewModel knows repositories; repositories know data sources. Nothing in the data layer imports a View, Activity or Fragment. Decisions (rules, calculations) live in plain Kotlin classes with no Android types so they can be unit-tested in milliseconds.

```
UI (Fragment/Activity + XML)  --events-->  ViewModel  --calls-->  Repository  -->  DataSources
        ^                                      |                        (Room, DataStore, network, files, OS APIs)
        '-----------  UiState (StateFlow)  ----'
```

## 2. Project layout (single module is fine; split into modules only when build time or team size demands it)
Package by **feature**, with shared layers beside them:
```
app/src/main/java/<pkg>/
  App.kt                       Application: init crash/analytics, create the app container, schedule work
  di/ or AppContainer.kt       dependency creation (manual or Hilt/Koin)
  core/ (or util/)             small shared helpers: formatting, permissions helper, result types, dispatchers
  data/
    <thing>/ Repository.kt (interface) + RepositoryImpl.kt
             local/  (Room DAO + entities, DataStore, files)    remote/  (API service, DTOs)    mapper/
    model/   domain models (plain data classes the UI and rules use)
  domain/ (optional)           use cases + pure rules, only when logic is shared by several ViewModels or complex
  feature/<name>/
    <Name>Fragment.kt / Activity   UI only
    <Name>ViewModel.kt             state + actions
    <Name>UiState.kt               data class / sealed interface + one-shot events
    <Name>Adapter.kt               RecyclerView ListAdapter + ViewHolders
  work/                        WorkManager workers (thin: call repositories/use cases)
  analytics/                   one wrapper for all tracking (see the analytics-events skill)
res/layout/ fragment_<name>.xml, item_<name>.xml   (ViewBinding on)
```
Rule of thumb for where a class goes: if it needs a `View`, it is UI; if it holds screen state, it is a ViewModel; if it decides something, it is a plain rules/use-case class; if it fetches or saves something, it is a repository or data source.

## 3. UI layer (XML Views)
- Enable ViewBinding (`buildFeatures { viewBinding = true }`); never `findViewById` in new code. In Fragments null the binding in `onDestroyView`.
- UI does three things only: render `UiState`, send user actions to the ViewModel (`viewModel.onRetryClicked()`), perform one-shot UI effects (navigation, snackbar, permission request, share sheet).
- Collect state safely, tied to the view lifecycle:
```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { viewModel.state.collect(::render) }
        launch { viewModel.events.collect(::handle) }
    }
}
```
- `render(state)` is a pure mapping from state to views (set text, visibility, submit list). No business logic, no `if (user.isPro && ...)` decisions: those come from the ViewModel as ready-to-show fields.
- Lists: `RecyclerView` + `ListAdapter` + `DiffUtil` (stable ids), click lambdas passed in, no I/O in `onBindViewHolder`; images through an image loader.
- Handle configuration change by design (ViewModel survives); do not use `android:configChanges` to avoid it.

## 4. ViewModel
- One ViewModel per screen (not per Activity if a Fragment hosts the screen). Extends `androidx.lifecycle.ViewModel`; no `Context`/View/Fragment references (use `AndroidViewModel` only when an application Context is truly needed, preferably inject a repository instead).
- **State:** a single immutable `UiState` exposed as `StateFlow<UiState>`; modified only inside the ViewModel (`_state.update { it.copy(...) }`).
```kotlin
data class ListUiState(
    val loading: Boolean = true,
    val items: List<ItemRow> = emptyList(),
    val error: UiError? = null,
    val empty: Boolean = false,
)
sealed interface ListEvent { data class OpenDetail(val id: String) : ListEvent; data class ShowMessage(@StringRes val res: Int) : ListEvent }
class ListViewModel(private val repo: ItemRepository, private val dispatchers: Dispatchers = Dispatchers) : ViewModel() {
    private val _state = MutableStateFlow(ListUiState())
    val state: StateFlow<ListUiState> = _state.asStateFlow()
    private val _events = Channel<ListEvent>(Channel.BUFFERED)
    val events = _events.receiveAsFlow()
    init { load() }
    fun load() = viewModelScope.launch {
        _state.update { it.copy(loading = true, error = null) }
        repo.items().fold(
            onSuccess = { list -> _state.update { it.copy(loading = false, items = list.map(::toRow), empty = list.isEmpty()) } },
            onFailure = { e -> _state.update { it.copy(loading = false, error = e.toUiError()) } })
    }
    fun onItemClicked(id: String) { _events.trySend(ListEvent.OpenDetail(id)) }
}
```
- **One-shot events** (navigate, toast) go through a `Channel`/`SharedFlow`, never as a boolean in state (they replay after rotation). Persistent facts (loading, error text shown) belong in state.
- Combine several sources with `combine(...).stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)`.
- Survive process death for small values: `SavedStateHandle` (selected id, query text, scroll anchor). Big data is reloaded from the repository, not saved.
- Launch work in `viewModelScope`; inject dispatchers so tests control them; never `GlobalScope`; cancel/replace jobs for search-as-you-type (`debounce`, `flatMapLatest`).
- ViewModel never starts activities, shows dialogs or reads resources directly; it emits events or string resource ids.

## 5. Repository pattern
- A repository is the single source of truth for one kind of data. The ViewModel asks "give me items", never "call this endpoint and then write to this table".
- **Interface in the data package, implementation behind it**, so ViewModels and tests depend on the interface:
```kotlin
interface ItemRepository {
    fun observeItems(): Flow<List<Item>>         // live data (e.g. from Room)
    suspend fun refresh(): Result<Unit>          // sync from remote into local
    suspend fun item(id: String): Result<Item>
    suspend fun save(item: Item): Result<Unit>
}
```
- Implementation coordinates data sources: local (Room/DataStore/files), remote (Retrofit/Ktor), and OS (MediaStore, UsageStats, battery). Map DTO/entity <-> domain model in mapper functions; never leak DTOs or Room entities to the UI.
- Offline-first when data is remote: UI observes the local database (`Flow`), `refresh()` fetches and writes; errors from refresh do not erase what is shown.
- Wrap main-safety inside the repository (`withContext(ioDispatcher)`) so callers can call from any dispatcher. Use `Result`/sealed types for expected failures (no network, not found, permission missing); let programmer errors throw. Pass cancellation through (`CancellationException` is rethrown, never swallowed by `runCatching`).
- Caching: in-memory cache with an explicit lifetime, or the database; never stale singletons that survive account/logout changes.
- Wrap platform APIs (`PackageManager`, `StorageStatsManager`, `BatteryManager`, `ContentResolver`) in small data sources or repositories behind an interface; this is what lets the logic be unit-tested without a device.

## 6. Domain layer (optional, add when it earns its place)
- **Rules / calculators**: pure functions or small objects (`fun choosePlan(offered, preference)`, `fun isExpired(now, deadline)`, `fun bucketSize(bytes)`). No Context, no I/O, time and randomness passed in. These are the most valuable and cheapest tests.
- **Use cases** (`class CleanJunkUseCase(repo, rules) { suspend operator fun invoke(...) }`) only when logic is shared by several ViewModels or has several steps across repositories. Do not create pass-through use cases that only call one repository method.

## 7. Dependency injection
- Start with a **manual container** created in `Application` (one place builds repositories, workers get them from it); ViewModels via a `ViewModelProvider.Factory`/`viewModels { factory }`. Move to Hilt/Koin when the graph grows or when many classes need scoped dependencies. Either way: constructors take their dependencies; no hidden `Singleton.getInstance()` inside classes you want to test; objects only for stateless helpers or true app-wide services.
- Scope: application-wide = repositories, database, API client, analytics; screen = ViewModel; never hold an Activity in a longer-lived object.

## 8. Concurrency rules
Main thread for UI only. Disk, network, heavy computation off-main through injected dispatchers. Structured concurrency: coroutines are launched from a scope with a lifecycle (`viewModelScope`, `lifecycleScope`, a worker). Expose `suspend` functions or `Flow`, not callbacks. Long-running or must-complete work goes to **WorkManager** (constraints, backoff, unique work names, expedited only if truly user-visible); foreground services only for ongoing user-visible tasks. Collect Flows with `repeatOnLifecycle`; no `LiveData` for new code unless the project already uses it.

## 9. Cross-cutting concerns (one place each)
- **Analytics/crash reporting:** one wrapper object/interface that adds common properties and enforces the allowlist; call it from ViewModels (events about user intent) and repositories/workers (events about outcomes), never raw SDK calls scattered in views. See the analytics-events skill.
- **Errors:** map exceptions to a small set of user-facing error types in the data/ViewModel layer; log non-fatals with a feature and stage; never show raw exception text.
- **Settings/flags:** preferences/DataStore behind a repository (`SettingsRepository` exposing `Flow`); remote config read through the same repository.
- **Permissions and system dialogs:** requested by the UI (needs an Activity); the ViewModel exposes "permission needed" state/event and receives the result.
- **Navigation:** Navigation component (single Activity + Fragments) or explicit intents; the ViewModel emits "navigate" events, the UI performs them; screens are addressable by route/arguments so deep links and notifications can open them.
- **Strings:** all user text in resources; ViewModel emits `@StringRes` ids or small text models, UI resolves them.
- **Logging:** a thin logger, off or limited in release; no personal data.

## 10. Testing by layer
- **Rules/use cases:** plain JUnit, no Android, many cases (see the unit-tests skill).
- **ViewModels:** JUnit + `kotlinx-coroutines-test` (`runTest`, a test dispatcher injected), fake repositories; assert the sequence of `UiState` values and emitted events for each action.
- **Repositories:** fake data sources/in-memory Room (Robolectric or instrumented for Room), MockWebServer for the API; test mapping, caching, error handling.
- **UI:** a few Espresso/instrumented tests for critical flows and rendering of key states; keep UI thin so it needs little testing.
- **Workers:** `TestListenableWorkerBuilder` with fake dependencies.

## 11. Anti-patterns to flag and fix
Logic or I/O in Activities/Fragments/adapters; `Context`/View references in ViewModels; a ViewModel holding a Fragment callback; mutable state exposed publicly; navigation or toasts as state booleans; the repository returning DTOs/entities or Android views; repositories calling ViewModels; singletons with hidden global state; `GlobalScope`/unscoped coroutines; swallowing `CancellationException`; `runBlocking` on the main thread; god ViewModels with many unrelated responsibilities; pass-through use cases; one giant `Util` object; duplicated rules in two screens; creating channels/analytics/permissions ad hoc in screens.

## 12. Task: add a feature / screen
1. Name the screen's states (loading, content, empty, error, permission needed, offline) and user actions.
2. Write the `UiState` and events; write the rules as pure functions and test them first.
3. Add or extend the repository interface for the data needed; implement it; map to domain models.
4. Write the ViewModel with fakes in tests: each action -> state sequence.
5. Build the layout (ViewBinding), fragment `render`/`handle`, adapter with DiffUtil.
6. Wire dependencies in the container/factory; add analytics events through the wrapper; strings in all languages.
7. Run unit tests; run the app on an emulator and check rotation, process death, back stack, and the empty/error states.

## 13. Task: refactor an existing screen
Find the logic in the UI (grep for conditions, I/O, `Thread`, `AsyncTask`, callbacks). Step 1: extract pure rules and cover them with tests (no behaviour change). Step 2: move data access behind a repository interface. Step 3: introduce the ViewModel with `UiState`, move the logic over, make the UI render only. Keep each step shippable; never mix a refactor with a behaviour change in the same commit.

## 14. Task: review an app's architecture
Report: layer violations with file:line (UI importing data classes, data importing UI), where state lives and who can mutate it, lifecycle-unsafe collection, leaks (Activity/Context in long-lived objects), main-thread I/O, untestable singletons, duplicated rules, missing tests per layer, and the cheapest next refactors ranked by risk reduction. Recommend small steps; do not propose a rewrite.
