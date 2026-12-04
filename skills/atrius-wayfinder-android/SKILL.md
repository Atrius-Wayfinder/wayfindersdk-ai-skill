---
name: atrius-wayfinder-android
description: Use when adding, configuring or debugging the Atrius Wayfinder Android SDK 4.2.10 (formerly LocusLabs; artifact com.locuslabs:locuslabs-android-sdk; LL-prefixed classes such as LLLocusMapsFragment, LLConfiguration, LLDependencyInjector, LLVenueDatabase, LLPOIDatabase, LLNavigationDatabase) in an Android app, written in Kotlin or Java with Views/XML or Jetpack Compose. It covers indoor airport and venue maps, wayfinding and turn-by-turn directions, POI display and search, the blue dot from external positioning, headless venue/POI/route data, theming, custom actions, map packs, World View and error handling. Trigger on any mention of Atrius, Wayfinder, LocusLabs, LocusMaps, indoor maps or airport maps on Android, and consult it before writing any LL* API call, because only the APIs verified here exist.
---

# Atrius Wayfinder Android SDK 4.2.10

The Atrius Wayfinder SDK (formerly LocusLabs/LocusMaps) renders indoor maps of airports and other venues with built-in search, POI cards, multi-stop routing, security-lane-aware directions and an optional blue dot. The map is a **Fragment**, `com.locuslabs.sdk.llpublic.LLLocusMapsFragment`, built on MapLibre. The headless data APIs (`LLVenueDatabase`, `LLPOIDatabase`, `LLNavigationDatabase`) work without a map.

**Target version: 4.2.10** (`com.locuslabs:locuslabs-android-sdk:4.2.10`, Dec 2026). Everything below was checked against the 4.2.10 source (the `develop` release merge; the repo has no `4.2.10` tag) and the 4.2.10 published artifact.

## Requirements (confirmed by Atrius for 4.2.8; unchanged in 4.2.9 and 4.2.10 per the build files)

| | Requirement |
|---|---|
| minSdk | 24 |
| compileSdk | **37** (AAR `minCompileSdk=37`) |
| AGP | ≥ 8.9.1 and able to compile against API 37 (Atrius uses AGP 9.0.1 / Gradle 9.5.0) |
| Kotlin | **≥ 2.1** (2.2 recommended; SDK metadata 2.2.0, `kotlin-stdlib` 2.2.10) |
| JDK | **21** for Gradle (SDK bytecode is Java 21) |
| Host | `FragmentActivity`/`AppCompatActivity`. Phones, portrait. Tablets not supported |
| Network | Internet on first load of a venue, unless a map pack is bundled |

## Critical rules for the AI

1. **Never invent APIs.** Use only symbols listed in `references/api-index.md` or the 4.2.10 API reference (https://docs.locuslabs.com/android/v4.2.10/com/locuslabs/sdk/llpublic/package-summary.html). If you are unsure, say so and point to the reference; do not guess. The following **do not exist** in 4.2.10:
   - a View or Composable map
   - `removeMarker`
   - any analytics event callback
2. **Use `com.locuslabs.sdk.llpublic` only.** Flag any `llprotected` use (`awaitVenueList`, `awaitPOI`, `LLBeaconRegionEntry`), because those can change in minor releases. **Never use `llprivate`**, including `llPublicDI()` and `llConfig()`, which appear in some doc samples. Also avoid `LLVenue.venue`, `LLLocusMapsFragment.mapView`, `llState()`, `llViewModel` and `LLConfiguration.analyticsServerType`.
3. **Ask the user** for their **account ID** and **venue ID(s)**.
   - `A11F4Y6SZRXH4X` is Atrius's public **demo account, for testing only**, with sample venue `lax`. Label it as such and never ship it.
   - Demo POI IDs used in docs, such as `870`, `1025` and `566`, are only valid for the demo venue `lax`.
4. **Deploy token** (published by Atrius, not a secret): add `gitLabDeployToken=uyYcyrT7LQiJ7HLH8z6A` to `gradle.properties`. It is required; without it Gradle gets 401.
5. **Initialise in `Application.onCreate()`**: set `LLConfiguration.singleton.applicationContext` **first**, then `accountID`. Register the Application class in the manifest.
6. **Manifest**: `INTERNET` **and** `ACCESS_NETWORK_STATE` are both required. Without the second, the SDK always believes it is offline. **The SDK needs no location or Bluetooth permissions and requests no runtime permissions.** It has no positioning engine. Add location or BLE permissions only for the positioning provider the app integrates.
7. **Lifecycle and ordering**:
   - Call `showVenue` only after the fragment's view exists (fragment STARTED), and again for each new fragment view, for example after rotation.
   - Pass `showVenue` the `assetVersion` and `files` of the `LLVenueListEntry` from `getVenueList`. Don't pass the values from `getVenueDetails`: for a cached venue they are the on-disk version, which pins the app to stale map data.
   - Call all other visual APIs only after `onInitializationProgressListener` reports `fractionComplete == PROGRESS_BAR_FRACTION_FINISH`. Before that they throw `IllegalStateException`. **That callback fires again on every `showVenue`** (venue switch, the user's "New map available" tap), so make the ready handler idempotent and show the loading overlay again whenever you call `showVenue`.
   - **Do not forward lifecycle calls** (`mapFragment.onStart()` and so on) as older doc samples did. The fragment does that itself.
8. **Back handling is mandatory.** Route back presses through `OnBackPressedDispatcher` or Compose `BackHandler` to `hasBackStackItems()` / `popBackStack()`. The SDK's own "Edit route" and "End route" buttons call `activity.onBackPressed()`. On targetSdk 36+, `override fun onBackPressed()` is not called for system back.
9. **Threading**:
   - Call visual APIs on the main thread. Listener callbacks arrive on the main thread.
   - Headless callback APIs are **synchronous**: they run `runBlocking` internally and invoke the callback on the calling thread before returning. They can block on disk or network when the cache is cold.
   - Calling the data APIs (`LLVenueDatabase`, `LLPOIDatabase`, `LLNavigationDatabase`) from a background thread is **officially supported** and is the recommended approach. Use `withContext(Dispatchers.IO)`, and the suspend `LLVenueDatabase.getVenueList()` where available. Switch to Main before touching views or the map.
   - Reuse database instances, but never share one instance across threads concurrently.
10. **Singletons**: `LLConfiguration.singleton` and `LLDependencyInjector.singleton` are process-wide and shared by every map. Set config flags **before `showVenue`**. Null out listeners that capture an Activity in `onDestroy`.
11. **Kotlin listeners are plain interfaces**, so implement them with `object : LLOnProgressListener { override fun … }`. SAM lambdas do not compile in Kotlin. Java uses `LLConfiguration.Companion.getSingleton()`, `LLConstantsKt.PROGRESS_BAR_FRACTION_FINISH` and `LLNavigationPointForCurrentLocation.INSTANCE`.
12. **GRAB was removed in 4.2.0.** `grabCustomerId`, `grabStyles` and `isGrabEnabled` are deprecated no-ops; delete them. "Order Online" now arrives through `onPOIURLClickedListener`.
13. **Behaviour that changed recently**:
    - `enableWorldView` defaults to **true** (4.2.7).
    - An empty lane map means the **general** security lane (4.2.7).
    - Multi-stop headless routes fail if any stop can't be resolved (4.2.7).
    - **4.2.9:** `LLPOI.mobileOrderingURL` is `String?` (breaking); the SDK logs **nothing to logcat**; unknown level IDs in `setCurrentLocation` are ignored with an `LLUnknownLevelException` warning; unsupported POI link types are skipped with a warning; guidance steps auto-advance; `continuousCourseUp` defaults on.
    - **4.2.10:** opt-in `LLConfiguration.relativeStepDirections`.
14. Provide Gradle config in **both Kotlin DSL and Groovy** when editing build files. Match the project's existing DSL.

## Integration workflow (follow in order)

1. **Inspect the project**: DSL (`.kts` or Groovy), `compileSdk`, AGP, Kotlin and JDK versions, whether it is Views or Compose, and the host Activity type. Raise compileSdk to 37, Kotlin to 2.1+ and the JDK to 21 if needed (see `references/installation.md`).
2. **Repository and token**: add the GitLab Maven repository to `settings.gradle(.kts)` and the published `gitLabDeployToken` to `gradle.properties` (rule 4).
3. **Dependency**: `implementation("com.locuslabs:locuslabs-android-sdk:4.2.10")`.
4. **Application init**: set `applicationContext`, then `accountID`, and register the class in the manifest.
5. **Manifest**: add `INTERNET` and `ACCESS_NETWORK_STATE`, give the map activity `windowSoftInputMode="adjustNothing"`, and set `exported` explicitly.
6. **Runtime permissions**: none for the SDK. Request them only for the app's positioning provider.
7. **Show the map**: host `LLLocusMapsFragment`. On fragment start, resolve the venue through `LLVenueDatabase` and call `showVenue`. Wire the progress, failure, warning, URL and phone listeners and the back handler.
   **Add the loading overlay.** The SDK ships a loading animation (`@drawable/ll_navigation_loading_animation`, background `@color/ll_light_grayish_white`) but **never displays it itself**. Show it in `onCreate`, hide it at `PROGRESS_BAR_FRACTION_FINISH` and when the venue load fails. Without it the screen is blank until the map renders.
8. **Verify**:
   - Gradle sync succeeds.
   - The SDK writes nothing to logcat (since 4.2.9), so don't look for a startup log line.
   - The loading animation shows while the venue loads, then the progress listener reaches `1.0` and the map renders.
   - Back closes SDK panels before leaving the screen.
   - The `about:` search shows SDK and map versions.

### Minimal working code: Views

`settings.gradle.kts` (Groovy and details: `references/installation.md`):

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google(); mavenCentral()
        maven {
            name = "GitLab"
            url = uri("https://gitlab.com/api/v4/groups/locuslabs/-/packages/maven")
            credentials(HttpHeaderCredentials::class) {
                name = "Deploy-Token"
                value = providers.gradleProperty("gitLabDeployToken").orNull
                    ?: error("Missing gitLabDeployToken in gradle.properties")
            }
            authentication { create<HttpHeaderAuthentication>("header") }
        }
    }
}
```

`app/build.gradle.kts`: `android { compileSdk = 37; defaultConfig { minSdk = 24 } }`, plus `dependencies { implementation("com.locuslabs:locuslabs-android-sdk:4.2.10") }`.

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        LLConfiguration.singleton.applicationContext = applicationContext // first
        LLConfiguration.singleton.accountID = "<ACCOUNT_ID>"               // ask the user; demo: A11F4Y6SZRXH4X (testing only)
    }
}
```

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<application android:name=".MyApplication" android:theme="@style/Theme.AppCompat.Light.NoActionBar"
    android:supportsRtl="true" android:allowBackup="true" ...>  <!-- RTL languages; keeps the analytics installID across reinstalls -->
    <activity android:name=".MapActivity" android:exported="false" android:windowSoftInputMode="adjustNothing" />
</application>
```

`res/layout/activity_map.xml`:

```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent">
    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/llLocusMapsFragment"
        android:name="com.locuslabs.sdk.llpublic.LLLocusMapsFragment"
        android:layout_width="match_parent" android:layout_height="match_parent" />
    <!-- SDK-provided loading animation; the SDK does not show it for you -->
    <View android:id="@+id/loadingBackground" android:layout_width="match_parent" android:layout_height="match_parent"
        android:background="@color/ll_light_grayish_white" />
    <ImageView android:id="@+id/loadingAnimation" android:layout_width="wrap_content" android:layout_height="wrap_content"
        android:layout_gravity="center" android:background="@drawable/ll_navigation_loading_animation"
        android:contentDescription="@string/ll_an_animated_image_letting_you_know_that_that_the_navigation_is_loading" />
</FrameLayout>
```

```kotlin
// imports: android.content.Intent, android.net.Uri, android.os.Bundle, android.util.Log, android.view.View,
// android.graphics.drawable.AnimationDrawable, android.widget.ImageView,
// androidx.activity.addCallback, androidx.appcompat.app.AlertDialog, androidx.appcompat.app.AppCompatActivity, androidx.fragment.app.Fragment,
// androidx.fragment.app.FragmentManager, androidx.lifecycle.lifecycleScope, com.locuslabs.sdk.llpublic.*,
// kotlinx.coroutines.Dispatchers, kotlinx.coroutines.launch, kotlinx.coroutines.withContext
class MapActivity : AppCompatActivity() {
    private lateinit var map: LLLocusMapsFragment
    private var shownForView: View? = null
    private var mapReady = false
    private var loadFailed = false

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_map)
        map = supportFragmentManager.findFragmentById(R.id.llLocusMapsFragment) as LLLocusMapsFragment

        setLoading(true) // show the SDK's loading animation until the map is ready

        val di = LLDependencyInjector.singleton
        di.onInitializationProgressListener = object : LLOnProgressListener {
            override fun onProgressUpdate(fractionComplete: Double, progressDescription: String) {
                if (fractionComplete == PROGRESS_BAR_FRACTION_FINISH) { mapReady = true; setLoading(false); onMapReady() }
            }
        }
        di.onFailureListener = object : LLOnFailureListener {
            override fun onFailure(throwable: Throwable) {
                // Harmless early-layout report (error-handling.md): ignore, or the overlay would hide too soon.
                if (throwable is UninitializedPropertyAccessException && throwable.message?.contains("llState") == true) return
                Log.e("Map", "SDK failure", throwable)
                onLoadFailed() // showVenue failures (offline, no cache) arrive HERE, not as exceptions
            }
        }
        di.onWarningListener = object : LLOnWarningListener {
            override fun onWarning(throwable: Throwable) { Log.w("Map", "SDK warning", throwable) }
        }
        di.onPOIURLClickedListener = object : LLOnPOIURLClickedListener {
            override fun onPOIURLClicked(url: String) { startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(url))) }
        }
        di.onPOIPhoneClickedListener = object : LLOnPOIPhoneClickedListener {
            override fun onPOIPhoneClicked(phone: String) { startActivity(Intent(Intent.ACTION_DIAL, Uri.parse("tel:$phone"))) }
        }

        supportFragmentManager.registerFragmentLifecycleCallbacks(object : FragmentManager.FragmentLifecycleCallbacks() {
            override fun onFragmentStarted(fm: FragmentManager, f: Fragment) {
                val v = f.view
                if (f !== map || v == null || v === shownForView) return
                shownForView = v
                lifecycleScope.launch {
                    try {
                        val venues = withContext(Dispatchers.IO) { LLVenueDatabase().getVenueList() } // suspend overload
                        val entry = venues["lax"] ?: error("venue not in account")            // ask the user for the venue ID
                        map.showVenue("lax", entry.assetVersion, entry.files)
                    } catch (t: Throwable) { Log.e("Map", "venue load failed", t); onLoadFailed() }
                }
            }
        }, false)

        onBackPressedDispatcher.addCallback(this) {
            if (map.hasBackStackItems()) map.popBackStack()
            else { isEnabled = false; onBackPressedDispatcher.onBackPressed(); isEnabled = true }
        }
    }

    private fun setLoading(loading: Boolean) {
        val anim = findViewById<ImageView>(R.id.loadingAnimation)
        val drawable = anim.background as AnimationDrawable
        if (loading) drawable.start() else drawable.stop()
        val v = if (loading) View.VISIBLE else View.GONE
        anim.visibility = v; findViewById<View>(R.id.loadingBackground).visibility = v
    }

    // Without this the user is left on an empty map screen after a failed load (offline on first launch).
    private fun onLoadFailed() {
        if (mapReady || loadFailed) return // only load-time failures; later SDK failures are not fatal
        loadFailed = true
        setLoading(false)
        AlertDialog.Builder(this).setTitle("Map unavailable")
            .setMessage("The map could not be loaded. Check your connection and try again.")
            .setPositiveButton("Close") { _, _ -> finish() }.setCancelable(false).show()
    }

    // Can run MORE THAN ONCE: FINISH is re-emitted on every showVenue (venue switch, "New map available" tap). Keep it idempotent.
    private fun onMapReady() { /* e.g. map.showPOI("870") — demo venue only */ }

    override fun onDestroy() {
        LLDependencyInjector.singleton.apply {
            onInitializationProgressListener = null; onFailureListener = null; onWarningListener = null
            onPOIURLClickedListener = null; onPOIPhoneClickedListener = null
        }
        super.onDestroy()
    }
}
```

### Jetpack Compose (not in the official docs; derived from 4.2.10 source)

- The map is a Fragment only. Embed it with `AndroidFragment<LLLocusMapsFragment>` from `androidx.fragment:fragment-compose:1.8.5`, and add `androidx.activity:activity-compose:1.13.0` for `BackHandler`.
- The host **must** be `AppCompatActivity` or `FragmentActivity`. `ComponentActivity` crashes.
- In `onUpdate`, add a `DefaultLifecycleObserver` to `fragment.lifecycle`. On `onStart`, if `fragment.view` is a new view, launch the venue load and `showVenue`. Do not use `rememberSaveable` for the "already loaded" flag.
- Show the SDK's loading animation over the map until FINISH or a failure (`LoadingOverlay` in `references/displaying-the-map.md`); the SDK never shows it itself.
- Use `BackHandler { if (f.hasBackStackItems()) f.popBackStack() else onExit() }`.
- Set the singleton listeners in a `DisposableEffect` and clear them in `onDispose`.
- Never put maps in a `LazyColumn`.
- The full `WayfinderMap` composable is in `references/displaying-the-map.md#jetpack-compose`.

## Task router

| Task | Reference |
|---|---|
| Gradle (KTS and Groovy), token, requirements, Application, manifest, R8 | `references/installation.md` |
| Fullscreen or embedded map, fragment-in-fragment, multiple maps, venue switching, preloading, **Compose** | `references/displaying-the-map.md` |
| Center, zoom or floor (`changeMapParams`), read camera, map taps | `references/map-interactivity.md` |
| Show a POI, `LLPOI` fields, URL and phone taps | `references/points-of-interest.md` |
| Search (general, proximity, AND/OR, show results on the map) | `references/search.md` |
| Directions UI, multi-stop, headless route data and ETA, security lanes, accessible routes, deviation/arrival listeners, relative step wording | `references/directions.md` |
| Blue dot, external positioning, floor mapping, permissions | `references/user-location-and-positioning.md` |
| Venue list, buildings and floors, offline checks, headless mode, coroutine wrappers, map updates, map packs | `references/venue-data-and-headless.md` |
| Custom Actions (JSON or provider), extra POI button, deep links, World View | `references/custom-actions-and-deep-linking.md` |
| Markers, replacing POI icons | `references/markers-and-icons.md` |
| Colours, fonts, theme keys, dark mode, show/hide UI flags | `references/theming-and-ui.md` |
| Languages, localised venues, RTL | `references/localization.md` |
| Accessible routing, TalkBack, high contrast | `references/accessibility.md` |
| Analytics and custom user properties | `references/analytics.md` |
| Failure and warning listeners, exceptions, recovery | `references/error-handling.md` |
| Atrius Navigator and other location SDKs | `references/integrations.md` |
| Upgrading to 4.2.10, GRAB removal, version history | `references/migration-and-versions.md` |
| Symptom → fix, FAQ, privacy, support | `references/troubleshooting-and-faq.md` |
| Does API X exist? Signature? Package? | `references/api-index.md` |

## Top gotchas

- **Error listeners** (global, on the main thread):
  - `LLDependencyInjector.singleton.onFailureListener` receives unrecoverable errors, such as no network and no cache when calling `showVenue`, or a bad custom-actions JSON. Hide the map and offer a retry, which is `showVenue` again.
  - `onWarningListener` receives recoverable issues, such as a failed background update while offline. Log them; don't hide the map.
  - Headless calls report through their own `failureCallback`.
  - Visual APIs called too early **throw** `IllegalStateException` rather than calling a listener.
  - **Known spurious report (seen in 4.2.8; not reported fixed since):** `UninitializedPropertyAccessException: lateinit property llState has not been initialized` may arrive at `onFailureListener` during early layout, before the venue is ready. It is harmless; ignore it, or your app will show an error although the map loads (`references/error-handling.md`).
  - Since 4.2.9 the SDK writes nothing to logcat, so these listeners are the only way to see SDK problems.
- If the map is blank, look for one of these causes:
  - `showVenue` was never called, or was called before the fragment view existed.
  - `ACCESS_NETWORK_STATE` is missing.
  - The account ID or venue ID is wrong.
  - Set `onFailureListener` to see the actual error.
- The SDK's search bar already has a control whose content description is **"Directions"**. Give your own map buttons distinct labels and a `testTag`/resource ID so UI tests and TalkBack users can tell them apart.
- Without `onPOIURLClickedListener` and `onPOIPhoneClickedListener`, website, menu, shop, Order Online and phone taps do nothing.
- There is no blue dot unless the app calls `setCurrentLocation(LLLatLng, levelId)` with **Wayfinder** level IDs. `setPositioningEnabled(false)` makes the SDK ignore those calls.
- **Headless routes:** "no route" arrives as `failureCallback("Invalid Request")`, the same message as an unknown POI. `transitTime()` includes security queue time, so long ETAs are normal. `LLNavPath` has no total distance, and summing `LLSegment.distanceMeters` is slightly short (`references/directions.md`).
- `changeMapParams(latLng, levelID, zoomRadius)` takes `zoomRadius` in **meters**, and an unknown level ID throws. Don't call camera APIs more often than every 250 ms.
- `showMarker` takes an **ordinal** (Int), not a level ID. Java callers must pass all 5 arguments. There is no remove-marker API (by design; `showVenue` clears markers).
- A custom light theme file must contain **every** colour and font key, because a missing key fails the load. A dark theme file may be partial. Theme and dark mode are read at `showVenue`.
- `LLPOI.mobileOrderingURL` is `String?` from 4.2.9 (on 4.2.8 it was an internal `Link?`: read `.url`; upgrading breaks that code). `LLPOI.isQueueTimeDynamic` throws on POIs that have no queue.
- **4.2.9+ APIs:** 3-argument `setCurrentLocation(..., horizontalAccuracyMeters)` (accuracy ring; floor changes are debounced) in `references/user-location-and-positioning.md`; `onRouteDeviationListener` / `onArrivalListener` and `offRouteDistanceThresholdInMeters` in `references/directions.md`.
- After process death or rotation, the restored fragment needs `showVenue` again for its new view.
- World View is on by default. If it's unwanted, set `enableWorldView = false` **before `showVenue`** (it is read only at venue load).

## Docs and support

- Developer docs: https://docs.atrius.com/docs/getting-started-1 (index: https://docs.atrius.com/llms.txt)
- API reference 4.2.10: https://docs.locuslabs.com/android/v4.2.10/com/locuslabs/sdk/llpublic/package-summary.html
- Release notes: https://docs.atrius.com/docs/android-release-notes
- Samples: https://github.com/Atrius-Wayfinder/Wayfinder-Android-Samples-V4. The code snippets in the docs forward lifecycle manually and use `onBackPressed()`; follow this skill's patterns instead.
- Support: **help@atrius.com** for account IDs, map packs, localised venues and map styling. Include the SDK version and an `about:` screenshot.
