# Points of interest (POIs)

This file covers showing a POI programmatically, adding extra buttons to the POI sheet, the `LLPOI` properties (hours, queue times, ordering URL, dynamic names), finding POI IDs, and user POIs.

Sources:
- https://docs.atrius.com/docs/points-of-interest
- https://docs.atrius.com/docs/showing-a-poi-1
- https://docs.atrius.com/docs/adding-an-extra-button
- https://docs.atrius.com/docs/pois
- https://docs.atrius.com/docs/grab-migration-guide (mobile ordering)
- SDK 4.2.10 source: `LLPOI.h`, `LLSearchResult.h`, `LLIconButton.h`, `LLMapView.h/.m`, `LLOperatingHours.h`

## Show a POI

```swift
func mapViewReady(_ mapView: LLMapView!) {
    mapView.showPoi(byPoiId: "870")     // demo: Starbucks near Gate 60 at LAX
}
```

| Swift | Objective-C | Behaviour |
|---|---|---|
| `mapView.showPoi(byPoiId: String!)` | `showPoiByPoiId:` | Loads the POI asynchronously, switches floor if needed, zooms to it and opens the POI sheet. **It does nothing** if the ID doesn't exist. |
| `mapView.show(_ poi: LLPOI!)` | `showPoi:` | Same, for an `LLPOI` you've already loaded. |
| `mapView.cancelUserSearch()` | `cancelUserSearch` | Clears the current POI or search selection. |

POI IDs are strings and specific to each venue. You can find them:
- by implementing `mapView(_:didTapPOI:)` and logging the ID,
- through search results (`LLSearchResult.poiId`, see `search.md`),
- with `poiDatabase().loadAllPois` (`venue-data-and-headless.md`),
- from the Atrius VMS dashboard,
- or by asking Atrius support.

## Extra buttons on the POI sheet

Implement `mapView(_:additionalViewsForPOI:)` and return `LLIconButton` objects. Returning `[]` or `nil` is valid for POIs where you don't want buttons. **No more than 3 buttons** are formally supported.

```swift
func mapView(_ mapView: LLMapView!, additionalViewsForPOI poiId: String!) -> [Any]! {
    guard poiId == "870" else { return [] }            // demo LAX POI

    let icon = UIImage(named: "custom_icon_1") ?? UIImage(systemName: "star")!
    let button = LLIconButton(icon: icon, label: "Custom1") { [weak self] in
        self?.customPoiButtonTapped(poiId: poiId)
    }
    return [button]
}

private func customPoiButtonTapped(poiId: String) {
    print("Custom POI button tapped for", poiId)
}
```

`LLIconButton` (subclass of `NSObject`, **not** `UIButton`):

| Initializer (Swift) | Notes |
|---|---|
| `LLIconButton(icon: UIImage, label: String, action: @escaping () -> Void)` | `icon` must be non-nil. |
| `LLIconButton(icon: UIImage, label: String, analyticsLabel: String?, analyticsValue: String?, action: @escaping () -> Void)` | If `analyticsLabel` is non-nil, an analytics event is recorded when the button is tapped. |

- The header also allows returning plain `UIView`s, but `LLIconButton` is preferred because the SDK styles and lays it out.
- The docs page shows `LLIconButton.topIconButton(withPadding:image:andLabel:)` and `addTarget(_:action:for:)`. **Those don't exist in 4.2.10. Don't use them.** The official Swift sample repo uses the initializer above.

Objective-C:

```objectivec
LLIconButton *button = [[LLIconButton alloc] initWithIcon:[UIImage imageNamed:@"custom_icon_1"]
                                                    label:@"Custom1"
                                                   action:^{ NSLog(@"tapped"); }];
```

## `LLPOI` properties

`LLPOI` inherits from `LLSearchResult`, which conforms to the `LLPOIData` protocol. All properties are read-only unless noted.

| Property | Type | Notes |
|---|---|---|
| `poiId` | `String!` | |
| `name` | `String!` | Can be KVO-observed. With Dynamic POIs (4.2.7+), it updates in near real time. |
| `position` | `LLPosition!` | `latLng` plus `floorId` (and `buildingId`, `venueId`). |
| `nearbyLandmark` | `String!` | Use this instead of the deprecated `gate` and `terminal`. |
| `category` | `String!` | For example `eat.coffee`, `gate`. |
| `poiDescription`, `hasDescription` | `String!`, `Bool` | Localized description. |
| `phone`, `url`, `urlDisplay` | `String!` | |
| `mobileOrderingUrl` | `String!` | Set when the venue data has a `mobileordering` link (4.2.3+). The SDK shows "Order Online" automatically. |
| `tags`, `displayTags` | `[String]!` | |
| `image`, `imageUrl`, `additionalImages`, `additionalImageUrls`, `logo`, `logoUrl` | | |
| `hours` | `String!` | Display string. |
| `detailedOperatingHours`, `hasOperatingHours` | `[Any]!` (7 arrays of `LLOperatingHours`), `Bool` | One array per weekday. |
| `radius` | `NSNumber!` | Useful for `mapRadius` (for example terminal POIs). |
| `isAfterSecurity` | `NSNumber!` | Airports: before or after security. |
| `noDirections` | `NSNumber!` | `nil` means it can be routed to. `true` means no directions. |
| `queueTime`, `isQueueTimeDynamic`, `isTemporarilyClosed` | `UInt`, `Bool`, `Bool` | Security checkpoints. `queueTime` in minutes. Can be `NSNotFound`. |
| `openClosedSensorStatus` | `LLSensorStatus` | `LLSensorStatusOPEN` / `LLSensorStatusCLOSED` / `LLSensorStatusUNAVAILABLE` (sensor venues only). |
| `externalIds`, `additionalAttributes`, `displayProperties` | | Raw extras. |
| `userLabel` | `String!` (settable) | Label shown for user POIs (see below). |
| `availableQueueSubtypeIds(queueTypeId:)` | method → `[String]!` | Security lanes at a checkpoint (4.2.8). See `directions.md`. |

`LLOperatingHours` has these properties:
- `day`
- `startHour`, `startMinute`, `endHour`, `endMinute` (`Int`)
- `startIsAm`, `endIsAm`
- `startTime`, `endTime`
- `hours`
- `isOpen24Hours`

## Loading POIs by ID

```swift
venue?.poiDatabase().loadPOI("870") { poi in              // completion on main queue; poi may be nil
    guard let poi else { return }
    print(poi.name ?? "", poi.position.floorId ?? "")
}

venue?.poiDatabase().loadPois(["1025", "870", "566"]) { pois in
    // Order is NOT guaranteed; unknown IDs are skipped.
    for poi in pois as? [LLPOI] ?? [] { print(poi.poiId!, poi.name ?? "") }
}
```

- `loadPOI(_:completion:)` also has a Swift `async` form: `let poi = await venue.poiDatabase().loadPOI("870")`.
- `LLPOIDatabase` also has a delegate-based `loadPOI(_:)`. Its result arrives via `LLPOIDatabaseDelegate.poiDatabase(_:poiLoaded:)`. From 4.2.9 a failed load is reported via `poiDatabase(_:poiLoadFailed:error:)`.
- Since 4.2.9 these completions are always called (with `nil` / an empty array on failure; in 4.2.8 they were never called on failure), and `loadPOI(_:resultHandler:)`, `loadPois(_:resultHandler:)` and `loadAllPois(resultHandler:)` also pass the `Error?`. See `venue-data-and-headless.md`.

## User POIs

`mapView.addUserPOI(_ poi: LLPOI!, userLabel: String!)` and `mapView.removeUserPOI(_:)` are public but undocumented. They tag a POI with a user label (`LLPOI.userLabel`). Use them only if the user specifically needs them.

## Pitfalls

- **Calling `showPoi` before `mapViewReady`.** It's ignored or flaky. Call it in or after `mapViewReady`.
- **POI ID comparisons.** IDs are `String`s, so compare `poi.poiId == "870"`, not an `Int`.
- **Assuming `loadPois` returns results in request order.** It doesn't. Re-order them by ID yourself.
- **Returning a `UIButton` wired with `addTarget` from `additionalViewsForPOI`.** Use `LLIconButton(icon:label:action:)`.
- **Strong `self` in `LLIconButton` actions.** The SDK keeps the button while the POI sheet is visible, so capture `self` weakly.
- **Grab-specific POI code.** The Grab integration was removed in 4.2.1. Ordering comes from `mobileOrderingUrl` and venue data.
