# Displaying the map (fullscreen, embedded, SwiftUI)

This file covers showing an `LLMapView` fullscreen or embedded, in UIKit or SwiftUI, together with its lifecycle, delegate callbacks, dark mode and back-button handling.

Sources:
- https://docs.atrius.com/docs/displaying-a-map-1
- https://docs.atrius.com/docs/fullscreen-map-1
- https://docs.atrius.com/docs/embedded-map-1
- https://docs.atrius.com/docs/dark-mode
- https://docs.atrius.com/docs/faq-3 (preloading)
- SDK 4.2.10 source: `LLMapView.h/.m`, `LLMapViewDelegate.h`, `LLVenueDatabase.h/.m`, `LL5VenueDatabase.m`

## How it works

| Object | Role | Ownership |
|---|---|---|
| `LLLocusLabs.setup()` | Singleton. Set `accountId` first. | Global |
| `LLMapView` (`UIView`) | Renders the map and all built-in UI: search bar, actions, POI sheet, directions, level selector, blue dot. | Your view hierarchy |
| `LLVenueDatabase` | Loads venues. Create it with `LLVenueDatabase(mapView:)` for a map, or `LLVenueDatabase()` for headless use. | You keep a strong reference. After `loadVenueAndMap`, the map view also retains it. It holds the map view weakly. |
| `LLVenue` | Model returned by the load (search, POIs, routing, buildings) | Keep a reference if you need it |
| `LLMap` (`mapView.map`) | Camera and floor state, and the attachment point for overlays | Owned by the map view |

### Load sequence (4.2.10 source)

1. You call `loadVenueAndMap(venueId, block:)`. The map view immediately shows **its own full-screen loading overlay**: themed background, a 69-frame animation, a "Loading map…" toast and a Cancel button (which calls `mapViewDidClickBack`). You do not provide a loading view. The overlay is part of `LLMapView`, so the map view must be in a visible view hierarchy first; a hidden or off-screen map (and headless `LLVenueDatabase()`) shows no loading UI.
2. Delegate `venueDatabase(_:venueLoadStarted:)` fires, then `venueLoadStatus(…percentage:)` fires repeatedly as the download progresses. `venueLoadCompleted` fires at 100%.
3. The map view gets its venue (`mapView.venue`), creates its position manager if `positioningEnabled` is on (which can trigger the location permission prompt), and renders the default floor.
4. Your `block(venue, map, floor, marker)` runs on the main queue.
   - `floor` is always `nil`.
   - `marker` is non-nil only if you used `loadVenueAndMap(_:initialSearch:iconUrl:block:)` and the search found a POI.
5. `mapViewReady(_:)` fires right after the block. From then on, map APIs can be used.
6. On failure, the block is **not** called. Only `venueDatabase(_:venueLoadFailed:code:message:)` fires, and **the SDK does not hide the loading overlay** (it is cleared only on success in 4.2.10). The user is left looking at "Loading map…" and Cancel, so your delegate must show an error and close the screen or offer a retry.
7. Later, if a newer map was downloaded in the background and the user accepts the reload prompt, the map view reloads. When that happens, `mapViewReady(_:)` fires **again**, followed by `mapView(_:venueUpdated:)`.

## Fullscreen map (UIKit)

Use the `VenueMapViewController` from `SKILL.md`. It is the canonical pattern from the docs (sample "ShowFullscreenMap"). Key points:

- Create the map with `LLMapView(frame: view.bounds)` and `autoresizingMask = [.flexibleWidth, .flexibleHeight]`.
  - Alternatively, use `LLMapView(frame: .zero)` and Auto Layout to pin it to the edges. `LLMapView` adds its own priority-750 width/height constraints from the frame, and your required-priority constraints win.
- Set `delegate` before loading.
- `showTopSafeAreaOverlay`:
  - Default `true` draws a filler behind the status bar.
  - The docs set it to `false` for a fullscreen map in a plain view controller.
- Keep a property for the `LLVenueDatabase` (the docs use `var venueDatabase: LLVenueDatabase!`).
- Capture `self` weakly in the load block. The block is retained until the load completes.

### Delegate methods to implement for any map

| Swift signature | When | Notes |
|---|---|---|
| `func mapViewReady(_ mapView: LLMapView!)` | Map fully loaded and interactive | Start programmatic actions here. Can be called again after a venue reload. |
| `func presentingController(for mapView: LLMapView!, for context: LLMapViewPresentationContext) -> UIViewController!` | The SDK needs to present an alert, the `about:` dialog, a navigation disclaimer or similar | Return the hosting view controller. `context` is `.alert`, `.checkIn`, `.vouchers` or `.POI`. |
| `func mapViewDidClickBack(_ mapView: LLMapView!)` | The user tapped the SDK's back button, or Cancel while loading | The SDK has already stopped positioning (it dropped its position manager). Dismiss the map screen. |
| `func venueDatabase(_ venueDatabase: LLVenueDatabase!, venueLoadFailed venueId: String!, code errorCode: LLDownloaderError, message: String!)` | Load failed (network, bad account or venue) | `LLDownloaderError` constants: `ACCOUNT_NOT_FOUND`, `VENUE_NOT_FOUND`, `CORRUPTED_VENUE_DATA`, `UNABLE_TO_STORE_FILE_LOCALLY`, `FILE_NOT_DOWNLOADED_CORRECTEDLY` (spelled exactly like that), `DOWNLOAD_FAILURE`. In 4.2.10 the code is copied from the underlying `NSError`, so rely on `message`. |

Other optional `LLVenueDatabaseDelegate` callbacks:
- `venueDatabase(_:venueLoadStarted:)`
- `venueDatabase(_:venueLoadStatus:percentage:)`, where `percentage` is `Int32`
- `venueDatabase(_:venueLoadCompleted:)`
- `venueDatabase(_:venueLoaded:)` (headless only)
- `venueDatabase(_:venueList:)` and `venueDatabase(_:venueListFailed:)`

Other `LLMapViewDelegate` methods are covered in `map-interactivity.md`, `points-of-interest.md`, `markers-and-icons.md` and `custom-actions-and-deep-linking.md`.

Objective-C selectors for the core four:
- `mapViewReady:`
- `presentingControllerForMapView:forContext:`
- `mapViewDidClickBack:`
- `venueDatabase:venueLoadFailed:code:message:`

### Back button

`showBackButton` defaults to `true`, which shows a back arrow beside the search bar.
- **Inside a `UINavigationController`, or when the map is the root view:** set `mapView.showBackButton = false` and use your own navigation. Removing the button also makes the search bar wider. In a single-screen app where the map is the root, there is nothing to go back to, so a visible back button does nothing useful: tapping it only stops positioning and calls `mapViewDidClickBack(_:)`.
- **Embedded map under your own back button (4.2.9+):** set `showBackButton = false` and drive your button with `mapView.hasBackStackItems` / `mapView.popBackStack()` (main thread only). Each `popBackStack()` does what the matching on-screen close/back control does: closes a maximized search (query kept), then the levels selector, POI card, security lane picker, directions view, and an active route (which reopens the directions view, so a second call ends the route); last, a populated search is cleared. `hasBackStackItems` is `false` before the map is ready, while it or a route is loading, and at the default state: that is your cue to dismiss the map. On iOS the directions input and the route summary share one screen, so leaving it takes one call where Android takes two. To stop an interactive swipe-back gesture from competing, disable it while `hasBackStackItems` is `true`.
- **If you keep the button:** implement `mapViewDidClickBack(_:)` and dismiss the map there. Positioning is already stopped at that point, so don't keep using the same map instance.

### Dark mode

```swift
mapView.darkMode = traitCollection.userInterfaceStyle == .dark   // switches to LLTheme.dark()
```

- `darkMode = true` **replaces the current theme** with `LLTheme.dark()`, and `false` replaces it with `LLTheme.default()`.
- If you use custom themes, call `mapView.setDarkMode(isDark, theme: myThemeForThatMode)` instead (see `theming-and-ui.md`).
- `traitCollectionDidChange(_:)` is the documented hook. On iOS 17+ it is deprecated, so with a deployment target of 17 or later use `registerForTraitChanges([UITraitUserInterfaceStyle.self]) { (vc: Self, _) in vc.mapView.darkMode = vc.traitCollection.userInterfaceStyle == .dark }`.
- World View follows `darkMode` too (4.2.8).

## Embedded map (UIKit)

An embedded map is a small preview inside another screen. Constrain the frame and hide UI you don't need. The documented values are below. Set `positioningEnabled = false` **before** loading if you never want the location prompt for this map.

```swift
import UIKit
import LocusLabsSDK

final class EmbeddedMapViewController: UIViewController, LLMapViewDelegate, LLVenueDatabaseDelegate {

    private var mapView: LLMapView!
    private var venueDatabase: LLVenueDatabase!
    private var venue: LLVenue?

    override func viewDidLoad() {
        super.viewDidLoad()

        mapView = LLMapView(frame: CGRect(x: 0, y: 100, width: view.bounds.width, height: 220))
        mapView.autoresizingMask = .flexibleWidth
        mapView.delegate = self
        mapView.showTopSafeAreaOverlay = false
        view.addSubview(mapView)

        // Hide UI that an embedded preview doesn't need
        mapView.bottomBarHidden = true
        mapView.showBackButton = false
        mapView.positioningEnabled = false     // no blue dot / no location prompt for this preview

        venueDatabase = LLVenueDatabase(mapView: mapView)   // NOT LLVenueDatabase(): that is headless-only
        venueDatabase.delegate = self
        venueDatabase.loadVenueAndMap("lax") { [weak self] venue, _, _, _ in   // "lax" = demo venue
            self?.venue = venue
        }
    }

    func mapViewReady(_ mapView: LLMapView!) { }

    func presentingController(for mapView: LLMapView!, for context: LLMapViewPresentationContext) -> UIViewController! {
        self
    }
}
```

UI flags useful for embedding (all on `LLMapView`):

| Property | Default | Effect |
|---|---|---|
| `bottomBarHidden` | `false` | Hides the bottom bar (search bar and actions). |
| `showBackButton` | `true` | Shows or hides the back button. |
| `hideMapControls` | `false` | Hides the map controls (added in 3.3.8 for embedded maps). In the 4.2.10 source it starts the bottom search/results drawer hidden. |
| `hideDirectionsSummaryControls` | `false` | Hides the directions summary and navigation controls. **Set to `true` when showing a route in a small embedded map.** Set to `false` (with a larger map) to keep the full directions UI. |
| `showQueueSelectionUI` | `true` | Shows or hides the security/immigration lane picker when a route passes a checkpoint. When `false`, saved `LLUserPreferences` are used, and **General** if none are saved. |
| `recommendedPlacesHidden` | `false` | Hides the custom-action/recommended-places buttons. |
| `compassEnabled` | `true` | Shows the compass when the map isn't facing north. |
| `structureLabelsEnabled` | `true` | Shows building/terminal labels when zoomed out. |
| `showTopSafeAreaOverlay` | `true` | Filler behind the top safe area. |
| `showNavButton` | `true` | Shows the directions (navigate) button in the bottom bar. Undocumented, public header. |
| `positioningEnabled` | `true` | Blue dot and positioning (see `user-location-and-positioning.md`). |
| `startInFollowMeMode` | `true` | Centres on the user the first time they're located. |

Since 4.2.1, the "new map available" toast is no longer shown on embedded maps.

## SwiftUI

> Not in the official docs. Derived from SDK 4.2.10 source.

### Why `UIViewControllerRepresentable`

Facts from the source:
1. `LLMapView` is a plain `UIView` subclass. It has no SwiftUI API.
2. The SDK presents alerts, disclaimers and the `about:` dialog through `presentingController(for:for:)`, which must return a `UIViewController`.
3. `LLMapView.setFrame` installs its own priority-750 width/height constraints. Hosting it inside a view controller with an autoresizing mask (the documented pattern) avoids fighting SwiftUI's sizing.
4. Everything is torn down in `LLMapView.dealloc` (renderer, position manager, UI). The release notes for 4.2.7 fixed a crash when the map was dismissed mid-load, so you can safely create and destroy maps.

So wrap a view controller that owns the map and is its delegate. You don't need a `Coordinator`.

### Full wrapper

```swift
import SwiftUI
import UIKit
import LocusLabsSDK

/// Lets SwiftUI code drive the map after it's ready. Holds the map weakly.
@MainActor
final class WayfinderMapProxy: ObservableObject {
    @Published fileprivate(set) var isReady = false
    fileprivate(set) weak var mapView: LLMapView?
    fileprivate(set) var venue: LLVenue?

    func showPOI(_ poiId: String) { mapView?.showPoi(byPoiId: poiId) }
    func search(_ term: String) { mapView?.smartSearch(term) }
    func directions(from start: LLPosition?, to end: LLPosition?) {
        mapView?.openNavigationView(withStart: start, andEnd: end)
    }
}

/// SwiftUI view. Created once per identity; use `.id(venueId)` to switch venues.
struct WayfinderMap: UIViewControllerRepresentable {
    let venueId: String                 // lowercase, e.g. "lax" (demo)
    var proxy: WayfinderMapProxy? = nil
    var showBackButton = false          // usually false inside SwiftUI navigation
    var onBack: (() -> Void)? = nil
    @Environment(\.colorScheme) private var colorScheme

    func makeUIViewController(context: Context) -> WayfinderMapController {
        let controller = WayfinderMapController(venueId: venueId, proxy: proxy)
        controller.onBack = onBack
        controller.initialShowBackButton = showBackButton
        return controller
    }

    func updateUIViewController(_ controller: WayfinderMapController, context: Context) {
        controller.onBack = onBack
        controller.applyDarkMode(colorScheme == .dark)   // cheap: only acts on change
        // Do NOT create maps or call loadVenueAndMap here: this runs on every SwiftUI update.
    }
}

final class WayfinderMapController: UIViewController, LLMapViewDelegate, LLVenueDatabaseDelegate {
    private let venueId: String
    private weak var proxy: WayfinderMapProxy?
    var onBack: (() -> Void)?
    var initialShowBackButton = false

    private var mapView: LLMapView!
    private var venueDatabase: LLVenueDatabase!

    init(venueId: String, proxy: WayfinderMapProxy?) {
        self.venueId = venueId
        self.proxy = proxy
        super.init(nibName: nil, bundle: nil)
    }
    required init?(coder: NSCoder) { fatalError("init(coder:) is not supported") }

    override func viewDidLoad() {
        super.viewDidLoad()
        // Requires LLLocusLabs.setup().accountId to have been set (e.g. in App.init).
        mapView = LLMapView(frame: view.bounds)
        mapView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        mapView.delegate = self
        mapView.showBackButton = initialShowBackButton
        mapView.showTopSafeAreaOverlay = false
        mapView.darkMode = traitCollection.userInterfaceStyle == .dark
        view.addSubview(mapView)

        venueDatabase = LLVenueDatabase(mapView: mapView)
        venueDatabase.delegate = self
        venueDatabase.loadVenueAndMap(venueId) { [weak self] venue, _, _, _ in
            self?.proxy?.venue = venue
        }
    }

    func applyDarkMode(_ dark: Bool) {
        guard let mapView, mapView.darkMode != dark else { return }
        mapView.darkMode = dark      // or mapView.setDarkMode(dark, theme: customTheme)
    }

    // MARK: LLMapViewDelegate
    func mapViewReady(_ mapView: LLMapView!) {
        // May be called again after an in-app map update; the proxy is idempotent.
        proxy?.mapView = mapView
        proxy?.isReady = true
    }

    func mapViewDidClickBack(_ mapView: LLMapView!) {
        onBack?()
    }

    func presentingController(for mapView: LLMapView!, for context: LLMapViewPresentationContext) -> UIViewController! {
        self
    }

    // MARK: LLVenueDatabaseDelegate
    func venueDatabase(_ venueDatabase: LLVenueDatabase!, venueLoadFailed venueId: String!,
                       code errorCode: LLDownloaderError, message: String!) {
        // The SDK's "Loading map…" overlay stays up after a failure: show an error and leave.
        print("Wayfinder: venue \(venueId ?? "") failed: \(message ?? "")")
        let alert = UIAlertController(title: "Map unavailable",
                                      message: "The map could not be loaded. Check your connection and try again.",
                                      preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "OK", style: .default) { [weak self] _ in self?.onBack?() })
        present(alert, animated: true)
    }
}
```

App and screen usage:

```swift
import SwiftUI
import LocusLabsSDK

@main
struct MyApp: App {
    init() {
        LLLocusLabs.setup().accountId = "<ACCOUNT_ID>"   // demo/test only: "A11F4Y6SZRXH4X"
    }
    var body: some Scene {
        WindowGroup { VenueScreen() }
    }
}

struct VenueScreen: View {
    @StateObject private var proxy = WayfinderMapProxy()
    @State private var venueId = "lax"          // demo venue
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        // onBack runs on the SDK's back/Cancel button AND on the OK of the load-failed alert. For a pushed or
        // presented screen, dismiss() closes it. As the root view (as here) there is nothing to close, so
        // show your own error state instead of relying on dismiss().
        WayfinderMap(venueId: venueId, proxy: proxy, onBack: { dismiss() })
            .id(venueId)                         // new venue => new map instance
            .ignoresSafeArea()
            .overlay(alignment: .bottomTrailing) {
                if proxy.isReady {
                    Button("Starbucks") { proxy.showPOI("870") }   // demo LAX POI
                        .padding()
                }
            }
    }
}
```

Embedded in SwiftUI: wrap the `EmbeddedMapViewController` above in the same way, then give it a size:

```swift
struct EmbeddedMap: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> EmbeddedMapViewController { EmbeddedMapViewController() }
    func updateUIViewController(_ vc: EmbeddedMapViewController, context: Context) { }
}
// In a SwiftUI body:  EmbeddedMap().frame(height: 220)
```

When it's inside a SwiftUI layout, change the controller to use `LLMapView(frame: view.bounds)` with `autoresizingMask = [.flexibleWidth, .flexibleHeight]`, so the SwiftUI frame decides the size.

### SwiftUI rules

- **Set `accountId` once in `App.init()`** or the app delegate, before any `WayfinderMap` is created.
- **Create the map only in `makeUIViewController`.**
  - `updateUIViewController` runs on every state change. Use it only for cheap property syncs such as `darkMode`.
  - Never reload the venue there.
- **SwiftUI identity controls the map's lifetime.**
  - Keep `WayfinderMap` at a stable position in the view tree.
  - Conditional branches (`if`/`switch`) or `.id(...)` changes destroy and recreate the controller. That means a full venue reload: it's fast after the first download because the map is cached, but the camera and UI state are lost.
  - Use `.id(venueId)` on purpose when switching venues.
- **Don't keep `LLMapView` in `@State` or in a strong `@Published` property.** Expose it weakly (as the proxy does), so dismissing the view deallocates the map and stops positioning.
- **Programmatic actions** (show a POI, search, directions, markers) go through the proxy. Only use them once `isReady` is true, which mirrors `mapViewReady`.
- **Safe area:**
  - Use `.ignoresSafeArea()` for a fullscreen map.
  - Leave `showTopSafeAreaOverlay = true` if the map sits under a translucent status bar and you want the SDK's filler.
- **Navigation:**
  - In a `NavigationStack`, hide the SDK back button (`showBackButton = false`) and use SwiftUI's own navigation.
  - If you show the SDK back button, call `dismiss()` or pop from `onBack`.
- **Sheets and fullScreenCover:** presenting the map modally works. Because the controller is in the window hierarchy, `presentingController` can present SDK alerts on top of it.
- **Devices and orientation:** the SDK supports iPhone only, in portrait. iPad isn't supported. Lock the app (or this screen) to portrait.

## Preloading a map (FAQ)

To speed up the first display, create a tiny, invisible map, load the venue, then remove it once `mapViewReady(_:)` fires.
- The venue stays cached on disk, so the visible map loads faster.
- Do it after `accountId` is set, and keep a strong reference until it's ready.

## Pitfalls

- **`LLVenueDatabase()` with `loadVenueAndMap`** isn't supported and logs an error. Always use `LLVenueDatabase(mapView:)` for maps. Older docs' Swift embedded-map sample gets this wrong.
- **Map calls in `viewDidLoad`** (for example `showPoi`) run before `mapViewReady` and are ignored. Exception: `navigate(fromStart:end:)` and `showMultipointDirections` queue internally until the map is ready.
- **Forgetting `presentingController`** means no alerts and no `about:` diagnostics.
- **Inferred optionals.** `let mv = LLMapView(frame: f)` gives `LLMapView?` because the initializer is `init!`. Annotate the type or use `LLMapView!` properties.
- **Swift 6 language mode without default MainActor isolation.** Delegate conformances on a `UIViewController` are errors ("crosses into main actor-isolated code"). Declare them as `@preconcurrency LLMapViewDelegate, @preconcurrency LLVenueDatabaseDelegate`. In Swift 5 mode the annotation only produces a "has no effect" warning, so leave it out there.
- **Several simultaneous `LLMapView`s** each load the venue and run their own position manager. Prefer one live map at a time.
- **Theme changes after `mapViewReady`** may not be fully reflected (header note). Set `theme` and `darkMode` before loading.
