# Migration and version history (to 4.2.10)

Covers upgrading from 3.x and 4.0/4.1 to 4.2.10, removing GRAB, and the behaviour changes in 4.2.x that affect integration code.

Sources:
- https://docs.atrius.com/docs/whats-new-in-40-1
- https://docs.atrius.com/docs/upgrading-to-40-1
- https://docs.atrius.com/docs/removal-of-grab-in-420
- https://docs.atrius.com/docs/grab-gigration-guide
- https://docs.atrius.com/docs/android-release-notes
- SDK 4.2.10 `CHANGELOG.md` and source (`LLConfiguration.kt`, `LLPOI.kt`, `LLConstants.kt`)

## Upgrade checklist to 4.2.10

1. Set the dependency to `com.locuslabs:locuslabs-android-sdk:4.2.10`.
2. Raise the build requirements: **compileSdk 37**, AGP ≥ 8.9.1 that supports API 37, **Kotlin ≥ 2.1**, and **JDK 21** for Gradle (installation.md). Earlier 4.x needed only compileSdk 35 and older Kotlin.
3. Move back handling from `onBackPressed()` to `OnBackPressedDispatcher` or Compose `BackHandler`. Since 4.2.7 this is required once you target an API level with predictive back.
4. Check World View: `enableWorldView` **defaults to `true` since 4.2.7**. Set it to `false` before loading if you don't want it.
5. Security lanes: since 4.2.7 an empty `selectedQueueSubtypes` means the **general lane**, not the fastest lane. Pass lanes explicitly if your app relied on the old behaviour.
6. Multi-stop headless routes: since 4.2.7 an unresolvable stop makes the whole request fail with "Invalid Request" instead of being skipped.
7. Remove the GRAB code (below).
8. Use `LL_IMMIGRATION_LANE_GLOBAL_ENTRY` (`"globalEntry"`) instead of the deprecated `LL_IMMIGRATION_LANE_GLOBAL` (4.2.5).
9. Remove any manual lifecycle forwarding (`mapFragment.onStart()` and so on) copied from older samples (displaying-the-map.md).
10. **From 4.2.8 to 4.2.9/4.2.10 (source-incompatible bits first):**
    - `LLPOI.mobileOrderingURL` is now `String?`. Change `poi.mobileOrderingURL?.url` to `poi.mobileOrderingURL`, and drop any `llprivate.Link` import.
    - Don't rely on SDK logcat output: nothing is logged since 4.2.9. Remove workarounds for the old whole-app `Log` stripping, and use `onFailureListener` / `onWarningListener`.
    - Update `onFailureListener` filters: unknown level IDs from `setCurrentLocation` now arrive at **`onWarningListener`** as `LLUnknownLevelException`, not at `onFailureListener` as `IllegalArgumentException`.
    - Expect POIs with unsupported link types to load (with a warning) rather than vanish.
    - Behaviour changes you get without code changes: `continuousCourseUp` (default on), auto-advancing guidance steps, guidance opening on the first real instruction, the floor debounce, category-query search (`eat:pizza`), locale-following POI hours.
    - Optional new APIs: the 3-argument `setCurrentLocation` (accuracy ring), `onRouteDeviationListener` / `onArrivalListener` with `offRouteDistanceThresholdInMeters`, `relativeStepDirections` (4.2.10).

## Removing GRAB (4.2.0)

GRAB ordering was replaced by data-driven **Order Online**. A POI `links` entry of type `mobileordering` shows an "Order Online" button, and a venue-level action is added to the search sheet. Taps go to `LLDependencyInjector.singleton.onPOIURLClickedListener`. No app configuration is needed. Analytics `actionType` changes from `grab` to `mobileordering`.

The change is binary-compatible. Kept as deprecated no-ops:

| API | Status in 4.2.10 | Action |
|---|---|---|
| `LLConfiguration.grabCustomerId` | `@Deprecated`, ignored | Delete the assignment |
| `LLConfiguration.grabStyles` | `@Deprecated`, ignored | Delete the assignment and the `GrabStyles` import |
| `LLPOI.isGrabEnabled` | `@Deprecated`, always `false` | Delete branches that use it |

Also remove:
- The GRAB AAR dependency (`implementation(name: "grab-framework-…", ext: "aar")`), the local AAR file, and any `flatDir { dirs 'libs' }` entry that exists only for it. Keep them if GRAB is used elsewhere in the app.
- ProGuard rules such as `-keep class com.cursus.** { *; }`.
- Imports such as `com.cursus.sky.grabsdk.*`.

The replacement POI data is `LLPOI.mobileOrderingURL` (4.2.3+). In 4.2.8 its type was the internal `Link?` (read `.url`); from 4.2.9 it is `String?` (points-of-interest.md). If a venue still has `grab` links, Atrius must update the venue data.

## From 3.x

Upgrading from 3.x to 4.x needs only the version bump. Then apply the 4.2.10 checklist above. Notes for apps still on very old 3.x:
- Theme keys moved. The default theme is `locuslabs/lluithemes/default.json`. Override it with `LLConfiguration.singleton.llUIThemeDefaultFilePathRelativeToAssetsDir`. `view.overlay.bottom` is gone, because the bottom buttons moved into the search sheet.
- Custom Actions default file: `locuslabs/llplaces/defaultLLCustomActions.json`. Override it with `customActionsFilePathRelativeToAssetsDir`. A bad file causes a `JsonParseException` with the message "Expected custom actions file…".
- `LLLocusMapsFragment.loadVenue(...)` is deprecated; use `showVenue(...)`.
- The `showDirections(originPOIID: String, destinationPOIID: String, …)`, `LLNavigationDatabase.getDirections(venueID, originPOIID, destinationPOIID, …)` and old `showMarker` overloads are deprecated; use the `LLNavigationPoint` and ordinal forms.
- 3.2.23 switched from Mapbox to MapLibre. If classes clash after upgrading, clear the Gradle caches.

## 4.x highlights (what exists in which version)

| Version | Integration-relevant changes |
|---|---|
| 4.0.0 | Multi-point routing in the UI (2–5 stops, reorder or remove in real time) |
| 4.1.1 | compileSdk 35, 16 KB page support, `LLOnMapUpdateListener` (`onMapUpdateListener`), Greek |
| 4.1.2 | "Reserve Parking" CTAs (`disableBookParkingPOIButtons`), dynamic routing |
| 4.2.0 | WCAG 2.2 AA work, edge-to-edge support, Order Online (mobile ordering) and GRAB removal, POI open/closed status |
| 4.2.1 | MapLibre 11.13.5, native memory-leak fixes |
| 4.2.3 | `LLConstants` queue-type and lane constants, `LLPOI.mobileOrderingURL`, map-pack install alignment (newer packs install) |
| 4.2.5 | `globalEntry` canonical lane ID. Custom Actions provider callback (`LLDependencyInjector.customActionsProvider`) |
| 4.2.6 | World View (`enableWorldView`, `worldViewHighContrast`, clamp overrides). Animated route lines. Tested on API 37; AGP 9.0.1; androidx.activity 1.13.0 |
| 4.2.7 | `showMultipointDirections` / `showMultipointDirectionsSummary`. `LLSegment.distanceMeters` / `estimatedTimeMinutes`. Headless routes use the map's current location. General-lane default. `enableWorldView` defaults to true. `worldViewTileHostOverride`. Flash Updates (dynamic POI names). Predictive-back note |
| 4.2.8 | Security-lane APIs (`LLSegment.poiID` / `queueTypeID`, `LLPOI.availableQueueSubtypeIds`, `LLVenue.queueTypes`, `LLQueueType` / `LLQueueSubtype`). `followMeCameraRadiusInMeters`. `hideFollowMeModeButton`. Dark World View. "Arrived" state. Rerouting with follow-me off |
| 4.2.9 | `setCurrentLocation(latLng, levelID, horizontalAccuracyMeters)` accuracy ring (+ `userPositionErrorRadius` analytics). `onRouteDeviationListener` / `onArrivalListener` and `offRouteDistanceThresholdInMeters`. `continuousCourseUp` (default true). `LLPOI.mobileOrderingURL: String?` (**breaking**). No more SDK logcat output and no whole-app `Log` stripping. `LLUnknownLevelException` warning and ignored unknown-level positions. Floor-change debounce. Guidance steps auto-advance and open on the first real instruction. Unsupported POI link types skipped with a warning. Category queries (`eat:pizza`). POI hours follow the requested locale. Fixes: route recalculation failure no longer freezes positioning; IndexOutOfBounds in `getWayPointForNavSegmentAtIndex`; nav-input text cleared by position updates; security-lane sheet deselect styling; zero-distance steps omit the distance |
| 4.2.10 | `LLConfiguration.relativeStepDirections` (opt-in "Turn left and walk 90 meters to" wording; 16 new strings) |

**Only the APIs listed above and in api-index.md exist in 4.2.10.** Check the API reference for 4.2.10 before using anything not listed in this skill. Still absent: a View/Composable map, `removeMarker`, any analytics event callback (`OnAnalyticsEventListener` is not accepted by `LLDependencyInjector`).

## Pitfalls

- Upgrading the version without raising compileSdk, Kotlin and JDK breaks the build.
- Keeping `onBackPressed()` overrides on targetSdk 36+ makes the app close on back.
- World View appearing unexpectedly after the upgrade, because the default flipped in 4.2.7.
- Leaving deprecated GRAB setters in place: harmless, but noisy.
