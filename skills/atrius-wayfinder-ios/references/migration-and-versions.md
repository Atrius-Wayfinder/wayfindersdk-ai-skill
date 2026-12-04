# Migration and versions

This file covers upgrading to 4.2.10 from older SDKs (3.x → 4.0, MapLibre 6.25.0, Grab removal, iOS 15 minimum), lists deprecated APIs and their replacements, and summarizes the release notes.

Sources:
- https://docs.atrius.com/docs/whats-new-in-40
- https://docs.atrius.com/docs/upgrading-to-40
- https://docs.atrius.com/docs/swift-package-manager
- https://docs.atrius.com/docs/upgrading-maplibre
- https://docs.atrius.com/docs/removal-of-grab-in-420-1
- https://docs.atrius.com/docs/grab-migration-guide
- https://docs.atrius.com/docs/ios-15-minimum-in-428
- https://docs.atrius.com/docs/ios-release-notes
- SDK 4.2.10 `CHANGELOG.md` and public headers

## Upgrade checklist to 4.2.10

From 4.2.8 the only source-level break is the removal of `LLLocusLabs.showHighContrastMap` (item 8). The rest are behaviour changes to re-test.

1. **Deployment target must be iOS 15.0 or later.** Otherwise stay on 4.2.7.
2. **Move to SPM** if you're still on CocoaPods (deprecated) or a manual install. See `installation.md`.
3. **MapLibre must be exactly 6.25.0** (required since 4.2.3).
4. **Remove Grab** (removed in 4.2.1).
5. **Replace deprecated APIs** (see the table below). In particular, change `LLImmigrationLaneGlobal` to `LLImmigrationLaneGlobalEntry`.
6. **Build for iOS 27 with Xcode 27.** The app must use the UIScene lifecycle, which the SDK supports.
7. **Re-test:**
   - map load and `mapViewReady`,
   - directions, including security lanes,
   - external positioning, which is rate limited to 2 Hz since 4.2.6,
   - dark mode, if you use custom themes,
   - World View (now on by default), embedded-map back handling, and any code that waits on `LLPOIDatabase` completions.
8. **From 4.2.8 to 4.2.10 (4.2.9 and 4.2.10 changes):**
   - **Remove `LLLocusLabs.setup().showHighContrastMap`** (removed; for high contrast use `mapView.worldViewHighContrastEnabled`).
   - **World View is on by default** (`worldViewEnabled` is `true`). Set it to `false` if the app doesn't want it. Runtime changes still apply on iOS.
   - **POI loads always call back** (`nil` or `[]` on failure). Drop your own timeouts; use `resultHandler:` variants or `poiDatabase(_:poiLoadFailed:error:)` to see the error. Callbacks are on the main queue.
   - **Embedded maps:** set `showBackButton = false` and use `hasBackStackItems` / `popBackStack()`.
   - **Navigation:** new `mapView(_:didDeviateFromRouteByDistance:)` and `mapViewDidArriveAtDestination(_:)`; `offRouteDistanceThresholdInMeters`; reroute hysteresis on by default (`rerouteHysteresis = false` restores the old 15 m rerouting); opt-in `relativeStepDirections`.
   - **Positions with an unknown `floorId` are ignored**; the accuracy ring is capped at 30 m for all sources.
   - **Locale:** ETA, booking, POI event, check-in and operating-hours text now follow `LLConfiguration.language`, not the device locale, and ETAs follow the device 12/24-hour setting.

### From 3.2+ to 4.0

Only the version number needs to change. The 4.0 headline feature is **multi-point routing**: 2–5 stops, reorder or remove stops while navigating, and per-stop step lists. It's exposed through `openNavigationView(with:)` and `LLDirectionsRequest(start:end: [LLPosition])`. For SDKs older than 3.1, see Atrius's 3.1 upgrade guide (legacy, ios.maps.locuslabs.com).

### MapLibre upgrade (4.2.3)

1. Remove the old Mapbox/MapLibre SPM dependency (5.12.2) completely.
2. Add `https://github.com/maplibre/maplibre-gl-native-distribution` at **exact 6.25.0**.
3. In the target's Build Phases → Link Binary With Libraries, make sure only `MapLibre` is linked, not `Mapbox`. The headers used to be named Mapbox.

### Grab removal (4.2.1)

The change is backward compatible. These properties still compile but are **deprecated no-ops**, so delete them:

| Remove | Notes |
|---|---|
| `LLLocusLabs.setup().grabCustomerId = …` | Ignored |
| `LLLocusLabs.setup().grabStyleDictionary = …` | Ignored |
| `LLLocusLabs.setup().grabNavigationController = …` | Ignored |
| `LLConfiguration.shared().bottomBarGrabButtonLabel` | Ignored. Reads return the localized "Order Online". (The docs write `LLConfiguration.sharedConfiguration()`; in Swift it's `LLConfiguration.shared()`.) |

Also remove:
- `CursusLibrary.framework` and `CursusLibrary.bundle`, plus their search paths and any `pod 'CursusLibrary'` line.
- `#import <CursusLibrary/...>`, `GrabClientInterface.h` and `import CursusLibrary`, and any class conforming to the Grab client protocol.
- Grab-only Info.plist and entitlement entries: ATS exceptions, the Apple Pay merchant ID, and background modes added only for Grab.
- Frameworks linked only for Grab, such as `PassKit` and `MobileCoreServices`.

Then do a clean build.

How ordering works now:
- POIs with venue-data links of type `mobileordering` get an **Order Online** button. `LLPOI.mobileOrderingUrl` (4.2.3+) exposes the link.
- The search sheet gets a venue-level "Order Online" action.
- Analytics `actionType` is now `"mobileordering"`.
- No app configuration is needed. If a venue still has `grab` links, ask Atrius to update the venue data.

### iOS 15 minimum (4.2.8)

- 4.2.8 requires iOS 15.0. If the app still supports iOS 10–14, pin 4.2.7.
- The 4.2.8 podspec still declared `ios.deployment_target = '10.0'`; the 4.2.10 podspec declares `15.0`.

## Deprecated APIs and their replacements

| Deprecated | Use instead |
|---|---|
| `LLImmigrationLaneGlobal` (`"global"`) | `LLImmigrationLaneGlobalEntry` (`"globalEntry"`) |
| `LLSecurityCategorySecurityLane` / `LLSecurityCategoryImmigrationLane` | `LLQueueTypeSecurityLane` / `LLQueueTypeImmigrationLane` |
| `LLSecurityCategory` / `LLSecurityType` (aliases) | `LLQueueType` / `LLQueueSubtype` |
| `venue.securityCategories` | `venue.queueTypes` |
| `LLQueueType.categoryId` / `.types` | `typeId` / `subtypes` |
| `LLQueueSubtype.typeId` | `subtypeId` |
| `setSecurityTypeIds(_:forSecurityCategoryId:)` (request and preferences) | `setQueueSubtypeIds(_:forQueueTypeId:)` |
| `securityRoutingOptions` | `queueRoutingOptions` |
| `getSecurityTypeIds(forSecurityCategoryId:)` | `getQueueSubtypeIds(forTypeId:)` |
| `mapView.showSecurityTypeSelectionUI` | `mapView.showQueueSelectionUI` |
| `mapView.sessionId` | Always `nil`. Don't use it. |
| `mapView.desaturationGreyscale` | No effect since 3.0 |
| `mapView(_:markerAnchorForPOI:)` | Not called since 3.0 |
| `LLMap.center` | `LLMap.centerPosition` |
| `LLMap.getOrdinalForFloorId(_:)` | `LLVenue.getOrdinalForFloorId(_:)` |
| `LLMarker.floorId` and `LLLatLng` marker positions | `LLMarker.position = LLPosition` |
| `LLCircle(center:radius:)`, `LLCircle.center` | `LLCircle()` + `.position` |
| `LLOverlay(map:)` | `init()`, then set `.map` last |
| `LLPosition(floor:latLng:)` | `LLPosition(floorId:latLng:)` |
| `LLPosition.isAfterSecurity` | `LLPOI.isAfterSecurity` |
| `LLPosition.sectionId` | — |
| `LLSearchResult.gate` / `.terminal` | `nearbyLandmark` |
| `LLVenueInfo.airportCode` | `venueCode` |
| `venue.listBuildings()`, `loadBuilding(_:)`, `loadBuildingSync(_:)`, `building.listFloors()`, `loadFloor(_:)`, `floor.loadMap()` | `venue.buildings`, `building.floors` |
| `venue.timeEstimate(from:to:)` (delegate version) | `timeEstimate(from:to:completion:)` or `timeEstimate(_:completion:)` |
| `LLVenueDatabase.getInstallId(_:)`, `LLLocusLabs.idfa` | `LLLocusLabs.setup().installId`, analytics user properties |
| `LLPositionManager.positioningEnabled` | `LLMapView.positioningEnabled` |
| `LLPositioningSensorAlgorithmHybrid` | `External` or `Internal` |
| `LLMapViewPreferences` keys (`pointPOIsHideForRadiusGreaterThan`, `pointPOIsResize`) | Not used since 3.0 |
| Grab properties | Remove them (see above) |

## Release highlights

| Version | Date | Highlights for integrators |
|---|---|---|
| **4.2.10** | Dec 3, 2026 | `LLConfiguration.relativeStepDirections` (opt-in turn-based step wording, 16 new strings). Mobile provisioning profile renewed. |
| **4.2.9** | Nov 4, 2026 | World View on by default. `showHighContrastMap` removed. `LLPOIDatabase` always calls back, plus `resultHandler:` variants and `poiLoadFailed`. `LLMapView.hasBackStackItems` / `popBackStack`. `didDeviateFromRouteByDistance` / `mapViewDidArriveAtDestination` and `offRouteDistanceThresholdInMeters`. `rerouteHysteresis`. Unknown-floor positions ignored; accuracy ring capped at 30 m for all sources. "Arrived" and "<1 min" route summary wording. Dates and times follow `LLConfiguration.language`. Default theme typo fixed (`globalPrimaryButtonHover`). |
| **4.2.8** | Oct 1, 2026 | iOS 15 minimum; iOS 27 and Xcode 27 support (UIScene). `LLWaypoint.queueTypeId`/`poiId`, `LLPOI.availableQueueSubtypeIds(queueTypeId:)` and `LLVenue.queueTypes` for picking lanes. Dark World View. Current-location guidance starts at the first real instruction. |
| 4.2.7 | Sep 10, 2026 | `LLMapView.showMultipointDirections(_:error:)` with `LLMultipointDirectionsErrorCode`. Fixes: crash when dismissing the map mid-load, saved lane preferences dropped, concurrent-routing crashes. Dynamic POI names (KVO on `LLPOI.name`). |
| 4.2.6 | Aug 6, 2026 | World View (`worldViewEnabled`, `worldViewHighContrastEnabled`, `worldViewClampPan`, `worldViewMaxPanMilesOverride`, `worldViewMinZoomOverride`). External position smoothing and 2 Hz rate limit. Improved route line. |
| 4.2.5 | Jul 15, 2026 | Fix for the navigation button being unresponsive. |
| 4.2.4 | Jul 1, 2026 | Search and autocomplete improvements. `LLImmigrationLaneGlobalEntry` = `"globalEntry"`; `LLImmigrationLaneGlobal` deprecated. |
| 4.2.3 | Jun 3, 2026 | **MapLibre 6.25.0.** `LLPOI.mobileOrderingUrl`. Deep-link fix for a `nil` start. Theme crash fix. |
| 4.2.2 | May 1, 2026 | KVO notifications now delivered on the main thread. Grab stubs restored as no-ops. Missing lane constants added. |
| 4.2.1 | Apr 13, 2026 | **Grab removed** and replaced by Order Online. Somali and Amharic. No toast on embedded maps. |
| 4.2.0 | Mar 31, 2026 | **WCAG 2.2 AA**. Thai map labels. High-contrast map. |
| 4.1.0 | Jun 10, 2025 | Background map-update notification (see the note below). Stability and accessibility fixes. |
| 4.0.8 | Jan 24, 2025 | **SPM support.** |
| 4.0.0 | 2023–2024 | Multi-point routing. |
| 3.3.x | 2022–2023 | MapLibre replaced Mapbox (3.3.0). VoiceOver (3.3.11). `hideMapControls`/`hideDirectionsSummaryControls` (3.3.8). Deep link from current location (3.3.12). |

About the 4.1.0 background-update notification: the release note mentions an `NSNotification` posted when a map is updated in the background. In 4.2.10 its name is only declared in internal headers, so there's no public constant. Don't rely on it without confirming with Atrius. Use `mapView(_:venueUpdated:)` for in-map reloads.

## Pitfalls

- **Keeping Mapbox or MapLibre 5.x after upgrading.** You get link errors or crashes.
- **Upgrading to 4.2.8 with an iOS 14 deployment target.** It fails at build or run time. Use 4.2.7.
- **Still calling `showHighContrastMap`.** It was removed in 4.2.9 and won't compile.
