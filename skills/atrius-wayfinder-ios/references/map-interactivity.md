# Map interactivity

This file covers moving the camera (center, radius/zoom, heading, zoom to fit), changing floors, and reacting to taps, floor changes and mode changes.

Sources:
- https://docs.atrius.com/docs/map-interactivity-1
- https://docs.atrius.com/docs/faq-3
- SDK 4.2.10 source: `LLMapView.h/.m`, `LLMap.h`, `LLMapViewDelegate.h`

All calls in this file must run on the **main thread** and **after `mapViewReady(_:)`**.

## Camera

### Via `LLMapView` (documented)

```swift
func mapViewReady(_ mapView: LLMapView!) {
    // Terminal 6 at LAX (demo venue)
    mapView.mapCenter = LLLatLng(lat: 33.94111840659421, lng: -118.4020016035362)
    mapView.mapRadius = 40.0          // NSNumber; visible radius around the center
}
```

| Property / method | Type | Notes |
|---|---|---|
| `mapView.mapCenter` | `LLLatLng!` | Gets or sets the center. Takes a lat/lng only, so it doesn't change floor. |
| `mapView.mapRadius` | `NSNumber!` | Visible radius around the center. Smaller values zoom in. Swift numeric literals bridge to `NSNumber`. |
| `mapView.levelSelected(_ levelName: String!)` | method | Switches to a floor. Pass a **floorId** such as `"lax-terminal6-lounge"`. It also calls `mapView(_:floorChanged:)`. |

### Via `LLMap` (public header; the docs don't show these)

| Property / method | Type | Notes |
|---|---|---|
| `mapView.map.centerPosition` | `LLPosition!` | Center including the floor (preferred over the deprecated `center`). |
| `mapView.map.radius` | `NSNumber!` | Same as `mapRadius`. |
| `mapView.map.heading` | `NSNumber!` | Map rotation in degrees. |
| `mapView.map.floorId` | `String!` | The current floor. Setting it switches floor **without** calling `floorChanged`. Prefer `levelSelected`. |
| `mapView.map.venueId`, `mapView.map.buildingId` | `String!` (read-only) | |
| `mapView.map.zoom(toExtentOfPositions: [Any]!)` | method | Fits the camera to an array of `LLPosition`. |

Zoom to show several POIs:

```swift
func zoomToPOIs(_ poiIds: [String]) {
    venue?.poiDatabase().loadPois(poiIds) { [weak self] pois in
        let positions = (pois as? [LLPOI] ?? []).compactMap { $0.position }
        self?.mapView.map.zoom(toExtentOfPositions: positions)
    }
}
```

### Finding coordinates and floor IDs

- **Implement the tap callbacks below and log `position.latLng` and `position.floorId`.**
- Floor IDs come from `venue.buildings` → `building.floors` → `floor.floorId` (see `venue-data-and-headless.md`).
- To show a whole terminal: each terminal usually has a POI. Use its `position` for the center and its `radius` (`LLPOI.radius`) for the map radius (FAQ).

## Delegate callbacks

| Swift signature | Called when | Return value |
|---|---|---|
| `func mapView(_ mapView: LLMapView!, didTapAt position: LLPosition!)` | Tap on the map, not on a marker | — |
| `func mapView(_ mapView: LLMapView!, didTapAt latLng: LLLatLng!)` | Same tap, as a lat/lng only | — |
| `func mapView(_ mapView: LLMapView!, didTapPOI poiId: String!) -> Bool` | Tap on a POI | `true` = you handled it (the SDK won't open the POI sheet). `false` = default behaviour. |
| `func mapView(_ mapView: LLMapView!, didTap marker: LLMarker!) -> Bool` | Tap on one of your `LLMarker`s | `true` = handled. `false` = default (opens the POI if `userData` is a POI). |
| `func mapView(_ mapView: LLMapView!, floorChanged floorId: String!)` | Floor changed (UI or `levelSelected`) | — |
| `func mapView(_ mapView: LLMapView!, modeChanged mode: LLMapViewMode)` | Switch between normal and navigation mode | Compare with `LLMapViewModeNormal` / `LLMapViewModeNavigation` |
| `func mapView(_ mapView: LLMapView!, venueUpdated venue: LLVenue!)` | The map reloaded a newer venue version (after the user accepted the "new map" prompt) | Refresh any `LLVenue` you cached. `mapViewReady` also fires again. |

The two `didTapAt` overloads map to different Objective-C selectors (`mapView:didTapAtPosition:` and `mapView:didTapAtLatLng:`). Implement either or both.

```swift
func mapView(_ mapView: LLMapView!, didTapAt position: LLPosition!) {
    print("Tapped lat:\(position.latLng.lat!) lng:\(position.latLng.lng!) floor:\(position.floorId ?? "")")
}

func mapView(_ mapView: LLMapView!, didTapPOI poiId: String!) -> Bool {
    print("POI tapped:", poiId ?? "")
    return false            // let the SDK open the POI sheet
}

func mapView(_ mapView: LLMapView!, modeChanged mode: LLMapViewMode) {
    let navigating = (mode == LLMapViewModeNavigation)
    print("Navigation mode:", navigating)
}
```

## State flags (read-only)

| Property | Meaning |
|---|---|
| `mapView.isLoadingMap` | The map is loading. |
| `mapView.isLoadingDirections` | A route is loading. |
| `mapView.venue` | The loaded `LLVenue`, or `nil` before the load. |

## Follow-me and heading

| Setting | Where | Default |
|---|---|---|
| `mapView.startInFollowMeMode` | `LLMapView` | `true`: center on the user when first located. |
| `LLLocusLabs.setup().disableFollowMeMode` | global | `false`: disables follow-me for position updates (not the UI). |
| `LLLocusLabs.setup().useHeading` | global | `true`: use the Core Location heading. If `false`, heading is derived from movement. |
| `LLLocusLabs.setup().positionUpdatesDelay` | global | `1.9` seconds. Minimum time between accepted position updates in follow-me mode. |

## Pitfalls

- **Setting `mapCenter` before `mapViewReady`** has no effect because there is no map yet.
- **`mapCenter` doesn't change floor.** Call `levelSelected(floorId)` first, or set `map.centerPosition`.
- **`levelSelected` takes a floorId**, not an ordinal or display name.
- **`mapRadius` is an `NSNumber`.** In Objective-C write `@40.0`.
- **`didTapPOI` / `didTap marker` returning `true`** suppresses the SDK's POI sheet. Return `false` unless you show your own UI.
- **Delayed calls.** If you delay a call, use `DispatchQueue.main.asyncAfter` and capture `self` weakly.
