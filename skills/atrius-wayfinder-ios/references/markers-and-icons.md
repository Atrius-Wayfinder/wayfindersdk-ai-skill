# Markers, shapes and POI icons

This file covers adding your own markers, circles and lines to the map, detecting marker taps, removing overlays, and hiding or replacing the built-in POI icons.

Sources:
- https://docs.atrius.com/docs/map-markers-poi-icons
- https://docs.atrius.com/docs/general-searches-1 (circles)
- SDK 4.2.10 source: `LLOverlay.h/.m`, `LLMarker.h/.m`, `LLCircle.h/.m`, `LLPolyline.h`, `LLPolycurve.h`, `LLPath.h`, `LLCurvedPath.h`, `LLMapViewDelegate.h`, `LLMapboxRenderer(+Overlays).m`

Add overlays in or after `mapViewReady(_:)`, on the main thread.

## How overlays work

All overlays inherit from `LLOverlay`, which has `identifier: String!` and `weak var map: LLMap!`.

1. Create the overlay with `init()`. In Swift, that's `LLMarker()`.
2. Set its properties.
3. **Set `overlay.map = mapView.map` last.** That adds it to the map.
4. **Set `overlay.map = nil` to remove it.**

More details:
- Changing a property while the overlay is on the map re-creates it with the new values.
- The map retains overlays that are on it. Keep your own references only so you can remove or update them later.
- Every overlay is tied to a floor through its `floorId`, and is drawn only when that floor is shown.

## Markers (`LLMarker`)

```swift
var customMarkers = [LLMarker]()

func mapViewReady(_ mapView: LLMapView!) {
    addMarker()
}

func addMarker() {
    venue?.poiDatabase().loadPois(["870"]) { [weak self] pois in       // demo LAX Starbucks
        guard let self, let poi = (pois as? [LLPOI])?.first(where: { $0.poiId == "870" }) else { return }
        let marker = LLMarker()
        marker.position = poi.position                 // LLPosition (with floorId)
        marker.iconUrl = "starbucks"                   // image name; see "Marker images" below
        marker.userData = poi                          // anything; returned on tap
        marker.map = self.mapView.map                  // set map LAST
        self.customMarkers.append(marker)
    }
}

func removeMarker() {
    guard !customMarkers.isEmpty else { return }
    customMarkers.removeFirst().map = nil
}
```

| `LLMarker` property | Type | Notes |
|---|---|---|
| `position` | `Any!` | **Use an `LLPosition`.** A bare `LLLatLng` plus the deprecated `floorId` still works but is legacy. |
| `iconUrl` | `String!` | Required. The marker isn't shown without it. |
| `userData` | `Any!` | Your payload. If it's an `LLSearchResult`/`LLPOI` and you don't handle the tap, the SDK opens that POI. |
| `anchor` | `LLPoint!` | Point within the icon (in icon units, from the top-left) placed at the position. The default is the center. Use `LLPoint(x:y:)`. |
| `opacity` | `NSNumber!` | Default 1. |
| `minScale`, `maxScale` | `NSNumber!` | Scale bounds with zoom. |

### Marker images

- `iconUrl` accepts an image name (asset catalog or bundled file, via `UIImage(named:)`, then the SDK bundle) or an absolute file path.
- The special values `"images/pin-plane-takeoff.svg"` and `"images/pin-plane-landing.svg"` use built-in pins.
- An absolute path such as `Bundle.main.path(forResource: "starbucks", ofType: "png")` works, as in the docs.
- How the 4.2.10 renderer resolves `iconUrl`: the two built-in pin values map to sprites. Anything else is loaded with `UIImage(named:)`, then from the SDK bundle as `images/<name>.png`.
- **If neither lookup finds an image, the marker is still added, with no image and no log message.** Setting `marker.map` (or `marker.map != nil`) doesn't prove the icon rendered.
- Prefer the built-in pins or an image bundled with the app. Before assigning, check that `UIImage(named: iconUrl)` returns non-nil, or for a file path, that the file exists (`FileManager.default.fileExists(atPath:)`). Then look at the map to confirm the icon shows.
- Icon guidance from the docs:
  - PNG on a transparent background.
  - A base size around 30–50 pt.
  - Include @2x and @3x variants.

### Marker taps

```swift
func mapView(_ mapView: LLMapView!, didTap marker: LLMarker!) -> Bool {
    if let poi = marker.userData as? LLPOI {
        print("Marker tapped for POI", poi.poiId ?? "")
    }
    return false        // false: let the SDK handle it (opens the POI); true: you handled it
}
```

## Circles (`LLCircle`)

Circles work well as result dots or highlight areas.

```swift
@discardableResult
func addDot(at position: LLPosition, radius: Double = 10, color: UIColor = .red) -> LLCircle {
    let circle = LLCircle()
    circle.position = position          // LLPosition with floorId
    circle.radius = NSNumber(value: radius)   // metres; must be >= 1 to be drawn
    circle.fillColor = color            // nil = transparent fill
    circle.strokeColor = .white         // nil = black
    circle.strokeWidth = 1
    circle.map = mapView.map            // set map LAST
    return circle
}
```

| `LLCircle` property | Type | Notes |
|---|---|---|
| `position` | `LLPosition!` | Required. Don't use the deprecated `center` or `LLCircle(center:radius:)`. |
| `radius` | `NSNumber!` | Required, in metres. Its integer value must be greater than 0. |
| `fillColor` | `UIColor!` | Its alpha is used as the fill opacity. The default is transparent. |
| `strokeColor`, `strokeWidth` | `UIColor!`, `CGFloat` | |

## Lines (`LLPolyline`, `LLPolycurve`)

These are public in the headers but not covered by the docs.

```swift
func drawLine(on floorId: String, through points: [LLLatLng]) -> LLPolyline {
    let path = LLPath()
    points.forEach { path.add($0) }
    let line = LLPolyline()
    line.floorId = floorId
    line.path = path
    line.strokeColor = .systemBlue
    line.strokeWidth = 4
    line.map = mapView.map
    return line
}
```

| Type | Members |
|---|---|
| `LLPolyline` | `floorId` (required), `path: LLPath!` (required), `strokeWidth`, `strokeColor` |
| `LLPath` | `add(_ latLng: LLLatLng!)`, `points() -> [Any]!` |
| `LLPolycurve` | `floorId`, `curvedPath: LLCurvedPath!`, `strokeWidth`, `strokeColor` |
| `LLCurvedPath` | `curves: [[LLLatLng]]!`, `addCurve(_:)`. Each curve is a cubic Bézier: `[origin, control1, control2, destination]`. |

To draw a navigation route, prefer `mapView.navigate(fromStart:end:)` or `showMultipointDirections` (`directions.md`).

## Hide or replace built-in POI icons

Implement `mapView(_:markerIconUrlFor:)`. Return an image location to replace a POI's icon, or `nil` to keep the default. Return a fully transparent image to hide the icon, for example under your own marker.

```swift
func mapView(_ mapView: LLMapView!, markerIconUrlFor poi: LLPOI!) -> String! {
    if poi.poiId == "869" {                                     // demo LAX: Sunset News near Gate 61
        return Bundle.main.path(forResource: "newspaper_icon", ofType: "png")
    }
    return nil
}
```

Values accepted in 4.2.10:
- an absolute file path,
- a `file:` URL,
- or an `http(s)` URL. Remote images are downloaded asynchronously, and the category icon is shown until the download finishes.

The Objective-C selector is `mapView:markerIconUrlForPOI:`.

## Pitfalls

- **Setting `map` before the other properties.** It works, because changes re-create the overlay, but it causes extra work and flicker. Set `map` last.
- **A marker with no `iconUrl`.** The marker isn't added.
- **An `iconUrl` that can't be resolved.** The marker is added without a visible image, and nothing is logged. Check the image resolves before assigning it.
- **A `floorId` that isn't in the venue.** The overlay is ignored, and the SDK logs "Cannot find ordinal…".
- **Expecting an overlay on another floor to be visible.** Overlays only appear on their own floor. Call `levelSelected` to switch.
- **Adding markers again every time `mapViewReady` fires.** It can fire again after a venue reload. Track what you've added.
- **Older docs' Swift marker sample had `/ Add a custom marker`**, a syntax error (one slash). Use `//`.
- **`mapView.map` vs `mapView.map()`.** `map` is a property: `circle.map = mapView.map`. Older docs wrote `mapView?.map()`.
