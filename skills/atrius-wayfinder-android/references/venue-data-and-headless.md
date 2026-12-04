# Venue data, headless mode, map updates, and bundled map packs

Covers listing venues, reading buildings, floors and POIs, checking what is cached offline, using the SDK without a map ("headless"), how map data updates work, and shipping a map pack inside the APK.

Sources:
- https://docs.atrius.com/docs/map-and-poi-data-1
- https://docs.atrius.com/docs/getting-venue-data-1
- https://docs.atrius.com/docs/available-venues-1
- https://docs.atrius.com/docs/buildings-and-floors
- https://docs.atrius.com/docs/pois-1
- https://docs.atrius.com/docs/loaded-venues
- https://docs.atrius.com/docs/headless-mode-2
- https://docs.atrius.com/docs/sdk-map-update-process-1
- https://docs.atrius.com/docs/shipping-a-map-with-your-app-1
- SDK 4.2.10 source: `LLVenueDatabase.kt`, `LLPOIDatabase.kt`, `LLNavigationDatabase.kt`, `LLVenue.kt`, `LLBuilding.kt`, `LLLevel.kt`, `LLVenueListEntry.kt`, `LLMapPackFinder.kt`, llprivate `MapPack.java` / `LLUtil.kt` (`mapPackPattern`), llprotected `LLProtectedUtil.kt`

## Headless mode

Headless means using the data APIs with no `LLLocusMapsFragment`. The only prerequisite is that `LLConfiguration.singleton.applicationContext` and `accountID` are set, normally in `Application.onCreate()`. These work headless:

| Class | Use |
|---|---|
| `LLVenueDatabase` | Venue list, venue details (buildings and levels), offline availability, latest versions |
| `LLPOIDatabase` | POI list, POI details, search (search.md) |
| `LLNavigationDatabase` | Routes and ETAs (directions.md) |

The "auto display" APIs (`showSearchResults`, `showDirections*`, `showPOI`) need a map.

### Threading model (important)

The callback APIs are **synchronous**. Each wraps `runBlocking`, may read files or download venue assets on a cold cache, and invokes the callback **on the calling thread before returning**. Calling them from a background thread is **officially supported** and recommended. Calling them on the main thread, as the older doc samples do, works but can freeze the UI during first-time downloads.

- `LLVenueDatabase` also has **suspend overloads**: `suspend fun getVenueList(): LLVenueList`, `suspend fun isVenueAvailableOnDevice(venueID: String): Boolean`, and `suspend fun isVersionOfVenueAvailableOnDevice(venueID: String, assetVersion: String): Boolean`. Call them with `withContext(Dispatchers.IO)`.
- `LLVenueDatabase.getLatestAssetData` is the exception: it is asynchronous, runs on IO and calls back on Main.
- `LLPOIDatabase` and `LLNavigationDatabase` have no suspend overloads. Wrap them as shown below.
- Keep one instance of each database class. Instances cache venue data, POIs, search indices and nav graphs. Don't call a single instance from several threads at the same time.
- Running on a background dispatcher is derived from the source, not from the docs: the SDK keeps thread-safe registries for "headless APIs [that] write from arbitrary threads". If you do this, switch back to Main before touching UI.

```kotlin
import kotlinx.coroutines.*
import kotlin.coroutines.resume
import kotlin.coroutines.resumeWithException

/** Runs a synchronous SDK callback API on IO and resumes once (guards against a double callback). */
private suspend fun <T> sdkCall(block: (onSuccess: (T) -> Unit, onFailure: (Throwable) -> Unit) -> Unit): T =
    withContext(Dispatchers.IO) {
        suspendCancellableCoroutine { cont ->
            block(
                { value -> if (cont.isActive) cont.resume(value) },
                { error -> if (cont.isActive) cont.resumeWithException(error) }
            )
        }
    }

suspend fun LLPOIDatabase.awaitPOIDetails(venueID: String, poiID: String): LLPOI = sdkCall { ok, fail ->
    getPOIDetails(venueID, poiID, object : LLOnGetPOIDetailsCallback {
        override fun successCallback(poi: LLPOI) = ok(poi)
        override fun failureCallback(throwable: Throwable) = fail(throwable)
    })
}

suspend fun LLPOIDatabase.awaitPOIList(venueID: String): List<LLPOI> = sdkCall { ok, fail ->
    getPOIList(venueID, object : LLOnGetPOIListCallback {
        override fun successCallback(pois: List<LLPOI>) = ok(pois)
        override fun failureCallback(throwable: Throwable) = fail(throwable)
    })
}

suspend fun LLVenueDatabase.awaitVenueDetails(venueID: String): LLVenue = sdkCall { ok, fail ->
    getVenueDetails(venueID, object : LLOnGetVenueDetailsCallback {
        override fun successCallback(venue: LLVenue) = ok(venue)
        override fun failureCallback(throwable: Throwable) = fail(throwable)
    })
}
```

`com.locuslabs.sdk.llprotected` contains `suspend fun awaitVenueList()` and `suspend fun awaitPOI(venueID, poiID)`. **These are `llprotected`, so they may change in minor releases.** Prefer the `llpublic` suspend `LLVenueDatabase.getVenueList()` or your own wrappers. If you do use them, comment the dependency. Note also that they use `suspendCoroutine` on the caller's thread and do not switch dispatchers.

## List the venues for the account

```kotlin
val venues: LLVenueList = withContext(Dispatchers.IO) { LLVenueDatabase().getVenueList() }
venues.values.forEach { e -> Log.d("Venue", "${e.id} ${e.name} ${e.airportCode} v${e.assetVersion}") }
```

- `LLVenueList` is a `HashMap<String, LLVenueListEntry>` keyed by lower-case venue ID.
- `LLVenueListEntry` fields: `airportCode`, `assetVersion`, `beaconRegions` (type `llprotected.LLBeaconRegionEntry`, so don't rely on it), `hasDynamicPOIs`, `hasDynamicSecurityWaitTimePOIs`, `id: String?`, `locale`, `name`, `positioningSupported: List<String>`, `files: LLVenueFiles`.
- Pass `assetVersion` and `files` to `LLLocusMapsFragment.showVenue`. **Don't use `LLVenue.assetVersion`/`venueFiles` from `getVenueDetails` for this.** When the venue is cached, `getVenueDetails` uses the newest version on disk and doesn't check the server, so `showVenue` would keep showing stale map data.
- If a list is cached on disk, the SDK returns it immediately and refreshes in the background when online. With no cached list and no Internet, the call fails.

Callback form (as in the docs; blocks the calling thread):

```kotlin
LLVenueDatabase().getVenueList(object : LLOnGetVenueListCallback {
    override fun successCallback(venueList: LLVenueList) { /* venueList["lax"] */ }
    override fun failureCallback(throwable: Throwable) { }
})
```

```java
// Java: llVenueList.get("lax"), entry.getAssetVersion(), entry.getFiles(); LLVenueList is a HashMap (use keySet()/values()).
```

## Venue details: buildings and floors

```kotlin
val venue: LLVenue = LLVenueDatabase().awaitVenueDetails("lax")
for (b: LLBuilding in venue.buildings) {
    Log.d("Venue", "Building ${b.id} ${b.name} shouldDisplay=${b.shouldDisplay} default=${b.defaultLevel.id}")
    for (l: LLLevel in b.levels) Log.d("Venue", "  Level ${l.id} ordinal=${l.ordinal} name=${l.name}")
}
```

- `LLVenue`: `id`, `assetVersion`, `venueFiles`, `name`, `details`, `category`, `venueCenter: LLLatLng`, `buildings: List<LLBuilding>`, `hasDynamicPOIs`, `queueTypes: List<LLQueueType>` (4.2.8+). It also exposes a public `venue` property of an `llprivate` type. **Never use it.**
- `LLBuilding`: `id`, `name`, `shouldDisplay`, `levels: List<LLLevel>`, `defaultLevel`, `center: LLLatLng`.
- `LLLevel`: `id`, `ordinal: Int`, `name`, `details`, `building: LLBuilding`.

Older docs' Java sample iterated `Building`/`Level`. Those are internal types. The public types are **`LLBuilding`/`LLLevel`**. Older docs' Kotlin sample interpolates `"$building.id"`, which prints the object followed by ".id"; it needs `${building.id}`.

## POIs

Use `LLPOIDatabase.getPOIList(venueID, callback)` and `getPOIDetails(venueID, poiID, callback)`. The `LLPOI` field reference and its traps are in points-of-interest.md.

## Offline availability ("loaded venues")

```kotlin
val db = LLVenueDatabase()
val cached: Boolean = withContext(Dispatchers.IO) { db.isVenueAvailableOnDevice("lax") }                 // latest listed version fully on disk?
val thisVersion: Boolean = withContext(Dispatchers.IO) { db.isVersionOfVenueAvailableOnDevice("lax", assetVersion) }
```

The callback forms take `LLIsVenueAvailableOnDeviceCallback { successCallback(isAvailable: Boolean); failureCallback(Throwable) }`.

Latest server version, ignoring the disk cache:
- `getLatestAssetVersion(venueID, LLOnGetLatestAssetVersionListener)` is synchronous and returns a `String`.
- `getLatestAssetData(venueID, LLOnGetLatestAssetDataListener)` is asynchronous, calls back on Main, and returns an `LLVenueListEntry`.

## How map data updates

- First load: the SDK downloads the venue (about 5–8 MB), displays it and caches it.
- Later loads: the SDK shows the cached version immediately and downloads any newer version in the background. The new version is used on the next load, or immediately if the user taps the in-map "New map available" prompt.
- `LLDependencyInjector.singleton.onMapUpdateListener = object : LLOnMapUpdateListener { override fun onMapDataUpdated() { … } }` fires on Main when newer map data has been downloaded. It is available in map and headless modes (4.1.1+).
- To check versions, type `about:` in the map's search bar or tap the Atrius logo. The dialog shows Local Version and Server Version. To force an update, open the venue online, wait 10–20 s, then reload. Setting `LLConfiguration.singleton.doShowAboutOnShake = true` opens the dialog when the device is shaken.
- To clear everything locally (debug or support only), call `LLConfiguration.singleton.purgeDiskCache()` and/or `purgeLocusLabsSharedPreferences()`.

## Ship a map pack with the app (offline first launch)

1. Get the map pack from Atrius (help@atrius.com). **Do not create one yourself.**
2. Place it in `src/main/assets/locuslabs/`. In 4.2.10 the SDK looks for files named **`android-<ACCOUNT_ID>-<timestamp>.tar.xz`**, for example `android-A11F4Y6SZRXH4X-2015-09-04T22-02-48.tar.xz`. The docs call it "a single zip file"; keep the file exactly as Atrius delivers it.
3. Install the pack before the first `getVenueList`/`showVenue`, then load normally:

```kotlin
LLMapPackFinder.installMapPack(
    LLConfiguration.singleton.requireAccountID(),
    null,                                 // null = pick the newest matching pack in assets/locuslabs
    object : LLOnUnpackCallback {
        override fun onUnpack(didInstall: Boolean, throwable: Throwable?) {
            if (throwable != null) Log.e("MapPack", "install failed", throwable)
            // continue either way: load the venue list and showVenue (see displaying-the-map.md)
        }
    }
)
```

```java
LLMapPackFinder.Companion.installMapPack(accountId, null, callback); // no @JvmStatic → use .Companion
```

- Unpacking runs on a background thread and calls back on Main. If no install is needed, because a same-or-newer pack is already installed, or if lookup fails, the callback runs **synchronously** on the calling thread.
- Each pack is about 3–7 MB per venue and adds to the APK size.
- After installation the SDK keeps the venue updated online as usual.

## Pitfalls

- Using headless APIs before `applicationContext` and `accountID` are set causes `IllegalStateException` (`requireAccountID`).
- Calling headless APIs on the main thread on a cold cache freezes the UI. Use the suspend or IO wrappers.
- Creating a new database instance per call loses the caches.
- Using `Building`/`Level` (internal) instead of `LLBuilding`/`LLLevel` won't compile, and `LLVenue.venue` is internal.
- Using the llprotected `awaitVenueList`/`awaitPOI` without accepting that they can change in a minor release.
- A map pack with the wrong file name or account ID is ignored ("Looked for Map Pack but found none").
- Expecting `getLatestAssetVersion` to be asynchronous: it blocks.
