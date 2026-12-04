# Directions and routing

This file covers opening the built-in directions UI (single or multi-stop), drawing a route without the UI, getting route data (steps, distance, ETA), wheelchair-accessible routing, and security/immigration lane selection.

Sources:
- https://docs.atrius.com/docs/directions-1
- https://docs.atrius.com/docs/auto-display-directions-1
- https://docs.atrius.com/docs/request-directions-data
- https://docs.atrius.com/docs/embedded-map-1
- https://docs.atrius.com/docs/accessibility
- https://docs.atrius.com/docs/whats-new-in-40
- https://docs.atrius.com/docs/ios-release-notes (4.2.7–4.2.10)
- SDK 4.2.10 source: `LLMapView.h/.m`, `LLVenue.h`, `LLDirectionsRequest.h`, `LLNavigationPath.h`, `LLWaypoint.h`, `LLQueue.h`, `LLUserPreferences.h`, `LLPOI.h`

All map-view calls must run in or after `mapViewReady(_:)` on the main thread. Routes use `LLPosition` values. Each one needs a `latLng` and a `floorId`. You can take them from POIs (`poi.position`) or build them:

```swift
let position = LLPosition(floorId: "lax-terminal6-departures",
                          latLng: LLLatLng(lat: 33.941485, lng: -118.40195))!   // init! -> force/annotate
```

## 1. Open the directions UI

```swift
func showSampleRoute() {
    // Demo LAX: Club 42 (T6, id 1025) -> Gate 77 (T7, id 566)
    venue?.poiDatabase().loadPois(["1025", "566"]) { [weak self] pois in
        let byId = Dictionary(uniqueKeysWithValues: (pois as? [LLPOI] ?? []).map { ($0.poiId!, $0) })
        guard let start = byId["1025"], let end = byId["566"] else { return }
        self?.mapView.openNavigationView(withStart: start.position, andEnd: end.position)
    }
}
```

| Swift | Objective-C | Notes |
|---|---|---|
| `openNavigationView(withStart: LLPosition!, andEnd: LLPosition!)` | `openNavigationViewWithStart:andEnd:` | Either one may be `nil`; the user then fills in the blank field. Passing both as `nil` is ignored. |
| `openNavigationView(withStart:andEnd:andCurrent:)` | `openNavigationViewWithStart:andEnd:andCurrent:` | For deep links. If `start` is `nil`, `current` (the user's position) is used as the origin. |
| `openNavigationView(with positions: [LLPosition]!)` | `openNavigationViewWithPositions:` | Multi-stop. The first element is the start, and the rest are stops in order. Accepts up to **7** positions via the API (the UI lets users add up to 5 stops). |
| `cancelUserNavigation()` | `cancelUserNavigation` | Closes the directions or navigation UI. |

- The UI lets users add, remove and reorder up to 5 stops, toggle **Accessible** routing, pick security lanes and step through instructions.
- Guidance that starts from Current Location opens on the first real instruction (4.2.8+). The summary bar reads "Route to <destination> / 45 mins" and, with a blue dot, "Arrived" once the user is within 5 m of the destination (or the route's end node) on the same floor. Estimates under a minute read "<1 min" (4.2.9+).
- With follow-me off, Previous / Next frame the step facing north, and tapping a step in the list turns follow-me off. Follow-me also turns off when the user pans, pinches, rotates, double-taps or tilts, or selects a POI.
- A step whose distance rounds to zero leaves the distance out ("Proceed northwest to"). Distances are judged in the displayed unit.

### Navigation callbacks and reroute behaviour (4.2.9+)

Only for navigation from the user's current location. Both delegate methods are called on the main thread and are `@objc optional`; copy the signatures exactly.

```swift
func mapView(_ mapView: LLMapView!, didDeviateFromRouteByDistance distanceInMeters: Double) { /* user went off route */ }
func mapViewDidArriveAtDestination(_ mapView: LLMapView!) { /* once per route */ }
```

- `didDeviateFromRouteByDistance` fires once when the distance to the route still ahead exceeds `LLConfiguration.shared().offRouteDistanceThresholdInMeters` (default 10), and again only after the user was back within it. It's a notification only; the SDK reroutes itself. Not fired within 5 m of the destination, nor while the user is on a different floor from the route. Values above 15 are treated as 15 (warning in the SDK log); zero, negative or NaN is ignored.
- `mapViewDidArriveAtDestination` fires once per route when guidance would read "Arrived" (within 5 m, same floor), immediately if navigation starts there. Not for intermediate stops of a multipoint route, nor for routes that don't start at Current Location.
- **Reroute hysteresis** (`LLConfiguration.rerouteHysteresis`, default `true`): the route is recalculated only after the user was off it for 5 s (10 s on another floor) by more than max(10 m, 1.5 × position error radius), at most every 15 s, never near the destination, and a reroute more than twice as long and 300 m longer than the rest of the route is skipped once. Set `false` for the old "every 15 m walked" behaviour.
- **Relative step wording** (`LLConfiguration.relativeStepDirections`, default `false`, 4.2.10): when `true`, walking steps read "Turn left and walk 90 meters to" instead of "Proceed northwest 300 feet to" ("Continue straight", "Bear", "Make a sharp…", "Make a U-turn", "Follow the route" where there's nothing to turn from). Applies only to routes calculated while a blue dot is shown, is decided once per route, and is read when the route is calculated. Venues on the v4 JavaScript directions engine keep compass wording.

## 2. Draw a route without the directions dialog

| Swift | Behaviour |
|---|---|
| `mapView.navigate(fromStart: LLPosition!, end: LLPosition!)` | Calculates and draws an A→B route in navigation mode. Both arguments are required (`nil` is logged and ignored). Queued until the map is ready. |
| `mapView.showMultipointDirections(_ request: LLDirectionsRequest!, error: ((Error?) -> Void)!)` | **4.2.7+.** Draws the route described by the request: 2 positions give A→B, and 3 or more give a multi-stop route. It honours `forceWheelchairAccessibleRoute` and `queueRoutingOptions`, falling back to the user's saved lane preferences when those are `nil`. **The SDK shows no alert on failure.** |

```swift
func drawRoute(from start: LLPosition, via stop: LLPosition, to end: LLPosition) {
    let request = LLDirectionsRequest(start: start, end: [stop, end])
    request.forceWheelchairAccessibleRoute = false
    mapView.showMultipointDirections(request) { error in      // called on main, only on failure
        guard let error = error as NSError? else { return }
        switch LLMultipointDirectionsErrorCode(rawValue: error.code) {
        case .notEnoughPositions?: print("Need at least 2 positions")
        case .invalidPosition?:    print("Bad position:", error.localizedDescription)  // names the index
        case .routeNotFound?:      print("No route")
        default:                   print(error)
        }
    }
}
```

Errors use the domain `com.locuslabs.ios.LocusLabsSDK.navigation`.

## 3. Route data (steps, distance, ETA)

Use `LLDirectionsRequest` with `venue.navigate(_:completion:)`. This works with a map or headless.

```swift
func getDirectionsAndETA(wheelchairOnly: Bool) {
    // Demo LAX: Club 42 (1025) -> Starbucks near Gate 60 (870) -> Gate 77 (566)
    let poiIds = ["1025", "870", "566"]
    venue?.poiDatabase().loadPois(poiIds) { [weak self] pois in
        let loaded = pois as? [LLPOI] ?? []
        // loadPois does not preserve order: re-order by requested id
        let routePOIs = poiIds.compactMap { id in loaded.first { $0.poiId == id } }
        guard let self, routePOIs.count == poiIds.count else { return }
        let positions = routePOIs.map { $0.position! }

        let request = LLDirectionsRequest(start: positions[0], end: Array(positions.dropFirst()))
        request.forceWheelchairAccessibleRoute = wheelchairOnly
        // Optional: force a security lane
        // request.setQueueSubtypeIds([LLSecurityLaneGeneral], forQueueTypeId: LLQueueTypeSecurityLane)

        self.venue?.navigate(request) { navigationPath, error in      // main queue, @Sendable
            MainActor.assumeIsolated {
                guard let path = navigationPath else {
                    print("Directions error:", error?.localizedDescription ?? "unknown")
                    return
                }
                guard (path.waypoints?.count ?? 0) > 0 else {        // no route: empty path, error == nil
                    print("No route found")
                    return
                }
                print(String(format: "Total: %.0f m, %.1f min", path.distance.doubleValue, path.eta.doubleValue))
                var legDistance = 0.0, legETA = 0.0, stop = 1
                for case let waypoint as LLWaypoint in path.waypoints {
                    legDistance += waypoint.distance?.doubleValue ?? 0
                    legETA += waypoint.eta?.doubleValue ?? 0
                    if waypoint.isDestination?.boolValue == true, stop < routePOIs.count {
                        print(String(format: "Proceed to %@ (%.0f m, %.1f min)",
                                     routePOIs[stop].name ?? "", legDistance, legETA))
                        legDistance = 0; legETA = 0; stop += 1
                    }
                }
            }
        }
    }
}
```

Swift `async` alternative (from a `@MainActor` context): `let path = try await venue.navigate(request)`.

Wrapping in `MainActor.assumeIsolated` is optional. It avoids Swift 6 "main actor-isolated … from a Sendable closure" warnings. It's safe in 4.2.10 because the completion is delivered on the main queue (an `LLPromise` implementation detail; the header doesn't promise it). If you'd rather not depend on that, use `DispatchQueue.main.async` instead.

### Detecting "no route"

- `error` is set only for an invalid request (for example a missing start or end position).
- When the positions are valid but no route exists (including `forceWheelchairAccessibleRoute = true` with no accessible path), the completion gets a **non-nil path with no error**. That path has `waypoints.count == 0`, `distance == 0` and `eta == 0`.
- **Check `waypoints.count == 0`.** A real route always has at least the start waypoint. Don't report 0 m / 0 min as a result.
- **Multi-stop:** a leg with no route adds no waypoints, and the call still succeeds if the other legs route. To confirm every leg, request each leg separately and check each one.

### Why the ETA can be long

`eta` includes the time to pass through security or immigration checkpoints on the route. For a checkpoint POI, the SDK uses the live queue time when the venue's dynamic queue data has one. Otherwise it uses the fixed transit time from the map data, which can be 30 minutes or more. A walk of a few hundred metres with a 40-minute ETA is expected, not a bug. To show walking time separately, subtract the `eta` of waypoints where `securityCheckpoint?.boolValue == true` or `queueTypeId != nil`.

### Types

| Type | Members |
|---|---|
| `LLDirectionsRequest` | `init(start: LLPosition, end: LLPosition)`, `init(start: LLPosition, end: [LLPosition])` (multi-stop, in order), `startPosition`, `endPosition`, `endPositions: NSMutableArray?`, `forceWheelchairAccessibleRoute: Bool` (default `false`; if no accessible route exists, `navigate` returns an empty path, see "Detecting no route"), `setQueueSubtypeIds(_:forQueueTypeId:)`, `queueRoutingOptions: NSMutableDictionary?` |
| `LLNavigationPath` | `waypoints: [Any]!` (of `LLWaypoint`), `distance: NSNumber!` (metres, total), `eta: NSNumber!` (minutes, total) |
| `LLWaypoint` (subclass of `LLPosition`) | `distance` (m from the previous waypoint), `eta` (min from the previous waypoint), `isDestination` (`NSNumber` bool, marks the end of a leg), `isPortal`, `portalType`, `levelDifference`, `details`, `action`, `curvePath`, `securityCheckpoint`, `queueTypeId` (4.2.10), `poiId` (4.2.10), plus inherited `latLng` and `floorId` |

Other `LLVenue` routing methods:
- `timeEstimate(_ request:completion:)`, returning the time as `NSNumber?` (minutes), or `try await venue.timeEstimate(request)`
- `timeEstimate(from:to:completion:)`
- `navigate(from:to:)` and `navigate(from:toDestinations:)`, which deliver results through `LLVenueDelegate.venue(_:navigationPath:from:toDestinations:)`. Set `venue.delegate`.

## 4. Wheelchair-accessible routing

- Make "Accessible" the default in the directions UI: `LLUserPreferences.shared().preferWheelchairAccessibleNavigation = true`. Set it at launch, before the user opens directions.
- To force accessible routes for programmatic requests, set `request.forceWheelchairAccessibleRoute = true`.
- Accessible routes avoid stairs and escalators. The ETA and distance are recalculated for them.

## 5. Security and immigration lanes

Constants (`String`):

| Queue types | Security lane subtypes | Immigration lane subtypes |
|---|---|---|
| `LLQueueTypeSecurityLane`, `LLQueueTypeImmigrationLane` | `LLSecurityLaneGeneral`, `LLSecurityLaneTSAPre`, `LLSecurityLaneClear`, `LLSecurityLanePriority`, `LLSecurityLaneFastTrack`, `LLSecurityLaneSkyPriority`, `LLSecurityLaneLocusPriority` | `LLImmigrationLaneResident`, `LLImmigrationLaneVisitor`, `LLImmigrationLaneGlobalEntry` (`"globalEntry"`). `LLImmigrationLaneGlobal` is **deprecated** since 4.2.4. |

Venues can define other subtype IDs. Read `venue.queueTypes` (`[LLQueueType]`):
- `LLQueueType` has `typeId` and `subtypes: [LLQueueSubtype]`.
- `LLQueueSubtype` has `subtypeId`, `displayText`, `logo: String?` and `isDefault`.

Ways to pick lanes:

| Scope | API |
|---|---|
| One request | `request.setQueueSubtypeIds([LLSecurityLaneTSAPre], forQueueTypeId: LLQueueTypeSecurityLane)` |
| User default (also used by the UI when `showQueueSelectionUI == false`) | `LLUserPreferences.shared().setQueueSubtypeIds([LLSecurityLaneClear], forQueueTypeId: LLQueueTypeSecurityLane)`. Read it with `getQueueSubtypeIds(forTypeId:)`. Clear all preferences with `purge()`. |
| Hide the lane picker in the UI | `mapView.showQueueSelectionUI = false`. Saved preferences are used, and **General** if none are saved. |

### Find the lanes available on a route (4.2.8)

```swift
func showSecurityLanes(for path: LLNavigationPath) {
    let waypoints = path.waypoints as? [LLWaypoint] ?? []
    guard let checkpoint = waypoints.first(where: { $0.queueTypeId == LLQueueTypeSecurityLane && $0.poiId != nil })
    else { return }

    venue?.poiDatabase().loadPOI(checkpoint.poiId) { [weak self] poi in
        MainActor.assumeIsolated {
            guard let self, let poi else { return }
            // e.g. ["general", "clear"], starting with the lane the route currently uses
            let laneIds: [String] = poi.availableQueueSubtypeIds(queueTypeId: LLQueueTypeSecurityLane) ?? []
            let lanes = self.venue?.queueTypes.first(where: { $0.typeId == LLQueueTypeSecurityLane })?.subtypes ?? []
            for laneId in laneIds {
                let lane = lanes.first { $0.subtypeId == laneId }
                print("Lane:", lane?.displayText ?? laneId, "logo:", lane?.logo ?? "-")
            }
        }
    }
}
// Then route through the chosen lane:
// request.setQueueSubtypeIds([selectedLaneId], forQueueTypeId: LLQueueTypeSecurityLane)
// and call venue.navigate(request) / mapView.showMultipointDirections(request) again.
```

`availableQueueSubtypeIds(queueTypeId:)` (Objective-C: `availableQueueSubtypeIdsForQueueTypeId:`) only knows the other lanes for POIs loaded from the venue's `LLPOIDatabase`. It returns `[]` if the POI isn't a queue of that type.

## 6. Navigation disclaimer

`mapView.navigationDisclaimer = "…"` shows a disclaimer alert before route results are shown. This needs `presentingController(for:for:)` to handle the `.alert` context.

## Embedded maps and routes

- For a small embedded map that shows a route, set `hideDirectionsSummaryControls = true`. Optionally also set `showQueueSelectionUI = false`, so the lane popup doesn't appear and the lane defaults to General.
- Keep `hideDirectionsSummaryControls = false` only if the embedded map is large enough for the full directions UI.

## Pitfalls

- **Building positions without a `floorId`.** Routing fails, and `showMultipointDirections` reports `.invalidPosition`.
- **Relying on `loadPois` order.** Re-order the results by ID.
- **`LLDirectionsRequest(start:end:)` takes non-optional positions.** Unwrap `poi.position` first.
- **`navigate(_:completion:)` with a `nil` completion does nothing.** Always pass a closure.
- **Treating a 0 m / 0 min path as a result.** `venue.navigate` reports "no route" as an empty path with `error == nil`, including when `forceWheelchairAccessibleRoute = true` has no accessible path. Check `waypoints.count == 0`. (`showMultipointDirections` reports `.routeNotFound` instead.)
- **Treating a long ETA as a bug.** It includes security or immigration queue time.
- **`openNavigationView(withStart: nil, andEnd: nil)`** is ignored. Pass at least one position.
- **`LLImmigrationLaneGlobal` (`"global"`)** is deprecated. Use `LLImmigrationLaneGlobalEntry`.
- **`waypoint.distance` and `eta` are per segment.** Use `path.distance` and `path.eta` for totals.
