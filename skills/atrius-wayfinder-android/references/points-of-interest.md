# Points of Interest (POIs): show a POI, read POI data, POI callbacks

Covers opening a POI on the map, the `LLPOI` model (fields, types, traps), and handling taps on a POI's URL or phone number. For extra POI buttons, see custom-actions-and-deep-linking.md.

Sources:
- https://docs.atrius.com/docs/points-of-interest-1
- https://docs.atrius.com/docs/showing-a-poi-2
- https://docs.atrius.com/docs/pois-1
- https://docs.atrius.com/docs/adding-a-button (cross-ref)
- SDK 4.2.10 source: `LLLocusMapsFragment.kt`, `LLPOI.kt`, `LLPOIDatabase.kt`, `LLConstants.kt`, llprivate `POI.kt` (for property types)

## Show a POI on the map

```kotlin
private fun onMapReady() {
    mapFragment.showPOI("870") // POI ID (string). "870" = Starbucks near Gate 60 at the demo venue "lax"
}
```

- Signature: `fun showPOI(poiID: String)`.
- It must be called after the map is ready, otherwise it throws `IllegalStateException`. It first pops the SDK UI back to the main screen and cancels anything the user had open.
- If the POI ID doesn't exist, nothing is shown. No exception is thrown.
- Get POI IDs from search (search.md), from `LLPOIDatabase.getPOIList` (below), from Atrius, or from the Venue Management System. **Don't invent POI IDs.**

## Load POI data (works headless, with no map required)

```kotlin
val poiDatabase = LLPOIDatabase()   // reuse one instance: it caches POIs per venue

poiDatabase.getPOIDetails("lax", "870", object : LLOnGetPOIDetailsCallback {
    override fun successCallback(poi: LLPOI) { Log.d("POI", "${poi.name} ${poi.id}") }
    override fun failureCallback(throwable: Throwable) { Log.e("POI", "failed", throwable) }
})

poiDatabase.getPOIList("lax", object : LLOnGetPOIListCallback {
    override fun successCallback(pois: List<LLPOI>) { pois.forEach { Log.d("POI", "${it.name}, ${it.id}") } }
    override fun failureCallback(throwable: Throwable) { Log.e("POI", "failed", throwable) }
})
```

Threading: these calls are **synchronous**. They run `runBlocking` internally, may read from disk or download venue data, and call the callback **on the calling thread before returning**. An unknown POI ID produces `failureCallback(Throwable("Unknown POI ID"))`. Calling them from a background thread is officially supported. To keep the UI thread free, see venue-data-and-headless.md, which has coroutine wrappers. Callbacks are Kotlin interfaces, so in Kotlin use `object : …`. Lambdas don't compile. In Java you may use a lambda only for single-method interfaces, and these callbacks have two methods.

Older docs' Kotlin "Load a single POI" sample (`object : LLOnGetPOIDetailsCallback()` with non-`override` funs and `llpoi.getName()`) did not compile. Use the form above.

## `LLPOI` reference (4.2.10)

| Property / method | Type | Notes |
|---|---|---|
| `id` | `String` | |
| `name` | `String` | May be a temporary "Flash Update" override from the dynamic feed (4.2.7+) |
| `description` | `String?` | |
| `latLng` | `LLLatLng` | |
| `level` | `LLLevel` | `level.id`, `level.ordinal`, `level.name`, `level.building` |
| `category` | `String` | e.g. `"eat.bar"` |
| `url` | `String?` | Primary website link |
| `parkingURL` | `String?` | Parking reservation link |
| `mobileOrderingURL` | `String?` | **4.2.9+: a plain `String?`**, null when the POI has no mobile ordering link (like `parkingURL`). **Source-incompatible with 4.2.8**, where it returned the internal `com.locuslabs.sdk.llprivate.Link?`: replace `poi.mobileOrderingURL?.url` with `poi.mobileOrderingURL`. The "Order Online" button already works without your code. |
| `phone` | `String?` | |
| `displayTags` | `List<String>` | |
| `hiddenTags` | `List<String>` | Non-displayed search tags |
| `hours` | `LLWeeklyOperatingHours?` | `.clauses: List<List<LLOperatingHoursClause>>`. A clause has `day`, `startTime`, `endTime`, `startHour`, `startMinute`, `endHour`, `endMinute`, `hours` |
| `openClosedSensorStatus` | `Int` | Compare with `POI_SENSOR_STATUS_OPEN` (1), `POI_SENSOR_STATUS_CLOSED` (2), `POI_SENSOR_STATUS_UNAVAILABLE` (3) |
| `imageURLs` | `List<String>` | The first is the main image |
| `nearbyLandmark` | `String?` | |
| `showWindow` | `Boolean` | |
| `isAfterSecurity` | `Boolean` | |
| `isQueueTimeDynamic` | `Boolean` | **Throws `IllegalArgumentException` for POIs without dynamic queue data.** Read it only for queue POIs such as security checkpoints, and wrap it in `runCatching` |
| `additionalAttributes` | `Map<String,String>`-like | Venue-specific extra attributes |
| `externalIds` | `List<Pair<String,String>>` | |
| `dynamicData` | `Map<String, Map<String, Any>>` | Raw dynamic feed. Its shape is not a contract |
| `availableQueueSubtypeIds(queueTypeId: String)` | `List<String>` | 4.2.8+: lanes at this POI's checkpoint, e.g. `[general, clear]`. Pass `LL_QUEUE_TYPE_SECURITY_LANE`. Returns empty if the POI isn't a queue of that type. See directions.md |
| `isGrabEnabled` | `Boolean` | **Deprecated, always `false`**. Delete any usage (GRAB removed in 4.2.0) |
| `isTemporarilyClosed`, `queueTime` | | **Deprecated.** `queueTime` throws if there is no dynamic queue data. Avoid both |

## Handle POI website, phone and "Order Online" taps

The SDK does **not** open links or dial by itself. Register these listeners, which are global singletons and are called on the main thread:

```kotlin
LLDependencyInjector.singleton.onPOIURLClickedListener = object : LLOnPOIURLClickedListener {
    override fun onPOIURLClicked(url: String) {   // website, menu, shop and "Order Online" (mobile ordering) URLs
        context.startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(url)))
    }
}
LLDependencyInjector.singleton.onPOIPhoneClickedListener = object : LLOnPOIPhoneClickedListener {
    override fun onPOIPhoneClicked(phone: String) {
        context.startActivity(Intent(Intent.ACTION_DIAL, Uri.parse("tel:$phone")))
    }
}
```

- Parking "Reserve" buttons open the browser directly and do not use this listener. Hide them globally with `LLConfiguration.singleton.disableBookParkingPOIButtons = true`.
- Older docs' Java samples used `Uri.parse(phone)` without the `tel:` prefix. Keep the prefix.

## Behaviour notes (4.2.9+)

- **Unsupported link types:** a POI with a link of a type the SDK doesn't recognise now loads. Only that link is skipped (the rest keep their order) and `onWarningListener` gets one warning per skipped link, with its type and the POI ID, each time the venue's POIs load. On 4.2.8 and earlier the whole POI vanished from the map, search and routing and `onFailureListener` was called.
- **Operating-hours text follows the requested locale** ("Open 24 hours", the "start - end" range, "last flight"), not the app language. `LLPOIDatabase.getSearchResults(..., locale)` for French on an English device now gives French text. The map UI always requests the app's locale, so it is unchanged.

## Pitfalls

- Calling `showPOI` before the map is ready throws `IllegalStateException`.
- Upgrading from 4.2.8: code that reads `mobileOrderingURL?.url` / `.label` no longer compiles (it is `String?` now). Conversely, on 4.2.8 treating it as a `String` fails to compile. Or rely on the SDK's built-in "Order Online" button and `onPOIURLClickedListener`.
- Reading `isQueueTimeDynamic`/`queueTime` on ordinary POIs throws.
- Creating a new `LLPOIDatabase()` per call discards its cache and reloads the venue each time.
- Calling headless POI APIs on the main thread blocks the UI on a cold cache.
- If `onPOIURLClickedListener` isn't set, link and "Order Online" taps do nothing.
