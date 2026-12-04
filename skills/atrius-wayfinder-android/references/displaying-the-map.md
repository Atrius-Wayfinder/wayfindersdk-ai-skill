# Displaying the map: fullscreen, embedded, multiple, multi-venue, Jetpack Compose

How to host `LLLocusMapsFragment`, load a venue, know when the map is ready, handle back and lifecycle, and wrap the map for Jetpack Compose.

Sources:
- https://docs.atrius.com/docs/displaying-a-map-2
- https://docs.atrius.com/docs/fullscreen-map-2
- https://docs.atrius.com/docs/embedded-map-2
- https://docs.atrius.com/docs/multiple-embedded-maps
- https://docs.atrius.com/docs/multiple-venues
- https://docs.atrius.com/docs/faq-4 (preloading)
- SDK 4.2.10 source: `LLLocusMapsFragment.kt`, `LLVenueDatabase.kt`, `LLDependencyInjector.kt`. The Compose section is **not in the official docs**.

## Core facts (from 4.2.10 source)

- `com.locuslabs.sdk.llpublic.LLLocusMapsFragment` is an `androidx.fragment.app.Fragment` with a public no-arg constructor. **There is no public `View` or `@Composable` map.** Always host the fragment.
- The host must be a `FragmentActivity`. `AppCompatActivity` is the standard choice and is what the docs and Atrius's own apps use. The fragment uses child fragments and calls `requireActivity()`.
- The fragment forwards its own lifecycle (`onStart`, `onResume`, `onPause`, `onStop`, `onLowMemory`, `onDestroy`, `onSaveInstanceState`) to its internal MapLibre `MapView`. **Do not call `llLocusMapsFragment.onStart()` etc. yourself.** The docs' samples do, but the FragmentManager already drives those calls, so manual forwarding runs them twice.
- `showVenue(...)` builds the map view inside the fragment's view. Call it **only after the fragment's view exists**, so wait for the fragment to reach `STARTED`. Call it again whenever the fragment gets a *new* view, for example after a configuration change.
- Every other "visual API" (`showPOI`, `showSearchResults`, `showDirections*`, `changeMapParams`, `showMarker`, `overrideMapBadge`, `setCurrentLocation`, `setPositioningEnabled`) **throws `IllegalStateException`** if called before loading finishes. "Finished" means the moment `LLDependencyInjector.singleton.onInitializationProgressListener` receives `fractionComplete == PROGRESS_BAR_FRACTION_FINISH` (1.0). Treat that callback as "map ready".
- `showPOI`, `showSearchResults` and the `showDirections*` family first pop the SDK's own UI back to the main screen, cancelling whatever the user was doing.
- `LLDependencyInjector.singleton` listeners are **global**. With several maps, every map reports progress through the same listener, and listeners that capture an Activity leak it unless you clear them (`= null`) when that screen is destroyed.
- SDK UI buttons such as "Edit route" and "End route" call `requireActivity().onBackPressed()`. **Your back handling must route back presses to `hasBackStackItems()` / `popBackStack()`.** Otherwise those buttons close your screen.

## Loading a venue: recommended helper

`LLVenueDatabase.getVenueList(callback)` is synchronous. It runs `runBlocking` on the calling thread and can do disk and network I/O, and the callback fires on that same thread. Prefer the **suspend overload** off the main thread (background use of the data APIs is officially supported):

```kotlin
import com.locuslabs.sdk.llpublic.*
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext

/** Resolves the latest asset version/files for [venueId] and shows it. Call on the main thread. */
suspend fun LLLocusMapsFragment.loadVenue(venueId: String) {
    val venueList: LLVenueList = withContext(Dispatchers.IO) { LLVenueDatabase().getVenueList() }
    val entry: LLVenueListEntry = venueList[venueId.lowercase()]
        ?: throw IllegalArgumentException("Venue '$venueId' is not available for this account")
    if (view == null) return // fragment view destroyed while we were loading
    showVenue(venueId, entry.assetVersion, entry.files)
}
```

- **Take `assetVersion` and `files` from `getVenueList`, not from `getVenueDetails`.** Once a venue is cached, `getVenueDetails` returns the newest version already on disk without asking the server. Passing its `assetVersion`/`venueFiles` to `showVenue` keeps loading that cached version, and new map data is never picked up.
- Venue IDs are lower-cased by the SDK. `LLVenueList` is a `HashMap<String, LLVenueListEntry>` keyed by lower-case venue ID.
- **Ask the user which venue ID(s) to show.** `lax` is a sample venue on the demo account.
- The docs' callback form (`getVenueList(object : LLOnGetVenueListCallback {...})` called from `onFragmentStarted`) also works. It blocks the UI thread while it runs.

## Fullscreen map: Activity + XML (Views)

`res/layout/activity_map.xml`:

```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/llLocusMapsFragment"
        android:name="com.locuslabs.sdk.llpublic.LLLocusMapsFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

    <!-- Loading overlay: the SDK ships the animation and background colour, but it never draws them itself. -->
    <View
        android:id="@+id/loadingBackground"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@color/ll_light_grayish_white" />

    <ImageView
        android:id="@+id/loadingAnimation"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:background="@drawable/ll_navigation_loading_animation"
        android:contentDescription="@string/ll_an_animated_image_letting_you_know_that_that_the_navigation_is_loading" />
</FrameLayout>
```

```kotlin
import android.content.Intent
import android.net.Uri
import android.os.Bundle
import android.graphics.drawable.AnimationDrawable
import android.util.Log
import android.view.View
import android.widget.ImageView
import androidx.activity.addCallback
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity
import androidx.fragment.app.Fragment
import androidx.fragment.app.FragmentManager
import androidx.lifecycle.lifecycleScope
import com.locuslabs.sdk.llpublic.*
import kotlinx.coroutines.launch

class MapActivity : AppCompatActivity() {

    private lateinit var mapFragment: LLLocusMapsFragment
    private var venueShownForView: View? = null
    private var mapReady = false
    private var loadFailed = false

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_map)

        mapFragment = supportFragmentManager
            .findFragmentById(R.id.llLocusMapsFragment) as LLLocusMapsFragment

        registerSdkListeners()
        setLoading(true) // the SDK reports progress but draws no loading UI of its own

        // Load the venue once per fragment view, after the view exists.
        supportFragmentManager.registerFragmentLifecycleCallbacks(
            object : FragmentManager.FragmentLifecycleCallbacks() {
                override fun onFragmentStarted(fm: FragmentManager, f: Fragment) {
                    val v = f.view
                    if (f === mapFragment && v != null && v !== venueShownForView) {
                        venueShownForView = v
                        lifecycleScope.launch {
                            try { mapFragment.loadVenue("lax") } // ask the user for the venue ID
                            catch (t: Throwable) { Log.e("Map", "Could not load venue", t); onLoadFailed() }
                        }
                    }
                }
            }, false
        )

        // Back: let the SDK unwind its own UI first (required; works with predictive back).
        onBackPressedDispatcher.addCallback(this) {
            if (mapFragment.hasBackStackItems()) {
                mapFragment.popBackStack()
            } else {
                isEnabled = false
                onBackPressedDispatcher.onBackPressed()
                isEnabled = true
            }
        }
    }

    private fun registerSdkListeners() {
        val di = LLDependencyInjector.singleton
        di.onInitializationProgressListener = object : LLOnProgressListener {
            override fun onProgressUpdate(fractionComplete: Double, progressDescription: String) {
                if (fractionComplete == PROGRESS_BAR_FRACTION_FINISH) {
                    mapReady = true
                    setLoading(false)
                    onMapReady()
                }
            }
        }
        di.onPOIURLClickedListener = object : LLOnPOIURLClickedListener {
            override fun onPOIURLClicked(url: String) {
                startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(url)))
            }
        }
        di.onPOIPhoneClickedListener = object : LLOnPOIPhoneClickedListener {
            override fun onPOIPhoneClicked(phone: String) {
                startActivity(Intent(Intent.ACTION_DIAL, Uri.parse("tel:$phone")))
            }
        }
        di.onWarningListener = object : LLOnWarningListener {
            override fun onWarning(throwable: Throwable) { Log.w("Map", "SDK warning", throwable) }
        }
        di.onFailureListener = object : LLOnFailureListener {
            override fun onFailure(throwable: Throwable) {
                // Harmless early-layout report (error-handling.md): ignore, or the overlay would hide too soon.
                if (throwable is UninitializedPropertyAccessException && throwable.message?.contains("llState") == true) return
                Log.e("Map", "SDK failure", throwable)
                onLoadFailed() // showVenue failures (offline, no cache) arrive here, not as exceptions
            }
        }
    }

    // Without this the user is left on an empty map screen after a failed load (offline on first launch).
    // A Retry button is also fine: setLoading(true) + loadVenue again (see error-handling.md).
    private fun onLoadFailed() {
        if (mapReady || loadFailed) return // only load-time failures; later SDK failures are not fatal
        loadFailed = true
        setLoading(false)
        AlertDialog.Builder(this).setTitle("Map unavailable")
            .setMessage("The map could not be loaded. Check your connection and try again.")
            .setPositiveButton("Close") { _, _ -> finish() }.setCancelable(false).show()
    }

    private fun setLoading(loading: Boolean) {
        val animation = findViewById<ImageView>(R.id.loadingAnimation)
        val drawable = animation.background as AnimationDrawable
        if (loading) drawable.start() else drawable.stop()
        val visibility = if (loading) View.VISIBLE else View.GONE
        animation.visibility = visibility
        findViewById<View>(R.id.loadingBackground).visibility = visibility
    }

    // Can run MORE THAN ONCE: FINISH is re-emitted on every showVenue (venue switch, the user's
    // "New map available" tap), so keep this idempotent and call setLoading(true) before any showVenue.
    private fun onMapReady() {
        // Safe place for showPOI / showDirections / changeMapParams / showMarker ...
    }

    override fun onDestroy() {
        // Singletons outlive this Activity: drop references to it.
        val di = LLDependencyInjector.singleton
        di.onInitializationProgressListener = null
        di.onPOIURLClickedListener = null
        di.onPOIPhoneClickedListener = null
        di.onWarningListener = null
        di.onFailureListener = null
        super.onDestroy()
    }
}
```

Why these choices:
- `onPOIURLClickedListener` / `onPOIPhoneClickedListener` have **no default**. If they are unset, tapping a POI's website, menu, shop, "Order Online" or phone does nothing.
- `venueShownForView` reloads the venue after a configuration change, because the new fragment view is empty until `showVenue` runs again. It does not reload on every `onStart`.
- Requirements say portrait. If you allow rotation, the map reloads from cache after each rotation.
- Use `onBackPressedDispatcher`, not `override fun onBackPressed()`. On targetSdk 36+ (predictive back) the framework no longer calls `onBackPressed()`, so the app would close instead of unwinding SDK screens (4.2.7 release note).

**Loading indicator (always include one).** The SDK ships a loading animation, but **it does not display it for you**. Without the overlay above the user sees a blank screen until the map renders, and the official docs add it for exactly this reason (Fullscreen Map page).
- The SDK resources are the `ll_navigation_loading_animation` drawable (an `AnimationDrawable` of 69 frames), the `ll_light_grayish_white` colour, the `ll_an_animated_image_letting_you_know_that_that_the_navigation_is_loading` string and `ll_map_loading_progress_max`. They exist in 4.2.10 but are not a stable API.
- Reference them **in XML** (`@drawable/...`, as above). That works with `android.nonTransitiveRClass=true`. If you must reference one in code, use the SDK's `R`: `com.locuslabs.sdk.R.drawable.ll_navigation_loading_animation`, not your app's `R`.
- Show the overlay in `onCreate`, hide it when `onInitializationProgressListener` reports `PROGRESS_BAR_FRACTION_FINISH`, and also hide it if the venue load fails so your error UI is visible.
- Optional: `onLevelLoadingProgressListener` (same `LLOnProgressListener` type) reports progress when the user switches levels. Use it for a per-level indicator.
- If you use your own spinner instead, say so. Don't leave the screen blank.

### Hosting inside your own Fragment

Use `childFragmentManager` in place of `supportFragmentManager`: `childFragmentManager.findFragmentById(R.id.llLocusMapsFragment)`, register the lifecycle callbacks on `childFragmentManager` in `onViewCreated`, and register the back callback with `requireActivity().onBackPressedDispatcher.addCallback(viewLifecycleOwner) { … }`.

### Adding the fragment in code instead of XML

```kotlin
if (savedInstanceState == null) {
    supportFragmentManager.beginTransaction()
        .setReorderingAllowed(true)
        .replace(R.id.mapContainer, LLLocusMapsFragment(), "wayfinder")
        .commitNow()
}
mapFragment = supportFragmentManager.findFragmentByTag("wayfinder") as LLLocusMapsFragment
```

## Embedded (small) map

Size the `FragmentContainerView` (for example `android:layout_height="200dp"`) and set the global options **before `showVenue`**:

```kotlin
LLConfiguration.singleton.hideMapControls = true                       // hides search, levels, nav input, and the follow-me button (unless hideFollowMeModeButton is set)
// Optional, when showing a route in the embedded map:
LLConfiguration.singleton.hideDirectionsSummaryControls = true         // hides Go/Steps sheet AND (4.2.7+) route-guidance chrome
LLConfiguration.singleton.hideDirectionsSummaryAccessibilityControls = true
// LLConfiguration.singleton.hideFollowMeModeButton = false            // 4.2.8: keep follow-me button while hiding other controls
```

- For routes in an embedded map, call `showDirectionsSummary(...)` rather than `showDirections(...)` (see directions.md).
- `mapFragment.setShowQueueSelectionUI(false)` suppresses the security-lane picker. With no lane passed, the SDK then routes through the venue's general lane.
- These options live on the global `LLConfiguration`. If the app shows a fullscreen map elsewhere, set them back before that map's `showVenue`.

## Multiple embedded maps on one screen

- This is supported, but every map costs memory and GPU. Keep the number small.
- **Do not put maps in a `RecyclerView`/`ListView` (or Compose `LazyColumn`).** Use a plain `ScrollView`/`Column`.
- Give each `FragmentContainerView` a unique `android:id`.
- The progress listener is shared, so count `PROGRESS_BAR_FRACTION_FINISH` callbacks before calling APIs on "all maps ready". You cannot tell from the callback which map finished.

## Multiple venues: one fragment, many venues

`showVenue` is re-entrant. Keep one `LLLocusMapsFragment` and call `showVenue(...)` again with another `LLVenueListEntry` when the user picks a venue. That is faster than creating a new Activity or Fragment each time. Typical flow:

```kotlin
lifecycleScope.launch {
    val venues = withContext(Dispatchers.IO) { LLVenueDatabase().getVenueList() }
    adapter.submit(venues.values.sortedBy { it.name })          // LLVenueListEntry: id (String?), name, airportCode, ...
}
// on selection (after the fragment is STARTED):
fun onVenueSelected(entry: LLVenueListEntry) {
    setLoading(true)                              // overlay again: showVenue tears the old map down, so it is blank until FINISH
    mapContainer.visibility = View.VISIBLE        // if you hide the map while the list is shown
    mapFragment.showVenue(entry.id ?: return, entry.assetVersion, entry.files)
}
// Back: SDK screens first, then return to the venue list.
onBackPressedDispatcher.addCallback(this) {
    when {
        mapFragment.hasBackStackItems() -> mapFragment.popBackStack()
        mapContainer.visibility == View.VISIBLE -> { mapContainer.visibility = View.GONE; showVenueList() }
        else -> { isEnabled = false; onBackPressedDispatcher.onBackPressed(); isEnabled = true }
    }
}
```

Hiding the map container instead of removing the fragment keeps the map warm. That costs memory while it is hidden. Don't call visual APIs until the new venue's `PROGRESS_BAR_FRACTION_FINISH` arrives (`setLoading(false)` there, as in the Activity sample).

## Preloading (FAQ)

To speed up the first display, load the venue once in a tiny or invisible map and remove it after `PROGRESS_BAR_FRACTION_FINISH`. The data stays cached on disk. Alternatively, ship a map pack (venue-data-and-headless.md).

## Jetpack Compose

> **Not in the official docs. Derived from SDK 4.2.10 source** and `androidx.fragment:fragment-compose` 1.8.5 source. Atrius has not published a Compose sample.

What the source dictates:
- The map exists only as a Fragment, so embed it with `AndroidFragment<LLLocusMapsFragment>` from `androidx.fragment:fragment-compose`. `AndroidFragment` creates a `FragmentContainerView` and adds the fragment through the Activity's FragmentManager. You can also use `AndroidView { FragmentContainerView }` with manual transactions, but that means more code for the same result.
- **The host Activity must be a `FragmentActivity`** (`AppCompatActivity` recommended, with a `Theme.AppCompat`/`Theme.MaterialComponents`-derived theme). The default Compose template's `ComponentActivity` will **not** work: `AndroidFragment` throws because there is no FragmentManager.
- Call `showVenue` once per fragment **view**, after the fragment reaches `STARTED` (a `DefaultLifecycleObserver` on `fragment.lifecycle`). Don't use `rememberSaveable` for the "already loaded" flag: after a configuration change the new fragment view is empty and needs `showVenue` again.
- Back must go through `BackHandler` to `hasBackStackItems()` / `popBackStack()`. SDK buttons call `activity.onBackPressed()`, which `ComponentActivity` routes to the `OnBackPressedDispatcher`, so it reaches your `BackHandler` too.
- Leaving composition removes the fragment, and `AndroidFragment` saves and restores its instance state. The map view and MapLibre resources are torn down by the fragment itself, so do not forward lifecycle calls.
- Don't place the map inside a `LazyColumn`/`LazyRow`.

Dependencies (module):

```kotlin
dependencies {
    implementation("com.locuslabs:locuslabs-android-sdk:4.2.10")
    implementation("androidx.fragment:fragment-compose:1.8.5")   // AndroidFragment; 1.8.x matches the SDK's fragment 1.8.5
    implementation("androidx.activity:activity-compose:1.13.0")  // setContent, BackHandler; SDK already constrains androidx.activity to 1.13.0
    implementation("androidx.appcompat:appcompat:1.7.0")         // AppCompatActivity host (already transitive)
}
```

Composable wrapper:

```kotlin
import android.graphics.drawable.AnimationDrawable
import android.util.Log
import android.view.View
import android.widget.ImageView
import androidx.activity.compose.BackHandler
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.res.colorResource
import androidx.compose.ui.viewinterop.AndroidView
import androidx.fragment.compose.AndroidFragment
import androidx.lifecycle.DefaultLifecycleObserver
import androidx.lifecycle.LifecycleOwner
import com.locuslabs.sdk.llpublic.*
import kotlinx.coroutines.launch

@Composable
fun WayfinderMap(
    venueId: String,
    modifier: Modifier = Modifier,
    onMapReady: (LLLocusMapsFragment) -> Unit = {},
    onLoadError: (Throwable) -> Unit = {},
    onExit: () -> Unit,                        // called when the SDK has nothing left to pop
) {
    val currentOnMapReady by rememberUpdatedState(onMapReady)
    val currentOnLoadError by rememberUpdatedState(onLoadError)
    val currentOnExit by rememberUpdatedState(onExit)
    var mapFragment by remember { mutableStateOf<LLLocusMapsFragment?>(null) }
    var isLoading by remember { mutableStateOf(true) }   // the SDK does not draw a loading UI; we do
    val scope = rememberCoroutineScope()

    // Load-time failures only (offline on first launch etc.): stop the overlay and tell the host once.
    // Later SDK failures, after the map is ready, are not fatal and are not forwarded.
    fun loadFailed(t: Throwable) {
        if (isLoading) { isLoading = false; currentOnLoadError(t) }
    }

    // Back: SDK UI first (required; SDK buttons call activity.onBackPressed()).
    BackHandler {
        val f = mapFragment
        if (f != null && f.hasBackStackItems()) f.popBackStack() else currentOnExit()
    }

    // Global singleton listeners: own them while on screen, clear on dispose.
    DisposableEffect(Unit) {
        val di = LLDependencyInjector.singleton
        di.onInitializationProgressListener = object : LLOnProgressListener {
            override fun onProgressUpdate(fractionComplete: Double, progressDescription: String) {
                if (fractionComplete == PROGRESS_BAR_FRACTION_FINISH) {
                    isLoading = false
                    mapFragment?.let { currentOnMapReady(it) }   // can fire again on every showVenue: keep idempotent
                }
            }
        }
        di.onFailureListener = object : LLOnFailureListener {
            override fun onFailure(throwable: Throwable) {
                if (throwable is UninitializedPropertyAccessException && throwable.message?.contains("llState") == true) return // harmless (error-handling.md)
                Log.e("WayfinderMap", "SDK failure", throwable)
                loadFailed(throwable)
            }
        }
        onDispose {
            di.onInitializationProgressListener = null
            di.onFailureListener = null
        }
    }

    Box(modifier) {
        AndroidFragment<LLLocusMapsFragment>(modifier = Modifier.fillMaxSize()) { fragment ->
            mapFragment = fragment
            fragment.lifecycle.addObserver(object : DefaultLifecycleObserver {
                private var shownForView: View? = null
                override fun onStart(owner: LifecycleOwner) {
                    val v = fragment.view ?: return
                    if (v === shownForView) return          // already loaded into this view
                    shownForView = v
                    isLoading = true                        // new fragment view (e.g. rotation): load again
                    scope.launch {
                        try { fragment.loadVenue(venueId) } // helper defined above
                        catch (t: Throwable) { loadFailed(t) }
                    }
                }
            })
        }
        if (isLoading) LoadingOverlay()
    }
}

/** The SDK's own loading animation, shown over the map until FINISH (or a failure). */
@Composable
private fun LoadingOverlay() {
    Box(
        Modifier.fillMaxSize().background(colorResource(com.locuslabs.sdk.R.color.ll_light_grayish_white)),
        contentAlignment = Alignment.Center,
    ) {
        AndroidView(factory = { ctx ->
            ImageView(ctx).apply {
                setBackgroundResource(com.locuslabs.sdk.R.drawable.ll_navigation_loading_animation)
                (background as AnimationDrawable).start()
            }
        })
    }
}
```

Host:

```kotlin
class MapActivity : AppCompatActivity() {       // must be a FragmentActivity
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Global options must be set before showVenue, e.g. LLConfiguration.singleton.hideMapControls = false
        setContent {
            MaterialTheme {
                var loadFailed by remember { mutableStateOf(false) }
                Box(Modifier.fillMaxSize()) {
                    WayfinderMap(
                        venueId = "lax",            // ask the user
                        modifier = Modifier.fillMaxSize(),
                        onMapReady = { map -> /* map.showPOI("870") etc. */ },
                        onLoadError = { loadFailed = true },   // otherwise the user is left on an empty map
                        onExit = { finish() },
                    )
                    if (loadFailed) {
                        AlertDialog(
                            onDismissRequest = { finish() },
                            title = { Text("Map unavailable") },
                            text = { Text("The map could not be loaded. Check your connection and try again.") },
                            confirmButton = { TextButton(onClick = { finish() }) { Text("Close") } },
                        )
                    }
                }
            }
        }
    }
}
```

Compose notes:
- **The composable above shows the SDK's loading animation** (`LoadingOverlay`) until FINISH or a failure; the SDK does not display it. `painterResource` cannot play an `AnimationDrawable`, hence the `AndroidView`. Keep it if you copy the wrapper. The wrapper, host and snippets in this file were compiled against 4.2.10 and run on an emulator (cold-start overlay, and offline error dialog).
- `onMapReady` hands you the fragment instance. Call visual APIs on the main thread only after that point. To trigger actions from Compose state such as a "show gate" button, keep the `LLLocusMapsFragment?` in state and guard on readiness.
- Add `onPOIURLClickedListener` / `onPOIPhoneClickedListener` the same way, using `LocalContext.current` to start intents, or set them once in `Application` without capturing an Activity.
- Edge-to-edge (`enableEdgeToEdge()`) is supported by the SDK UI since 4.2.0.
- For an embedded Compose map, constrain size with `Modifier.height(200.dp)` and set `LLConfiguration.singleton.hideMapControls = true` before it loads.
- If the same composition shows two `WayfinderMap`s, both will fight over the single global progress listener. Use one shared listener that counts completions.

## Pitfalls

- Calling `showVenue` in `onCreate` before the fragment view exists crashes on `lateinit` view fields. Wait for `STARTED`.
- Calling `showPOI`/`showDirections`/`changeMapParams`/`setCurrentLocation` before `PROGRESS_BAR_FRACTION_FINISH` throws `IllegalStateException`.
- Manually forwarding `onStart/onResume/onDestroy` to the fragment, as older doc samples did, runs those calls twice. Remove it.
- An `override fun onBackPressed()` alone stops working on targetSdk 36+, and the SDK's "Edit/End route" buttons then close the screen. Use `OnBackPressedDispatcher` or `BackHandler`.
- A `ComponentActivity` host in Compose crashes. Use `AppCompatActivity` or `FragmentActivity`.
- Calling `getMapLatLng()` before the map is initialised crashes (`lateinit`). Call it only after ready.
- Listeners on `LLDependencyInjector.singleton` that capture an Activity leak it. Null them on destroy.
- Global `LLConfiguration` flags (`hideMapControls`, `darkMode`, …) affect **all** maps and are read at load time.
- Don't touch `mapView`, `llViewModel` or `llState()` on the fragment. They are public only for internal testing and expose MapLibre or `llprivate` types.
