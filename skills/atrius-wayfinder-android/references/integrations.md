# Integrations: Atrius Navigator (positioning provider) and other location SDKs

Covers feeding positions from the Atrius Navigator SDK, or any third-party indoor positioning SDK, into the Wayfinder map. Also lists the removed GRAB integration.

Sources:
- https://docs.atrius.com/docs/integrations-2
- https://docs.atrius.com/docs/atrius-navigator
- https://docs.atrius.com/docs/external-location-data-1
- SDK 4.2.10 source: `LLLocusMapsFragment.setCurrentLocation`, `LLLatLng`

## General pattern (any positioning provider)

The Wayfinder SDK has no positioning engine, so every integration follows the same pattern:

1. Add the provider's SDK and declare the permissions it needs (location, Bluetooth and so on), and request them at runtime.
2. Keep a lookup table from the provider's floor and site IDs to Wayfinder level and venue IDs.
3. On each provider location update, call `mapFragment.setCurrentLocation(LLLatLng(lat, lng), wayfinderLevelId)` on the main thread, after map-ready.
4. On loss of signal, call `setCurrentLocation(null, null)`.

See user-location-and-positioning.md for the Wayfinder side in detail.

## Atrius Navigator SDK

> The Navigator calls below (`Core`, `LocationManagerV3`, `LocationManagerV3Listener`, `CoordinateSystem`, …) are **quoted from the Atrius docs and could not be verified**. They belong to a separate SDK (Navigator Android SDK 4.5.4+, documented for Wayfinder 3.2+) that is not part of this repository. Check them against the Navigator documentation (login required): https://learn.buildingos.com/docs/atrius-navigator-sdk. Downloads: https://buildingos.com/files/

Setup per the docs:
- Navigator AARs go in `app/libs/`: `core-4.5.4.aar`, `location-4.5.4.aar`, `actionzone-4.5.4.aar`, `route-4.5.4.aar`.
- Dependencies, Groovy (from the docs):

```groovy
implementation(name:'core-4.5.4', ext:'aar')
implementation(name:'location-4.5.4', ext:'aar')
implementation(name:'actionzone-4.5.4', ext:'aar')
implementation 'org.altbeacon:android-beacon-library:2.16.3'
implementation 'com.google.code.gson:gson:2.8.5'
```

The Kotlin DSL equivalent of a local AAR is `implementation(files("libs/core-4.5.4.aar"))` and so on. The `name:/ext:` form requires a `flatDir` repository, which is deprecated and conflicts with `RepositoriesMode.FAIL_ON_PROJECT_REPOS`. Also note that the SDK already brings Gson 2.10.1, so Gradle resolves the higher version.

- Permissions per the docs: `CAMERA`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, plus legacy `BLUETOOTH`/`BLUETOOTH_ADMIN`. On API 31+, BLE scanning normally also needs `BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT`; confirm with the Navigator docs.
- Credentials from Atrius: partner UUID, API token, environment ID, and optionally a proximity UUID for auto-loading sites. **Ask the user for these and do not hard-code secrets in source control.**

Wayfinder side of the documented listener (condensed):

```kotlin
private val floorLookup: Map<Int, String> = mapOf(/* navigatorFloorId to wayfinderLevelId */)
private var lastLatLng: LLLatLng? = null

// inside the Navigator LocationManagerV3Listener (per docs):
override fun onLocationUpdate(location: Location?) {
    if (location != null) {
        lastLatLng = LLLatLng(location.y, location.x)          // docs: y = latitude, x = longitude (GEOGRAPHIC coords)
        mapFragment.setCurrentLocation(lastLatLng, floorLookup[location.floorId])
    }
}
override fun onFloorChange(newFloor: Floor?, oldFloor: Floor?) {
    mapFragment.setCurrentLocation(lastLatLng, newFloor?.id?.let { floorLookup[it] })
}
```

Corrections to the docs' sample:
- `registerForActivityResult(...)` must be called before the Activity is STARTED, for example as a property initialiser. The docs call it lazily inside a helper, which throws `IllegalStateException` if it runs after `onStart`.
- `observe(this, { … })` uses old LiveData syntax. Use `observe(this) { … }`.
- Make sure `setCurrentLocation` runs on the main thread and only after Wayfinder's map-ready callback. Calling it earlier throws.

## IndoorAtlas, Google indoor location, OS location

The docs mention these as possible sources. None of them is wired into the Wayfinder Android SDK, so use the general pattern above. OS or Google location rarely provides a reliable indoor floor, so you need your own floor mapping.

## GRAB (removed)

The GRAB food-ordering integration was removed in 4.2.0 and replaced by data-driven "Order Online" buttons that open URLs through `onPOIURLClickedListener`. See migration-and-versions.md.

## Pitfalls

- Integrating a provider but forgetting the floor-ID mapping: `setCurrentLocation` with an unknown level is ignored (4.2.9+, an `LLUnknownLevelException` goes to `onWarningListener`; 4.2.8 reported it to `onFailureListener`) and the blue dot never moves.
- Calling `setCurrentLocation` from the provider's background thread.
- Trusting the docs' Navigator snippet verbatim, including the late `registerForActivityResult` and the `flatDir` AAR syntax.
