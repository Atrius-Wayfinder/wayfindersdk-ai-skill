# User location and positioning

This file covers the blue dot, location permissions, disabling or simulating location, tracking position updates, how indoor positioning works, and feeding external (third-party) location data into the SDK.

Sources:
- https://docs.atrius.com/docs/user-location
- https://docs.atrius.com/docs/disabling-location-services
- https://docs.atrius.com/docs/simulating-location
- https://docs.atrius.com/docs/tracking-location
- https://docs.atrius.com/docs/indoor-positioning
- https://docs.atrius.com/docs/location-services-overview
- https://docs.atrius.com/docs/external-location-data
- https://docs.atrius.com/docs/faq-3
- https://docs.atrius.com/docs/security-privacy-faq
- SDK 4.2.10 source: `LLMapView.m`, `LLPositionManager.h/.m`, `LLPositionManagerDelegate.h`, `LLConstants.h`, `LLLocusLabs.h/.m`

## How positioning works

| Technology | Notes |
|---|---|
| Apple Core Location / Apple indoor positioning | Used when the venue is configured for it. Floor-aware only where Apple has surveyed the venue. It needs Wi-Fi on and an internet connection. Accuracy is Apple's responsibility (ask Apple for a re-survey). |
| iBeacons | Venue beacons, detected via Core Location region ranging. Bluetooth must be on. |
| IndoorAtlas | Used for venues configured for it. |
| External / third-party | Your app supplies positions through notifications (see below). |

- **The venue's configuration** (`venue.positioningSupported`) decides which internal technology is used. If the venue has no positioning, the SDK doesn't prompt for location (since 3.1.0).
- **The map view runs its own `LLPositionManager`.** It's created during venue load if `mapView.positioningEnabled == true`, which is the default.
- **The permission request** is made through Core Location when that manager is created. The kind of request is set by `LLLocusLabs.setup().locationAuthorizationPermissionToRequest`: `.whenInUse` (default) or `.always`.
- **The blue dot appears** once a position is fixed. With `startInFollowMeMode == true` (default), the map centres on it the first time.
- **No background tracking.** The SDK doesn't track location in the background, apart from a second or two during the foreground-to-background transition (Security & Privacy FAQ).

### Requirements for a blue dot

- The `NSLocationWhenInUseUsageDescription` Info.plist key is present.
- The user granted When-In-Use (or Always) permission.
- Wi-Fi, Bluetooth and Location Services are on.
- The user is physically in a venue that has positioning.
- You can't simulate a blue dot with Xcode's location simulation. Use the SDK simulation below.

## Disable location

```swift
// Before loading: no position manager, so no permission prompt and no blue dot
mapView.positioningEnabled = false
venueDatabase.loadVenueAndMap("lax") { _, _, _, _ in }
```

- Set it **before** `loadVenueAndMap`. Setting it in the completion block is too late: the position manager, and possibly the permission prompt, already exist by then.
- You can toggle it at any time. `false` stops positioning and clears the dot.
- **iOS 14+ reduced accuracy:** if the user granted only approximate location, the docs recommend disabling SDK positioning:

```swift
import CoreLocation

let manager = CLLocationManager()
if manager.accuracyAuthorization == .reducedAccuracy {
    mapView.positioningEnabled = false
}
```

## Track position updates

The map's blue dot doesn't need any code. To **receive** positions yourself (for location-aware features), create your own `LLPositionManager` for the venue and keep it alive.

```swift
final class TrackingViewController: UIViewController, LLMapViewDelegate, LLVenueDatabaseDelegate, LLPositionManagerDelegate {
    var mapView: LLMapView!
    var venueDatabase: LLVenueDatabase!
    var venue: LLVenue?
    var positionManager: LLPositionManager?     // strong reference required

    override func viewDidLoad() {
        super.viewDidLoad()
        mapView = LLMapView(frame: view.bounds)
        mapView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        mapView.delegate = self
        view.addSubview(mapView)
        venueDatabase = LLVenueDatabase(mapView: mapView)
        venueDatabase.delegate = self
        venueDatabase.loadVenueAndMap("lax") { [weak self] venue, _, _, _ in      // demo venue
            guard let self, let venue else { return }
            self.venue = venue
            self.positionManager = LLPositionManager(venues: [venue])
            self.positionManager?.delegate = self
        }
    }

    func positionManager(_ positionManager: LLPositionManager!, positionChanged position: LLPosition!) {
        guard let position else { return }
        print("lat:", position.latLng.lat!, "lng:", position.latLng.lng!, "floor:", position.floorId ?? "")
    }

    func positionManager(_ positionManager: LLPositionManager!, positioningAvailable: Bool) {
        print("Positioning available:", positioningAvailable)
    }

    func presentingController(for mapView: LLMapView!, for context: LLMapViewPresentationContext) -> UIViewController! { self }
}
```

`LLPositionManager` API:

| Member | Notes |
|---|---|
| `init!(venues: [Any]!)` | Pass `[LLVenue]`. All the venues must use the same positioning technology, so use one manager per venue. |
| `init!(venuesBeaconsOnly: [Any]!)` | Beacons only. |
| `delegate` (`weak`) | `positionManager(_:positionChanged:)`, `positionManager(_:positioningAvailable:)` |
| `activePositioning: Bool` | High accuracy and frequent updates, at a battery cost. It implicitly enables passive positioning. |
| `passivePositioning: Bool` | Low power. |
| `positioningAvailable: Bool` | Whether positioning is possible on this device and permission state. |
| `venues` | Read-only. |
| `positioningEnabled` | **Deprecated, has no effect.** Use `LLMapView.positioningEnabled`. |

Notes:
- `mapView.positionManager` (`LLPositionManager!`) is the map's own manager. It's `nil` before the venue loads or when positioning is disabled.
- Positions are also broadcast globally as `NOTIFICATION_POSITION_CHANGED`. Its `object` is the new `LLPosition`, and it's posted on `NotificationCenter.default`.
- Headless (no map) works too. Create `LLPositionManager(venues: [venue])` after `venueDatabase(_:venueLoaded:)`.

Global position settings (`LLLocusLabs.setup()`):

| Property | Default | Effect |
|---|---|---|
| `useBestForNavigation` | `false` | `kCLLocationAccuracyBestForNavigation` (more battery). |
| `useHeading` | `true` | Use the compass heading. If `false`, heading is derived from movement. |
| `disableFollowMeMode` | `false` | Disables follow-me for position updates. |
| `positionUpdatesDelay` | `1.9` (s) | Minimum time between accepted updates in follow-me mode. |
| `locationAuthorizationPermissionToRequest` | `.whenInUse` | `.always` requires `NSLocationAlwaysAndWhenInUseUsageDescription`. |

## Simulate location (development and testing)

1. Tell the SDK that positions come from outside.
2. Post positions.

Do this **after the venue loads**, because the position manager must already exist. `mapViewReady(_:)` is a good place.

```swift
func mapViewReady(_ mapView: LLMapView!) {
    // 1. Switch the map's position manager(s) to external positions
    NotificationCenter.default.post(
        name: NSNotification.Name(NOTIFICATION_SET_POSITIONING_SENSOR_ALGORITHM),
        object: nil,
        userInfo: ["positioningSensorAlgorithm": NSNumber(value: LLPositioningSensorAlgorithmExternal.rawValue)])

    // 2. Walk from DFS Duty Free to Gate 64B (demo LAX coordinates)
    let path: [(Double, Double)] = [(33.941485, -118.40195), (33.941398, -118.401916),
                                    (33.941283, -118.401863), (33.941102, -118.401902),
                                    (33.940908, -118.40177)]
    for (index, point) in path.enumerated() {
        DispatchQueue.main.asyncAfter(deadline: .now() + .seconds(1 + index * 2)) {
            Self.postPosition(lat: point.0, lng: point.1, floorId: "lax-terminal6-departures", heading: 130)
        }
    }
}

static func postPosition(lat: Double, lng: Double, floorId: String, heading: Double? = nil) {
    var info: [String: Any] = [
        "latLng": LLLatLng(lat: NSNumber(value: lat), lng: NSNumber(value: lng))!,
        "floorId": floorId,                      // required: positions without floorId are ignored
        "errorRadius": NSNumber(value: 1),       // metres
    ]
    if let heading { info["heading"] = NSNumber(value: heading) }   // 0 = N, 90 = E
    NotificationCenter.default.post(name: NSNotification.Name(NOTIFICATION_POSITION_SENSOR_POSITION_CHANGED),
                                     object: nil, userInfo: info)
}
```

## External location data (third-party IPS)

Use this when the venue has its own positioning system (IndoorAtlas, BLE, UWB, the Atrius Locator SDK and so on).

1. **Map floor IDs.** Build a table from the provider's floor IDs to SDK floor IDs. The SDK IDs come from `venue.buildings` → `floors` → `floorId`.
2. **After the venue loads, switch to external positions.**
   - Turn off native positioning on the map's manager.
   - Post the algorithm notification.
3. **Post each fix** with `NOTIFICATION_POSITION_SENSOR_POSITION_CHANGED`, and post heading-only updates with `NOTIFICATION_POSITION_HEADING_CHANGED`.
4. **Post `NOTIFICATION_POSITION_CLEAR`** to remove the dot, for example after a timeout.

```swift
// In the loadVenueAndMap block (or mapViewReady):
mapView.positionManager?.activePositioning = false
mapView.positionManager?.passivePositioning = false
NotificationCenter.default.post(
    name: NSNotification.Name(NOTIFICATION_SET_POSITIONING_SENSOR_ALGORITHM),
    object: nil,
    userInfo: ["positioningSensorAlgorithm": NSNumber(value: LLPositioningSensorAlgorithmExternal.rawValue)])

// From your provider's callback (any thread is OK):
func didReceiveExternalLocation(lat: Double, lng: Double, providerFloorId: String) {
    let floorMap = ["T48L3": "lax-terminal6-departures"]         // your mapping table
    guard let floorId = floorMap[providerFloorId] else { return }
    NotificationCenter.default.post(
        name: NSNotification.Name(NOTIFICATION_POSITION_SENSOR_POSITION_CHANGED), object: nil,
        userInfo: ["latLng": LLLatLng(lat: NSNumber(value: lat), lng: NSNumber(value: lng))!,
                   "floorId": floorId,
                   "errorRadius": NSNumber(value: 1)])
}

func providerHeadingChanged(_ degrees: Double) {
    NotificationCenter.default.post(
        name: NSNotification.Name(NOTIFICATION_POSITION_HEADING_CHANGED), object: nil,
        userInfo: ["heading": NSNumber(value: degrees)])
}

func hideBlueDot() {
    NotificationCenter.default.post(name: NSNotification.Name(NOTIFICATION_POSITION_CLEAR), object: nil)
}
```

### Notification reference (`LLConstants.h`)

The constants are `String`s in Swift. Wrap them with `NSNotification.Name(_:)`.

| Constant | Direction | `userInfo` / `object` |
|---|---|---|
| `NOTIFICATION_SET_POSITIONING_SENSOR_ALGORITHM` | App → SDK | `"positioningSensorAlgorithm"`: `NSNumber` of `LLPositioningSensorAlgorithmExternal` or `LLPositioningSensorAlgorithmInternal` (`Hybrid` is deprecated). Optional `"positionManager"`: apply to one manager only. |
| `NOTIFICATION_POSITION_SENSOR_POSITION_CHANGED` | App → SDK | `"latLng"`: `LLLatLng` (required). `"floorId"`: `String` (required). Optional: `"errorRadius"` (`NSNumber`, m; ring capped at 30 m), `"heading"` (`NSNumber`, 0–360), `"source"` (`String`). |
| `NOTIFICATION_POSITION_HEADING_CHANGED` | App → SDK | `"heading"`: `NSNumber` 0–360 (0 = N, 90 = E). Ignored until a position exists. Changes under 3° are ignored. |
| `NOTIFICATION_POSITION_CLEAR` | App → SDK | Clears the position immediately. |
| `NOTIFICATION_POSITION_CHANGED` | SDK → app | `object` is the new `LLPosition`. |
| `NOTIFICATION_CHANGE_POSITIONING_PARAMETERS` | App → SDK | Beacon tuning: `"beaconReadingLifespan"`, `"bonusForBeingNearest"`, `"minimumReadingCount"`. Advanced; avoid unless Atrius advises it. |

Other constants exist but you don't need them:
- `NOTIFICATION_POSITION_SENSOR_STATE_CHANGED` and `NOTIFICATION_POSITION_SENSOR_SERVICE_INTERRUPTION` are deprecated or unused.
- `NOTIFICATION_CLOSEST_BEACON_CHANGED`, `NOTIFICATION_DID_ENTER_BEACON_REGION` and `NOTIFICATION_DID_EXIT_BEACON_REGION` are internal or beacon-related.

### Rate limiting (4.2.6+)

- External positions are applied at **2 Hz** at most.
  - The first fix after an idle period applies immediately.
  - Bursts collapse to the latest fix.
  - Floor changes are rate limited too, but never lost.
- Movement under 0.5 m doesn't count as a change.
- Rapid updates are smoothed automatically.
- Posting faster than 2 Hz gains nothing, so don't build your own throttling on top.

### Floor IDs and accuracy ring (4.2.9+)

- A position posted with a `floorId` that isn't one of the displayed venue's floors (for example the floor a provider reports for an outdoor fix) is **ignored**: the blue dot stays at the last valid position. A warning (`Floor |<floorId>| is not part of venue |<venueId>|; ignoring the reported position`) is logged once per floor ID. When no venue data is loaded, every floor is accepted. To remove the dot when the user leaves the venue, post `NOTIFICATION_POSITION_CLEAR`.
- The accuracy ring radius is limited to **30 m for positions from every source** (previously only CoreLocation and IndoorAtlas). `LLPosition.errorRadius`, `NOTIFICATION_POSITION_CHANGED` observers and the `userPosition` analytics event report the limited value. A position that hasn't moved is not re-applied when only the error radius changes above the limit.
- Rerouting while navigating from the blue dot uses hysteresis by default (`LLConfiguration.rerouteHysteresis`); see `directions.md`.

## Pitfalls

- **Posting `SET_POSITIONING_SENSOR_ALGORITHM` before the venue loads.** No position manager exists yet, so the switch is lost. Post it in the load block or in `mapViewReady`.
- **Missing `floorId` in a position notification.** The position is silently ignored.
- **Passing a `Double` for `latLng`.** It must be an `LLLatLng`. `lat` and `lng` inside it are `NSNumber`s.
- **`positioningEnabled = false` disables external positions too**, because the map then has no position manager. Keep it `true` and turn off `activePositioning`/`passivePositioning` instead.
- **Expecting Xcode's simulated location to move the blue dot.** It doesn't. Use the notifications above.
- **Not retaining your own `LLPositionManager`.** It deallocates and stops reporting.
- **Assuming background tracking.** The SDK doesn't track in the background. For background use cases, see `integrations.md` (Atrius Locator SDK).
