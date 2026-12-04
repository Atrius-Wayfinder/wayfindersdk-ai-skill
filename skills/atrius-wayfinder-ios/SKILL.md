---
name: atrius-wayfinder-ios
description: Integrates the Atrius Wayfinder iOS SDK 4.2.10 (formerly LocusLabs; Objective-C framework `LocusLabsSDK`, classes prefixed `LL`, e.g. `LLMapView`, `LLVenueDatabase`, `LLLocusLabs`) into iOS apps in Swift, SwiftUI or UIKit — indoor airport/venue maps, wayfinding and turn-by-turn directions, POI display and search, blue-dot user location, external/indoor positioning, headless venue/POI data, map packs, theming, dark mode and World View. Use this whenever code imports LocusLabsSDK, mentions Atrius Wayfinder, LocusLabs, LLMapView or any `LL*` class, or the user asks to add an indoor/airport map, wayfinding or venue directions to an iOS app. It gives verified Swift API spellings, setup order, threading and lifecycle rules, so you never invent APIs.
---

# Atrius Wayfinder iOS SDK 4.2.10

The Atrius Wayfinder iOS SDK (formerly LocusLabs) renders indoor venue maps, usually airports. It has built-in UI for search, POI details, multi-stop directions with accessible routes and security-lane selection, and the user's position (the "blue dot"). It also has a headless data API for venues, buildings, floors, POIs, search and routing.

- **Module:** `LocusLabsSDK`. Swift: `import LocusLabsSDK`. Objective-C: `#import <LocusLabsSDK/LocusLabsSDK.h>`.
- **Language:** the SDK is Objective-C, so Swift sees most types as implicitly unwrapped (`LLVenue!`, `[Any]!`). There are no Swift-only types, no SwiftUI views and no Combine publishers. A SwiftUI wrapper is described below.
- **Target version:** 4.2.10 (released Dec 3, 2026). Everything in this skill was checked against the 4.2.10 public headers.
- **API reference:** https://docs.locuslabs.com/ios/v4.2.10/index.html

## Requirements

| Item | Requirement |
|---|---|
| iOS deployment target | **15.0 or later** (4.2.8 raised it from 10.0). For apps that must support iOS 10–14, use SDK **4.2.7**. |
| Xcode | **16 or later** (tested with Xcode 27 / iOS 27 SDK). |
| App lifecycle | UIScene lifecycle (required by the iOS 27 SDK). The SDK works in scene-based apps. |
| Map renderer | **MapLibre 6.25.0, exact version** (`https://github.com/maplibre/maplibre-gl-native-distribution`, product `MapLibre`). The app has to add it. The SDK package doesn't bring it in. |
| Devices | **iPhone only, portrait only.** iPad is not supported. |
| Network | Needed for the first venue download. After that, maps are cached. You can bundle map packs for offline first launch. |
| Hardware | Bluetooth for beacon positioning. Wi-Fi/cellular for Apple indoor positioning and map updates. |

## Critical rules

1. **Never invent APIs.** Use only the classes, methods, properties, delegate methods, constants and notification names in this skill and its `references/`. If something isn't here, check `references/api-index.md`, then the API reference link. If you still can't find it, tell the user it doesn't exist. The following do **not** exist: `LLLocusMapsViewController`, a SwiftUI `Map` view, `async` map-view APIs, `LLMapView.load(...)`, `LLVenue.pois`, or any `onArrival`/off-route callback.
2. **Account ID and venue ID come from the user.** Ask for both. `A11F4Y6SZRXH4X` with venue `lax` is the public **demo/test account from the docs**. Use it only as a clearly labelled placeholder. Venue IDs are **lowercase** and case-sensitive (`"lax"`, not `"LAX"`). POI IDs used in examples (`"870"`, `"1025"`, `"566"`) exist only in the demo LAX venue.
3. **Set `LLLocusLabs.setup().accountId` before any other SDK call**, ideally once at app launch. When the SDK needs the account and it isn't set, it throws `NSInternalInconsistencyException` ("You must set LLLocusLabs.setup.accountId…").
4. **Install with SPM.** Add two packages: the SDK (`https://github.com/Atrius-Wayfinder/wayfinder-ios-sdk`, product `LocusLabsSDK`, version `4.2.10`) and MapLibre **exactly 6.25.0**. CocoaPods (`pod 'LocusLabs-iOS-SDK', '4.2.10'`) is deprecated. If you do use it, MapLibre must still be added via SPM. Never add the old Mapbox package alongside MapLibre.
5. **Info.plist must contain** `NSLocationWhenInUseUsageDescription` (any user-facing text). `MGLMapboxMetricsEnabledSettingShownInApp`, which older docs list, is no longer needed. If you set `locationAuthorizationPermissionToRequest = .always`, also add `NSLocationAlwaysAndWhenInUseUsageDescription`.
6. **Respect the load order:**
   1. Set `accountId`.
   2. Create `LLMapView(frame:)`.
   3. Set `mapView.delegate`.
   4. Add the map view as a subview.
   5. Create `LLVenueDatabase(mapView:)`.
   6. Set the venue database delegate.
   7. Call `loadVenueAndMap(_:block:)`.
   8. Make all map calls (show POI, search, directions, markers, camera) **in or after `mapViewReady(_:)`**.
7. **Choose one loading mode per database:**
   - With a map: create the database with `LLVenueDatabase(mapView:)` and load with `loadVenueAndMap`.
   - Headless: create it with `LLVenueDatabase()` and load with `loadVenue`.

   Mixing them logs an error and isn't supported.
8. **Do UI work on the main thread.** `LLMapView`, `LLMap`, overlays and themes are UIKit-bound. Completion blocks and delegate callbacks are delivered on the main queue in 4.2.10. For completion blocks (`loadAllPois`, `loadPois`, `loadPOI`, `navigate`, `search(_:completion:)`) this is an implementation detail of the SDK's internal promises, not a documented contract: hop to main defensively, or comment that you rely on 4.2.10 behaviour. Position notifications may be posted from any thread.
9. **Hold strong references.** Every SDK `delegate` is `weak`. Keep strong references to `LLVenueDatabase` (required in headless mode), `LLSearch`, `LLPositionManager` and any `LLMarker`/`LLCircle` you plan to remove later.
10. **Implement `presentingController(for:for:)`** and return a `UIViewController`. Without it, SDK alerts, disclaimers and the `about:` diagnostics dialog can't be shown.
11. **Grab ordering was removed in 4.2.1.** Don't use `grabCustomerId`, `grabStyleDictionary`, `grabNavigationController` or `bottomBarGrabButtonLabel`. They are deprecated no-ops. Ordering is now driven by venue data ("Order Online" for POIs with `mobileordering` links). Read `LLPOI.mobileOrderingUrl` if you need it.
12. **Don't use develop-branch or unreleased APIs.** Only what's in the 4.2.10 headers exists. `LLLocusLabs.showHighContrastMap` was **removed in 4.2.9**; use `mapView.worldViewHighContrastEnabled`.
13. **Copy delegate signatures exactly.** All delegate methods are `@objc optional`. A misspelled method compiles silently and is never called.
14. **Behaviour changed in 4.2.9–4.2.10** (details in `references/migration-and-versions.md`): World View is on by default; reroutes use hysteresis (`rerouteHysteresis`); positions with a floor ID that isn't in the venue are ignored; the accuracy ring is capped at 30 m; ETA and operating-hours text follow `LLConfiguration.language`, not the device locale; route summary shows "Arrived" / "<1 min".

## Integration workflow (follow in order)

1. **Check the deployment target.** It must be iOS 15.0 or later. If the app must support iOS 14 or lower, stop and offer SDK 4.2.7.
2. **Add the packages.** In Xcode, use File → Add Package Dependencies:
   - `https://github.com/Atrius-Wayfinder/wayfinder-ios-sdk`, version 4.2.10. Link product `LocusLabsSDK` to the app target.
   - `https://github.com/maplibre/maplibre-gl-native-distribution`, **Exact Version 6.25.0**. Link product `MapLibre`.

   Details and other options (CocoaPods, manual XCFramework): `references/installation.md`.
3. **Edit Info.plist.** Add the keys from rule 5.
4. **Get the account ID and venue ID** from the user (see rule 2).
5. **Configure the account once at launch.** Put this in `App.init`, `application(_:didFinishLaunchingWithOptions:)` or the first scene setup:
   ```swift
   LLLocusLabs.setup().accountId = "<ACCOUNT_ID>"   // demo/test only: "A11F4Y6SZRXH4X"
   ```
6. **Show the map.** UIKit: use the controller below. SwiftUI: wrap that controller (see "SwiftUI" below).
7. **Verify.**
   - Build and run on a device or simulator. The venue should render, and `mapViewReady(_:)` should fire.
   - Type `about:` in the map's search bar to see the SDK version and the local and server map versions. This needs `presentingController`.
   - **Loading UI is built in.** While the venue loads, `LLMapView` shows its own full-screen "Loading map…" overlay (animation and a Cancel button that calls `mapViewDidClickBack`). Don't add a second spinner. The map view must already be in a visible view hierarchy when you call `loadVenueAndMap`; a hidden or off-screen map shows nothing.
   - **A failed load leaves that overlay up.** `venueDatabase(_:venueLoadFailed:code:message:)` is the only signal and the SDK does not dismiss anything. Show an error and close or retry from it (the sample below does), and log the message. Test it once with the network off and an uncached venue.
   - Optional, ask the app owner: with iOS 14+ reduced-accuracy location, set `positioningEnabled = false` (`references/user-location-and-positioning.md`); background analytics upload needs the Background Modes capability and `BGTaskSchedulerPermittedIdentifiers` (`references/analytics.md`).

### Minimal fullscreen map (UIKit, Swift)

```swift
import UIKit
import LocusLabsSDK

final class VenueMapViewController: UIViewController, LLMapViewDelegate, LLVenueDatabaseDelegate {

    private let venueId: String
    private var mapView: LLMapView!
    private var venueDatabase: LLVenueDatabase!
    private(set) var venue: LLVenue?

    init(venueId: String) {               // lowercase, e.g. "lax" (demo)
        self.venueId = venueId
        super.init(nibName: nil, bundle: nil)
    }
    required init?(coder: NSCoder) { fatalError("init(coder:) is not supported") }

    override func viewDidLoad() {
        super.viewDidLoad()
        // LLLocusLabs.setup().accountId must already be set (e.g. at app launch).

        mapView = LLMapView(frame: view.bounds)
        mapView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        mapView.delegate = self
        view.addSubview(mapView)
        mapView.showTopSafeAreaOverlay = false
        // mapView.showBackButton = false   // if this is the root screen (nothing to pop or dismiss)
        mapView.darkMode = traitCollection.userInterfaceStyle == .dark

        venueDatabase = LLVenueDatabase(mapView: mapView)
        venueDatabase.delegate = self
        venueDatabase.loadVenueAndMap(venueId) { [weak self] venue, _, _, _ in
            self?.venue = venue          // called once, right before mapViewReady(_:)
        }
    }

    override func traitCollectionDidChange(_ previousTraitCollection: UITraitCollection?) {
        super.traitCollectionDidChange(previousTraitCollection)
        mapView?.darkMode = traitCollection.userInterfaceStyle == .dark
    }

    // MARK: LLVenueDatabaseDelegate
    func venueDatabase(_ venueDatabase: LLVenueDatabase!, venueLoadFailed venueId: String!,
                       code errorCode: LLDownloaderError, message: String!) {
        // The SDK only reports the failure. Its "Loading map…" overlay stays up until you act, so show an error and leave.
        print("Venue \(venueId ?? "") failed to load: \(message ?? "")")
        let alert = UIAlertController(title: "Map unavailable",
                                      message: "The map could not be loaded. Check your connection and try again.",
                                      preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "OK", style: .default) { [weak self] _ in self?.closeMap() })
        present(alert, animated: true)
    }

    // MARK: LLMapViewDelegate
    func mapViewReady(_ mapView: LLMapView!) {
        // Safe to call map APIs from here on (showPoi, search, directions, markers, camera).
        // May be called again if the user accepts a newer map version, so keep it idempotent.
    }

    func mapViewDidClickBack(_ mapView: LLMapView!) {
        // The SDK back/cancel button was tapped (also the Cancel on the loading overlay). Positioning is already stopped.
        closeMap()
    }

    private func closeMap() {
        if let nav = navigationController, nav.viewControllers.first !== self {
            nav.popViewController(animated: true)
        } else {
            dismiss(animated: true)
        }
    }

    func presentingController(for mapView: LLMapView!, for context: LLMapViewPresentationContext) -> UIViewController! {
        return self
    }
}
```

## SwiftUI

> Not in the official docs. Derived from the SDK 4.2.10 source.

Wrap the UIKit controller above in a `UIViewControllerRepresentable`. Don't use `UIViewRepresentable` around a bare `LLMapView`. The SDK needs a `UIViewController` for its alerts (`presentingController`), and `LLMapView` manages its own size constraints from its frame.

```swift
import SwiftUI
import LocusLabsSDK

struct VenueMapView: UIViewControllerRepresentable {
    let venueId: String
    func makeUIViewController(context: Context) -> VenueMapViewController {
        VenueMapViewController(venueId: venueId)      // created once per view identity
    }
    func updateUIViewController(_ vc: VenueMapViewController, context: Context) {
        // Never create a map or reload the venue here. SwiftUI calls this on every re-render.
    }
}

// Usage:
// VenueMapView(venueId: "lax").ignoresSafeArea()
// To switch venues, force a new instance with .id(venueId).
```

Follow these rules:

- Set `accountId` in `App.init()`.
- Create the map only in `makeUIViewController`.
- Use `.id(venueId)` to switch venues. The old map is torn down when it deallocates.
- Feed `colorScheme` into `darkMode` from `updateUIViewController`.
- Expose the `LLMapView` to SwiftUI after `mapViewReady` through a weak proxy object.

The full wrapper, with a ready/actions proxy, dark mode, an embedded variant and back-button handling, is in `references/displaying-the-map.md`.

## Swift API cheat sheet (exact 4.2.10 spellings)

| Purpose | Swift |
|---|---|
| Configure | `LLLocusLabs.setup().accountId = "…"` ; `LLLocusLabs.version()` |
| Map view | `LLMapView(frame:)`, `.delegate`, `.venue`, `.map` |
| Load the venue with a map | `LLVenueDatabase(mapView:)` → `.loadVenueAndMap(_:block:)` or `.loadVenueAndMap(_:initialSearch:iconUrl:block:)` |
| Load the venue headless | `LLVenueDatabase()` → `.loadVenue(_:)` → `venueDatabase(_:venueLoaded:)` |
| List venues | `listVenues()` + delegate, `listVenues(completion:)`, `try await listVenues()` |
| Camera / floor | `mapView.mapCenter = LLLatLng(lat:lng:)`, `mapView.mapRadius = 40`, `mapView.levelSelected("<floorId>")`, `mapView.map.zoom(toExtentOfPositions:)` |
| Show a POI | `mapView.showPoi(byPoiId: "870")`, `mapView.show(poi)` |
| Search UI | `mapView.smartSearch("coffee")`, `mapView.cancelUserSearch()` |
| Search data | `venue.search()` → `search(_:completion:)`, `multiTermSearch(_:)`, `search(withTerms:)`, `proximitySearch(withTerms:floorId:lat:lng:)`, `autocomplete(_:)` |
| POI data | `venue.poiDatabase()` → `loadPOI(_:completion:)`, `loadPois(_:with:)`, `loadAllPois(_:)`; error-reporting variants `loadPOI(_:resultHandler:)`, `loadPois(_:resultHandler:)`, `loadAllPois(resultHandler:)` |
| Directions UI | `mapView.openNavigationView(withStart:andEnd:)`, `openNavigationView(withStart:andEnd:andCurrent:)`, `openNavigationView(with: [LLPosition])` |
| Draw a route without the UI | `mapView.navigate(fromStart:end:)`, `mapView.showMultipointDirections(_:error:)` |
| Route data | `LLDirectionsRequest(start:end:)` (single `LLPosition` or `[LLPosition]`) → `venue.navigate(_:completion:)` → `LLNavigationPath` (`waypoints`, `distance` in m, `eta` in min) |
| Positions | `LLPosition(floorId:latLng:)`, `LLLatLng(lat:lng:)` (both take `NSNumber`) |
| Blue dot | `mapView.positioningEnabled`, `LLPositionManager(venues:)` + `positionManager(_:positionChanged:)` |
| External positions | post `NOTIFICATION_POSITION_SENSOR_POSITION_CHANGED` with `["latLng", "floorId", "errorRadius", "heading"]` |
| Markers / shapes | `LLMarker()` / `LLCircle()`: configure them, then set `.map = mapView.map` last. Set `.map = nil` to remove. |
| Theme | `LLThemeBuilder(theme: LLTheme.default())` → `setProperty("colors.globalPrimary", value: UIColor…)` → `mapView.theme = builder.theme` |
| Dark mode | `mapView.darkMode = true`, or `mapView.setDarkMode(true, theme: customDarkTheme)` |
| Embedded UI | `bottomBarHidden`, `showBackButton`, `hasBackStackItems`, `popBackStack()`, `hideMapControls`, `hideDirectionsSummaryControls`, `showQueueSelectionUI`, `recommendedPlacesHidden` |
| World View | `worldViewEnabled` (**default `true`** since 4.2.9; set `false` to opt out, runtime changes apply), `worldViewHighContrastEnabled` |
| Navigation callbacks | `LLMapViewDelegate`: `mapView(_:didDeviateFromRouteByDistance:)`, `mapViewDidArriveAtDestination(_:)`; `LLConfiguration`: `offRouteDistanceThresholdInMeters` (default 10, max 15), `rerouteHysteresis` (default `true`), `relativeStepDirections` (default `false`) |
| Accessibility default | `LLUserPreferences.shared().preferWheelchairAccessibleNavigation = true` |
| UI language | `LLConfiguration.shared().language = "fr"` |
| Logging | `LLLogger.default().logLevel = .debug` |

## Task router

| Task | Read |
|---|---|
| Install via SPM, CocoaPods or manually; Info.plist keys; build settings; imports | `references/installation.md` |
| Fullscreen map, embedded map, **SwiftUI wrapper**, lifecycle, back button, dark mode, preloading | `references/displaying-the-map.md` |
| Pan, zoom, center, change floor, tap callbacks, zoom to positions | `references/map-interactivity.md` |
| Show a POI, extra POI buttons, POI properties, operating hours, user POIs | `references/points-of-interest.md` |
| Search: general, category, multi-term (AND/OR), proximity, autocomplete, auto-display | `references/search.md` |
| Directions UI, multi-stop, route data, ETA, wheelchair routes, security lanes, drawing a route | `references/directions.md` |
| Blue dot, permissions, disable or simulate location, tracking, external/indoor positioning | `references/user-location-and-positioning.md` |
| Venue list, buildings and floors, POI data, headless mode, map updates, bundled map packs | `references/venue-data-and-headless.md` |
| Custom actions, recommended searches, deep linking, App Clips, World View | `references/custom-actions-and-deep-linking.md` |
| Custom markers, circles, polylines, replacing POI icons | `references/markers-and-icons.md` |
| Themes, fonts, colors, all theme keys, dark mode, asset overrides | `references/theming-and-ui.md` |
| UI language, localized maps, RTL | `references/localization.md` |
| Wheelchair routing, VoiceOver, high-contrast maps, UI-test identifiers | `references/accessibility.md` |
| Analytics custom properties, background analytics upload | `references/analytics.md` |
| Atrius Locator (Navigator) SDK integration | `references/integrations.md` |
| Upgrading (4.0, MapLibre 6.25.0, Grab removal, iOS 15), release highlights | `references/migration-and-versions.md` |
| FAQ, troubleshooting, privacy, support | `references/troubleshooting-and-faq.md` |
| Look up any `LL*` symbol | `references/api-index.md` |

## Top gotchas

- **Missing `accountId`.** The SDK throws `NSInternalInconsistencyException` on first use. Set it at launch.
- **Uppercase venue ID.** `"LAX"` fails to load. Use `"lax"`.
- **Calling map APIs before `mapViewReady(_:)`.** The calls are silently ignored or misbehave.
- **`LLPOIDatabase` always calls back (4.2.9+).** A failed load calls the completion with `nil` or `[]`, so you can't tell it from an empty result. Use the `resultHandler:` variants (they pass an `Error`) or the delegate's `poiDatabase(_:poiLoadFailed:error:)`. All are on the main queue (`references/venue-data-and-headless.md`).
- **"No route" is not an error.** `venue.navigate` returns a path with `waypoints.count == 0` (0 m, 0 min) and `error == nil`. Check for it. Long ETAs are normal, because `eta` includes security queue time (`references/directions.md`).
- **The SDK back button does nothing in a single-screen app.** `showBackButton` defaults to `true`; tapping it only stops positioning and calls `mapViewDidClickBack(_:)`. When the map is the root screen and nothing can be popped or dismissed, set `mapView.showBackButton = false`. For a map embedded under your own back button, set it to `false` and drive yours with `mapView.hasBackStackItems` / `mapView.popBackStack()` (4.2.9+, main thread). When `hasBackStackItems` is `false` the map is at its default state: dismiss it.
- **`mapViewReady(_:)` can fire more than once.** It fires again after the user reloads a newer map version. Don't add duplicate markers or start duplicate flows. `mapView(_:venueUpdated:)` tells you about the reload.
- **`loadVenueAndMap`'s block isn't called on failure.** Only `venueDatabase(_:venueLoadFailed:code:message:)` is. **Known issue in 4.2.10:** `code` can carry the underlying error code instead of an `LLDownloaderError` value, so treat it as informational and log `message`; don't switch on it exhaustively. The block's `floor` argument is always `nil`, and `marker` is non-nil only when you passed `initialSearch:`.
- **Implicitly unwrapped initializers.** Initializers like `LLMapView(frame:)`, `LLVenueDatabase(mapView:)` and `LLPosition(floorId:latLng:)` import as `init!`. `let x = LLMapView(frame: f)` infers an *Optional*, so annotate the type (`let x: LLMapView = …`) or store it in a `LLMapView!` property.
- **The `search` and `poiDatabase` members are methods.** Write `venue.search()` and `venue.poiDatabase()`, not property syntax.
- **`venue.search()` returns the same `LLSearch` the map view uses internally.** Setting its `delegate` replaces the map's delegate. Prefer `search(_:completion:)`.
- **`LLIconButton` is an `NSObject`, not a `UIButton`.** Create it with `LLIconButton(icon:label:action:)`. Older docs that show `topIconButton(...)` or `addTarget` are wrong.
- **Custom themes are lost when dark mode is toggled.** `mapView.darkMode = true` replaces any custom theme with `LLTheme.dark()`. Use `setDarkMode(_:theme:)` to keep it. Set themes before `loadVenueAndMap` to avoid visual changes during loading; they can also be changed while the map is showing (e.g. in `traitCollectionDidChange`).
- **To disable location, set `positioningEnabled = false` before `loadVenueAndMap`.** The position manager, which triggers the permission prompt, is created during venue load, so setting it in the completion block is too late.
- **External positions are rate limited to 2 Hz.** Posting faster gains nothing. Heading changes under 3° are ignored. You must post `NOTIFICATION_SET_POSITIONING_SENSOR_ALGORITHM` with `External` after the venue loads.
- **Swift 6 language mode errors.** Without default MainActor isolation, a `UIViewController` adopting SDK delegates fails with "conformance … crosses into main actor-isolated code". Write `UIViewController, @preconcurrency LLMapViewDelegate, @preconcurrency LLVenueDatabaseDelegate`. Swift 5 mode, and Swift 6 with `Default Actor Isolation = MainActor`, compile as-is. The SDK calls delegates on the main thread.
- **Swift 6 concurrency warnings.** Some imported completion blocks are `@Sendable` (`navigate`, `search(_:completion:)`, `loadPOI(_:completion:)`, `listVenues(completion:)`, `LLMapPack.mapPackInstall`). Touching `@MainActor` state inside them warns. The SDK calls them on main, so wrap the body in `MainActor.assumeIsolated { … }` or use the `async` overloads from a `@MainActor` context.
- **MapLibre build or link errors.** Remove any old Mapbox or MapLibre 5.x package, re-add MapLibre at exactly 6.25.0, and make sure only `MapLibre` is linked. With CocoaPods, set `ENABLE_USER_SCRIPT_SANDBOXING = NO`.
- **`LLMapPack.mapPackInstall` reports `(false, nil)` both when nothing is bundled and when the bundled pack is up to date.** Bundled map packs must be named `ios-<accountId>-<timestamp>.tar.gz`.
- **Grab/Cursus compile errors in old projects.** Remove Grab entirely (see `references/migration-and-versions.md`).

## Support and links

- Docs: https://docs.atrius.com/docs/getting-started (iOS section). The LLM index is https://docs.atrius.com/llms.txt.
- API reference (4.2.10): https://docs.locuslabs.com/ios/v4.2.10/index.html
- Release notes: https://docs.atrius.com/docs/ios-release-notes
- Swift and Objective-C samples: https://github.com/Atrius-Wayfinder/Wayfinder-iOS-Samples-V4
- SPM package: https://github.com/Atrius-Wayfinder/wayfinder-ios-sdk
- Support: help@atrius.com, typically answered within 24h. Include a screenshot of the `about:` dialog for map issues.
