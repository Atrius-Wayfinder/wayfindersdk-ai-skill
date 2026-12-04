# User location ("blue dot"): positioning overview, external location data, permissions

Covers how to show the user's position on the map, follow-me mode, position-change callbacks, mapping floors from your location provider to Wayfinder levels, and which permissions are needed.

Sources:
- https://docs.atrius.com/docs/indoor-positioning-1
- https://docs.atrius.com/docs/location-services-overview-1
- https://docs.atrius.com/docs/external-location-data-1
- https://docs.atrius.com/docs/atrius-navigator (example provider)
- SDK 4.2.10 source: `LLLocusMapsFragment.kt` (`setCurrentLocation`, `setPositioningEnabled`, MapLibre location component with `useDefaultLocationEngine(false)`), `LLDependencyInjector.kt`, `LLNavigationDatabase.kt`, `LLConfiguration.kt`

## Key fact

**The Android SDK 4.2.10 does not determine the user's location itself.** It has no BLE beacon engine, no OS/GPS location engine, and does not use Google Fused Location. MapLibre's default location engine is explicitly disabled. The blue dot appears **only** when your app calls `LLLocusMapsFragment.setCurrentLocation(...)` with data from a provider you integrate, such as an indoor positioning SDK, Atrius Navigator or IndoorAtlas, or OS location you obtain yourself. The docs say the same: on Android, OS location must be ingested like any other external source.

So:
- The SDK needs **no location or Bluetooth permissions** and requests none at runtime.
- Your provider decides which permissions you need. Typically that is `ACCESS_FINE_LOCATION`/`ACCESS_COARSE_LOCATION`, plus `BLUETOOTH_SCAN` (with `neverForLocation` if applicable) and `BLUETOOTH_CONNECT` on API 31+ for BLE. On API ≤ 30, legacy `BLUETOOTH`/`BLUETOOTH_ADMIN` apply (declare them with `android:maxSdkVersion="30"`). Follow the provider's documentation.

Example runtime request for a provider that needs location (standard AndroidX API):

```kotlin
private val locationPermissionLauncher =
    registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { grants ->
        if (grants[Manifest.permission.ACCESS_FINE_LOCATION] == true) startMyPositioningProvider()
        else { /* keep the map without a blue dot; positioning is optional */ }
    }

fun requestPositioningPermissions() {
    locationPermissionLauncher.launch(arrayOf(
        Manifest.permission.ACCESS_FINE_LOCATION,
        Manifest.permission.ACCESS_COARSE_LOCATION
    ))
}
```

## Show or move the blue dot

```kotlin
// fun setCurrentLocation(latLng: LLLatLng?, levelID: String?)                                  (no ring)
// fun setCurrentLocation(latLng: LLLatLng?, levelID: String?, horizontalAccuracyMeters: Double?) (4.2.9+)
mapFragment.setCurrentLocation(LLLatLng(lat, lon), wayfinderLevelId, location.accuracy.toDouble())
```

- This must be called after the map is ready, otherwise it throws `IllegalStateException`. The docs recommend starting updates about 5 seconds after map-ready.
- Call it on the main thread. Internally it is debounced and waits for any in-progress route calculation.
- The first call turns on the blue dot, the My Location button and follow-me mode, and makes **Current Location** the default navigation origin.
- `levelID` must be a Wayfinder level ID from venue data (`LLLevel.id`). **Since 4.2.9 an unknown ID (for example the floor a provider reports for an outdoor fix) is ignored**: the blue dot stays at the last valid position, and `onWarningListener` receives an `LLUnknownLevelException` (`levelID`, `venueID`), once per level ID per venue (again only after a position on one of the venue's levels). No warning is passed while positioning is disabled. On 4.2.8 and earlier it threw per update and reached `onFailureListener` as an `IllegalArgumentException`. `LLNavigationDatabase.setCurrentLocation` ignores an unknown level ID the same way (keeps its previous Current Location).
- **Floor debounce (4.2.9+):** a single stray floor report no longer changes the floor. A new floor is committed after it is reported twice in a row or has persisted for 1.5 s, whichever is first; until then the blue dot follows the lat/lng on the previous floor. The first floor after positioning starts, and a move into a different building, are not delayed.
- Update rate: no more than about 2 per second (docs). Calling faster than `LLConfiguration.singleton.cameraAnimationDurationMilliseconds` (250 ms) causes erratic camera movement in follow-me mode. Sanity-check positions before passing them in.
- **Remove the blue dot**, for example when you have had no fix for a while: `mapFragment.setCurrentLocation(null, null)`.
- Positions you pass in are also used by headless `LLNavigationDatabase.getDirections` and `getMultipointDirections` when they resolve `LLNavigationPointForCurrentLocation` (4.2.7+).

**Accuracy ring (4.2.9+, matches iOS):** pass the provider's error radius in meters (for example `Location.accuracy`) as `horizontalAccuracyMeters`. The SDK draws a translucent blue ring (`#215FEB` at 30% opacity) around the blue dot, scaled with the map. Its radius is 0.75 × the reported accuracy, and accuracies above 30 m count as 30 m. `null`, zero, negative, NaN or infinite accuracy hides the ring without affecting the dot. The two-argument overload draws no ring. The ring is hidden with the dot's colour when MapLibre marks the position stale (30 s after the last update), so it shows continuously only for a provider that keeps reporting. The reported accuracy is also sent as `userPositionErrorRadius` on the `userPosition` analytics event (analytics.md). On 4.2.8 the 3-argument overload does not exist.

## Enable or disable positioning

```kotlin
mapFragment.setPositioningEnabled(false) // hides the blue dot and ignores ALL later setCurrentLocation calls
mapFragment.setPositioningEnabled(true)  // default; the previous position is NOT restored
```

## Map external floor IDs to Wayfinder level IDs

Your provider will use its own floor identifiers, so maintain a mapping table. Atrius (help@atrius.com) can help build it if you send them the provider's building and floor IDs.

```kotlin
private val providerFloorToWayfinderLevel = mapOf(
    "T48L3" to "lax-terminal6-departures"   // example only
)

fun onProviderLocation(lat: Double, lon: Double, providerFloorId: String) {
    val levelId = providerFloorToWayfinderLevel[providerFloorId] ?: return // unknown floor: skip
    mapFragment.setCurrentLocation(LLLatLng(lat, lon), levelId)
}
```

If the provider calls back on a background thread, post the update to the main thread, for example with `lifecycleScope.launch(Dispatchers.Main) { … }`.

## Listen for position changes

```kotlin
LLDependencyInjector.singleton.onPositionChangedListener = object : LLOnPositionChangedListener {
    override fun onPositionChanged(latLng: LLLatLng?, level: LLLevel?) {
        // Fired on the main thread after each setCurrentLocation is applied; values may be null.
    }
}
```

By design, the `level` argument is the floor **currently shown on the map**, which is not necessarily the blue dot's floor. If you need the user's floor, use the level ID you passed to `setCurrentLocation`.

## Related configuration (`LLConfiguration.singleton`)

| Property | Default | Effect |
|---|---|---|
| `followMeCameraRadiusInMeters: Int` | `35` | 4.2.8+: how tightly follow-me frames the user. Before 4.2.8 the camera zoomed in fully |
| `hideFollowMeModeButton: Boolean?` | `null` | 4.2.8+: show or hide the My Location button independently of `hideMapControls` |
| `distanceFromCurrentLocationToNavPathRequiredToRecalculateRouteInMeters: Int` | `10` | Off-route distance that triggers a reroute. Since 4.2.9 it is measured to the route ahead of the user, so walking forward along the route never triggers it |
| `offRouteDistanceThresholdInMeters: Int` | `10` | 4.2.9+: distance at which `onRouteDeviationListener` fires (directions.md). Clamped to the value above; zero or less is ignored with a warning |
| `continuousCourseUp: Boolean` | `true` | 4.2.9+: during guidance from the current location with follow-me on, the map turns to the bearing of the nearest route segment on every position update (changes under 5° ignored). `false` restores "course-up only when a step is shown" |
| `cameraAnimationDurationMilliseconds: Long` | `250L` | Camera animation time. Don't update faster than this |

Behaviour notes from the release notes:
- Since 4.2.8, rerouting continues even when the user has turned off follow-me mode by panning or zooming.
- The route bar shows "Arrived" at the destination.
- Since 4.2.9, route guidance from the current location advances the shown step by itself when the user reaches its waypoint (within 5 m, same floor; see directions.md), whether or not follow-me is on.
- Since 4.2.9, the navigation input blanks any "Current Location" stop when the position is lost (positioning disabled or the provider stops reporting). An active route stays up. When the position returns, "Current Location" is offered again through "Relevant to me" and becomes the default origin on the next fresh open.

## Background events and Atrius Navigator

The docs also describe "Background Events" use cases such as proximity notifications. The Wayfinder SDK provides no background-location API, so those belong to your positioning provider. For the Atrius Navigator integration pattern, see integrations.md.

## Pitfalls

- Expecting a blue dot without calling `setCurrentLocation` doesn't work: the SDK never locates the user by itself.
- Adding location or Bluetooth permissions "for the SDK" is unnecessary. Only the provider needs them.
- Calling `setCurrentLocation` before map-ready throws `IllegalStateException`.
- Passing provider floor IDs instead of Wayfinder level IDs means every update is ignored (4.2.9+, with an `LLUnknownLevelException` warning) or fails (4.2.8).
- After `setPositioningEnabled(false)`, every `setCurrentLocation` call is silently ignored until you re-enable.
- The `horizontalAccuracyMeters` overload exists only from 4.2.9. A ring needs it; the two-argument call draws none.
- Don't treat an `LLUnknownLevelException` warning as an error: it means the provider reported a floor that isn't in the venue (often outdoors).
- Updates faster than 250 ms cause camera jitter.
