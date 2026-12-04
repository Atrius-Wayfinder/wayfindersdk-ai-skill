# Map interactivity: camera, level, zoom, map taps, map state

Covers programmatic control of the map camera and floor, reading the current camera and level state, and listening for user taps on the map.

Sources:
- https://docs.atrius.com/docs/map-interactivity-2
- SDK 4.2.10 source: `LLLocusMapsFragment.kt`, `LLConfiguration.kt`, `LLDependencyInjector.kt`

All APIs below are on `com.locuslabs.sdk.llpublic.LLLocusMapsFragment` unless stated otherwise. Call them on the **main thread** after the map is ready, meaning `onInitializationProgressListener` has reported `PROGRESS_BAR_FRACTION_FINISH`.

## Center, zoom and change floor: `changeMapParams`

```kotlin
// signature: fun changeMapParams(latLng: LLLatLng?, levelID: String?, zoomRadius: Int?)
mapFragment.changeMapParams(
    LLLatLng(33.94111840659421, -118.4020016035362), // center (lat, long)
    "lax-terminal6-lounge",                          // level (floor) ID, e.g. from LLVenue.buildings[].levels[].id
    40                                               // zoom radius in meters of the narrow side of the screen
)
```

| Parameter | Meaning | `null` |
|---|---|---|
| `latLng: LLLatLng?` | New map center | Center unchanged |
| `levelID: String?` | Floor to display. It must exist in the venue, otherwise `IllegalArgumentException` | Level unchanged |
| `zoomRadius: Int?` | Radius in **meters** across the narrow side of the screen. Smaller values zoom in further | Zoom unchanged |

- Calling it before load finishes throws `IllegalStateException`.
- Don't call it more often than every `LLConfiguration.singleton.cameraAnimationDurationMilliseconds` (default `250L`). Faster calls cause erratic pan and zoom.
- You can get level IDs from `LLVenueDatabase.getVenueDetails` → `LLVenue.buildings` → `LLBuilding.levels` → `LLLevel.id` (venue-data-and-headless.md), or from `LLPOI.level.id`.

### Setting the camera at launch

The SDK normally pans and zooms to the venue when it loads. To apply your own camera immediately, disable that **before `showVenue`** and call `changeMapParams` when the map is ready:

```kotlin
LLConfiguration.singleton.preventInitialPanAndZoom = true   // before showVenue (global)
// ...
private fun onMapReady() {
    mapFragment.changeMapParams(LLLatLng(33.9411, -118.4020), "lax-terminal6-lounge", 40)
}
```

```java
LLConfiguration.Companion.getSingleton().setPreventInitialPanAndZoom(true);
mapFragment.changeMapParams(new LLLatLng(33.9411, -118.4020), "lax-terminal6-lounge", 40);
```

## Read current map state

| API | Returns | Notes |
|---|---|---|
| `getMapLatLng(): LLLatLng` | Camera center | Crashes if the map isn't initialised yet. Call only after ready |
| `getMapLevelId(): String?` | Selected level ID | `null` when the map isn't focused on a building |
| `getMapZoomRadius(): Double` | Current zoom radius in meters | |

## Zoom and pan buttons (undocumented but public in 4.2.10)

`zoomIn()` and `zoomOut()` animate one zoom level. `panMapCamera(direction: String)` pans a fixed 300 px; `direction` is `"UP"`, `"DOWN"`, `"LEFT"` or `"RIGHT"` (case-insensitive), and any other value is ignored. All three silently do nothing until the map is initialised. The SDK already shows its own accessible pan/zoom buttons when a hardware keyboard or mouse is attached.

## Listen for taps on the map

```kotlin
LLDependencyInjector.singleton.onClickAtLatLngListener = object : LLOnClickAtLatLngListener {
    override fun onClickAtLatLng(latLng: LLLatLng) {
        // User tapped the map, but not on a POI or marker. latLng.latitude / latLng.longitude
    }
}
```

- The callback fires on the main thread.
- Taps on POIs open the SDK's POI view and do **not** trigger this listener. Taps on your custom markers go to the marker's `LLOnMarkerClickListener` (markers-and-icons.md).

## Related configuration (`LLConfiguration.singleton`, global, set before `showVenue`)

| Property | Default | Effect |
|---|---|---|
| `preventInitialPanAndZoom: Boolean` | `false` | Skip the SDK's initial camera move |
| `cameraAnimationDurationMilliseconds: Long` | `250L` | Pan/zoom animation duration |
| `followMeCameraRadiusInMeters: Int` | `35` | Camera framing in follow-me mode (4.2.8+). Values ≤ 0 are ignored |
| `hideMapControls: Boolean` | `false` | Hide search, level selector, nav input and the follow-me button |
| `hideFollowMeModeButton: Boolean?` | `null` | 4.2.8+: `null` follows `hideMapControls`; `true` or `false` overrides it |
| `enableWorldView: Boolean` | **`true`** (since 4.2.7) | Draw surrounding roads, water and so on. Also relaxes the pan/zoom limits; see custom-actions-and-deep-linking.md#world-view |

## Pitfalls

- An unknown `levelID` passed to `changeMapParams` throws `IllegalArgumentException`. Get IDs from venue data and don't guess them.
- `zoomRadius` is in meters and is not a MapLibre zoom level.
- Calling camera APIs in a tight loop, faster than 250 ms, causes jitter.
- If the user is in the POI view or navigation input, `changeMapParams` works but the map may be covered.
- Never reach into `mapView` (a MapLibre `MapView`) to move the camera. Use the APIs above.
