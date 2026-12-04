# Venue data, headless mode, map updates and map packs

This file covers listing venues, reading buildings, floors and POIs, using the SDK without a map (headless), how map downloads and updates work, version checks, and bundling map packs for offline first launch.

Sources:
- https://docs.atrius.com/docs/map-poi-data
- https://docs.atrius.com/docs/getting-venue-data
- https://docs.atrius.com/docs/available-venues
- https://docs.atrius.com/docs/buildings-floors
- https://docs.atrius.com/docs/pois
- https://docs.atrius.com/docs/headless-mode-1
- https://docs.atrius.com/docs/sdk-map-update-process
- https://docs.atrius.com/docs/shipping-a-map-with-your-app
- https://docs.atrius.com/docs/faq-3
- SDK 4.2.10 source: `LLVenueDatabase.h/.m`, `LLVenue.h`, `LLVenueInfo.h`, `LLBuilding.h`, `LLFloor.h`, `LLPOIDatabase.h`, `LLMapPack.h/.m`, `LLMapPackFinder.h/.m`

Everything here works in both modes. With a map, use the `LLVenue` from `loadVenueAndMap`. In headless mode, use the one from `venueDatabase(_:venueLoaded:)`.

## List available venues

```swift
// Delegate style (as in the docs)
venueDatabase.listVenues()

func venueDatabase(_ venueDatabase: LLVenueDatabase!, venueList: [Any]!) {
    for case let info as LLVenueInfo in venueList {
        print(info.name ?? "", info.venueId ?? "", info.venueCode ?? "", info.locale ?? "")
    }
}
func venueDatabase(_ venueDatabase: LLVenueDatabase!, venueListFailed reason: String!) {
    print("listVenues failed:", reason ?? "")
}
```

```swift
// Completion style (main queue)
venueDatabase.listVenues { venues, error in
    for info in venues ?? [] { print(info.venueId ?? "") }
}
// async (from a @MainActor context): let venues = try await venueDatabase.listVenues()
// Filter by locale (localized maps, e.g. "fr"): listVenues(forLocale:) / listVenues(forLocale:completion:)
```

`LLVenueInfo` properties:
- `venueId`
- `name`
- `venueCode` (for example the airport code; `airportCode` is deprecated)
- `locale`
- `hasDynamicPOIs`
- `hasDynamicSecurityWaitTimePOIs`
- `positioningSupported`

The docs derive an "airport code" as the first 3 characters of `venueId`. Prefer `venueCode`.

`listVenues` can be called on any `LLVenueDatabase`, with or without a map, once `accountId` is set.

## Buildings and floors

`venue.buildings` is available synchronously once the venue has loaded.

```swift
func listBuildingsAndFloors(_ venue: LLVenue) {
    for building in venue.buildings ?? [] {
        print("Building:", building.name ?? "", building.buildingId ?? "", "default floor:", building.defaultFloorId ?? "")
        for floor in building.floors ?? [] {
            print("  Floor:", floor.name ?? "", floor.floorId ?? "", "ordinal:", floor.ordinal ?? 0)
        }
    }
}
```

| Type | Members |
|---|---|
| `LLVenue` (subclass of `LLLocation`) | `venueId`, `name`, `airportCode`, `defaultBuildingId`, `buildings: [LLBuilding]!`, `position`, `version`, `assetVersion`, `positioningSupported`, `hasDynamicPOIs`, `hasDynamicSecurityWaitTimePOIs`, `queueTypes`, `searchSuggestions`, `getOrdinalForFloorId(_:)`, `isLatLng(inVenue:) -> NSNumber!`, `search()`, `poiDatabase()`, `navigate…`, `timeEstimate…`, `clearPosition()` |
| `LLBuilding` (subclass of `LLLocation`) | `buildingId`, `name`, `floors: [LLFloor]!`, `defaultFloorId`, `getFloorId(forOrdinal:)`, `getFloorId(forCLFloor:)` |
| `LLFloor` (subclass of `LLLocation`) | `floorId`, `name`, `ordinal: NSNumber!` (vertical level, the same across buildings), `floor: NSNumber!`, `buildingId`, `venueId` |
| `LLLocation` (base) | `identifier`, `name`, `details`, `address`, `website`, `hours`, `phone`, `category`, `keywords`, `access`, `attributes` |

Deprecated (don't use): `venue.listBuildings()`, `venue.loadBuilding(_:)`, `venue.loadBuildingSync(_:)`, `building.listFloors()`, `building.loadFloor(_:)`, `floor.loadMap()`.

Use floor IDs for:
- `mapView.levelSelected(_:)`
- `LLPosition(floorId:latLng:)`
- proximity searches
- external positioning

## POIs

```swift
// All POIs of the venue
venue.poiDatabase().loadAllPois { pois in                 // main queue
    for poi in pois as? [LLPOI] ?? [] {
        print(poi.poiId ?? "", poi.name ?? "", poi.category ?? "", poi.position.floorId ?? "")
    }
}

// Selected POIs (order not guaranteed; unknown ids skipped)
venue.poiDatabase().loadPois(["870", "1025"]) { pois in /* ... */ }

// One POI
venue.poiDatabase().loadPOI("870") { poi in /* LLPOI? */ }
```

- `poiDatabase()` is a **method** (Objective-C: `self.venue.poiDatabase`).
- For a full list of `LLPOI` properties, see `points-of-interest.md`.
- To build a list of categories, collect `Set(pois.map(\.category))`.
- **Threading (4.2.9+):** the header documents that completions, result handlers and delegate methods are called on the main queue.
- **Failures (4.2.9+).** Every load calls its completion exactly once, including when the POI data fails to load (for example offline with nothing cached). The existing blocks get `nil` or an empty array. To tell a failure apart from an empty result, use the result-handler variants, which pass an `Error?`. A failed load isn't cached, so the next call loads again:

```swift
venue.poiDatabase().loadAllPois { pois, error in          // main queue
    if let error { self.showError(error.localizedDescription); return }   // or retry
    self.handle(pois ?? [])
}
venue.poiDatabase().loadPois(["870", "1025"]) { (pois: [LLPOI]?, error: Error?) in /* ... */ }
venue.poiDatabase().loadPOI("870") { (poi: LLPOI?, error: Error?) in
    // error == nil && poi == nil means the data loaded but no POI has that id
}
```

  The delegate-based `loadPOI(_:)` reports failures via `poiDatabase(_:poiLoadFailed:error:)`.
- **On 4.2.8 and earlier** a failed load never called its completion and there was no error delegate method; apps added their own timeouts. Remove them when upgrading. A POI load after the venue was deallocated no longer crashes.

## Headless mode (no map)

Use the SDK for data, search and routing without showing a map.

```swift
import Foundation
import LocusLabsSDK

@MainActor
final class VenueDataService: NSObject, LLVenueDatabaseDelegate {
    private let venueDatabase: LLVenueDatabase = LLVenueDatabase()   // headless; keep a strong reference
    private(set) var venue: LLVenue?
    var onVenue: ((LLVenue) -> Void)?

    override init() {
        super.init()
        venueDatabase.delegate = self                      // weak: this object must stay alive
    }

    func load(venueId: String) {                           // requires LLLocusLabs.setup().accountId
        venueDatabase.loadVenue(venueId)                   // lowercase id, e.g. "lax" (demo)
    }

    nonisolated func venueDatabase(_ venueDatabase: LLVenueDatabase!, venueLoaded venue: LLVenue!) {
        MainActor.assumeIsolated {                          // the SDK calls delegates on the main queue
            self.venue = venue
            self.onVenue?(venue)
        }
    }

    nonisolated func venueDatabase(_ venueDatabase: LLVenueDatabase!, venueLoadCompleted venueId: String!) {
        // download finished (100%)
    }

    nonisolated func venueDatabase(_ venueDatabase: LLVenueDatabase!, venueLoadFailed venueId: String!,
                                   code errorCode: LLDownloaderError, message: String!) {
        print("Headless load failed:", message ?? "")
    }
}
```

Then use the venue:
- `venue.search()`
- `venue.poiDatabase()`
- `venue.navigate(_:completion:)`
- `venue.buildings`
- `LLPositionManager(venues: [venue])`

Headless rules:
- Create the database with `LLVenueDatabase()`, which is the same as the Objective-C `[LLVenueDatabase venueDatabase]`. Load with `loadVenue(_:)`. **Never** use `loadVenueAndMap` on a headless database, and **never** use `loadVenue` on a database created with `mapView:`.
- `venueDatabase(_:venueLoaded:)` gives you the `LLVenue`. It is the signal to use.
- Don't run more than **4 concurrent** `loadVenue` calls. More can fail (header note).
- Nothing else retains a headless `LLVenueDatabase`, so keep it in a property.
- The `nonisolated` and `MainActor.assumeIsolated` pattern above is needed only if your class is `@MainActor` (Swift 6 / default-MainActor projects). In a plain `NSObject` class, implement the methods normally.

## Map update process

- The SDK ships **no** map data. The first load downloads the venue (about 1–5 MB) and caches it.
- **Later loads** show the cached map immediately and check for updates in the background.
  - New data downloads in the background and is used on the next load.
  - The user is also offered a reload prompt. If they accept, the map reloads in place: `mapViewReady` fires again, followed by `mapView(_:venueUpdated:)`.
  - Outdated caches are purged.
- To check the map version, tap the Atrius logo or type `about:` in the search bar. This needs `presentingController`. "Local Ver" equal to "Server Ver" means you have the latest map.
- To force an update while testing, load the venue online, wait 10–20 s, quit, and reload.

Programmatic control (`LLVenueDatabase`):

| Method / property | Purpose |
|---|---|
| `downloadConstraint: LLVenueDownloadConstraint` | `.downloadViaWifiOrPhone` (default), `.downloadOnlyViaWifi` or `.disallowDownloading` |
| `getLatestAssetVersion(_ venueId:, block: (String?, String?) -> Void)` | `(version, errorMessage)` from the server |
| `isVenueAvailable(onDevice:forVersion:block:)` | Is that version (or any version if `nil`) cached? |
| `isVenue(onPhone:block:)` | Is any version cached? |
| `downloadLatestVenue(_:)` | Download the latest in the background. Reports through the `venueLoad…` delegate methods. |

## Shipping a map with the app (map packs)

Map packs let the map load offline on first launch. Afterwards the SDK keeps the map updated automatically.

1. **Ask Atrius (help@atrius.com) for a map pack.** Map packs are typically 5–10 MB per venue.
2. **Add the file to the main bundle** (Copy Bundle Resources). The file name must match `^ios-<accountId>-<timestamp>.tar.gz`, where `<timestamp>` uses only digits, `T`, `-` and `:`. The docs say the date and time separators must all be dashes, so keep the name exactly as Atrius supplied it.
3. **Install the pack before loading the venue:**

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    // accountId must be set first: the map pack filename pattern includes it
    mapView = LLMapView(frame: view.bounds)
    mapView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
    mapView.delegate = self
    view.addSubview(mapView)
    venueDatabase = LLVenueDatabase(mapView: mapView)
    venueDatabase.delegate = self

    LLMapPack.mapPackInstall { [weak self] didInstall, error in      // @Sendable completion
        MainActor.assumeIsolated {
            if let error { print("Map pack install failed:", error) }
            else { print(didInstall ? "Map pack installed" : "No newer map pack to install") }
            // Load either way; the SDK will update from the network later
            self?.venueDatabase.loadVenueAndMap("lax") { venue, _, _, _ in self?.venue = venue }
        }
    }
}
```

- `didInstall == false` with `error == nil` means one of two things: the bundled pack is not newer than the installed data, **or no map pack was found** (wrong file name or account). Don't assume a pack exists.
- Advanced API:
  - `LLMapPack.mapPackNewestAvailable()`, `LLMapPack(newestAvailableWithDirectory:)` and `LLMapPack(path:)`, with `version()`, `installedVersion()`, `needsInstall()` and `install(completionBlock:)`.
  - `LLMapPackFinder(directory:)`, with `mapPackPaths()`, `newestMapPackPath()` and `LLMapPackFinder.mapPackFilenamePattern()`.
  - `async` forms: `try await LLMapPack.mapPackInstall()` and `try await pack.install()`.

## Caching helpers

- `LLConfiguration.shared().clearCache()` clears the SDK's cached images.
- To speed up first display, preload by creating a small hidden map once (see `displaying-the-map.md`).

## Pitfalls

- **`listVenues` and the `venueList` delegate in a class that doesn't conform to `LLVenueDatabaseDelegate`.** The callback is never called.
- **Older docs' Buildings & Floors Swift sample called `listVenues()`** instead of loading the venue. `buildings` is only available on a loaded `LLVenue`.
- **Venue IDs are case-sensitive and lowercase.**
- **Localized maps have their own venue IDs** (for example `jfkfr`). See `localization.md`.
- **Releasing a headless `LLVenueDatabase` or its delegate mid-load.** You never get a callback.
- **Map pack names with other separators, or a pack for a different `accountId`.** The pack isn't found, and the install silently reports `(false, nil)`.
