# Directions: map-UI routes, multi-stop, headless route data, security lanes, accessibility

Covers showing routes in the map UI (`showDirections`, `showDirectionsSummary` and their multipoint variants), requesting route data headlessly (`LLNavigationDatabase`), and selecting security or immigration lanes.

Sources:
- https://docs.atrius.com/docs/directions-2
- https://docs.atrius.com/docs/auto-display-directions-2
- https://docs.atrius.com/docs/request-directions-data-1
- https://docs.atrius.com/docs/embedded-map-2 (directions in embedded maps)
- https://docs.atrius.com/docs/android-release-notes (4.2.7 / 4.2.8 routing changes)
- SDK 4.2.10 source: `LLLocusMapsFragment.kt`, `LLNavigationDatabase.kt`, `LLNavigationPoint.kt`, `LLNavPath.kt`, `LLSegment.kt`, `LLConstants.kt`, `LLQueueType.kt`, `LLPOI.kt`, `LLVenue.kt`

## Navigation points

```kotlin
sealed class LLNavigationPoint
data class LLNavigationPointForPOI(val poiID: String) : LLNavigationPoint()
data class LLNavigationPointForPosition(val name: String, val latitude: Double, val longitude: Double, val levelID: String) : LLNavigationPoint()
object LLNavigationPointForCurrentLocation : LLNavigationPoint()   // Java: LLNavigationPointForCurrentLocation.INSTANCE
```

- `LLNavigationPointForCurrentLocation` needs a known blue-dot position for that venue (user-location-and-positioning.md).
- `LLNavAccessibilityType` is either `Direct` or `Accessible`. `Accessible` avoids stairs and escalators.

## Security and immigration lanes (`selectedQueueSubtypes: Map<String, List<String>>`)

The key is the queue type ID. The value is a list of lane (subtype) IDs. Use the constants in `com.locuslabs.sdk.llpublic` (`LLConstants.kt`; from Java use `LLConstantsKt.X`):

| Key constants | Value constants |
|---|---|
| `LL_QUEUE_TYPE_SECURITY_LANE` = `"SecurityLane"` | `LL_SECURITY_LANE_GENERAL` (`general`), `LL_SECURITY_LANE_TSAPRE` (`tsapre`), `LL_SECURITY_LANE_CLEAR` (`clear`), `LL_SECURITY_LANE_PRIORITY`, `LL_SECURITY_LANE_FAST_TRACK`, `LL_SECURITY_LANE_SKY_PRIORITY`, `LL_SECURITY_LANE_LOCUS_PRIORITY` |
| `LL_QUEUE_TYPE_IMMIGRATION_LANE` = `"ImmigrationLane"` | `LL_IMMIGRATION_LANE_RESIDENT`, `LL_IMMIGRATION_LANE_VISITOR`, `LL_IMMIGRATION_LANE_GLOBAL_ENTRY` (`globalEntry`). `LL_IMMIGRATION_LANE_GLOBAL` is deprecated |

```kotlin
val lanes: Map<String, List<String>> = mapOf(LL_QUEUE_TYPE_SECURITY_LANE to listOf(LL_SECURITY_LANE_GENERAL))
val noPreference: Map<String, List<String>> = emptyMap()
```

How an empty map behaves in 4.2.7 and later:
- Headless `getDirections` and `getMultipointDirections` route through the venue's **general** security lane. If the venue has no general lane, they fall back to its default lane and then its first lane. If no route exists through the chosen lane, they widen to all lanes. Other queue types, such as immigration lanes, are left unrestricted.
- `showDirections` and `showDirectionsSummary` behave the same way when the lane picker is disabled with `setShowQueueSelectionUI(false)`. When the picker is enabled, which is the default, the SDK may ask the user to choose a lane.
- A lane that you name explicitly is used as given, even if that means no route is found.

Lane discovery (4.2.8+):
- `LLVenue.queueTypes: List<LLQueueType>`. Each `LLQueueType` has an `id` and `subtypes: List<LLQueueSubtype>`. Each subtype has `id`, `displayText`, `isDefault` and `logo: String?`.
- On a route, the security checkpoint step has `LLSegment.poiID` and `LLSegment.queueTypeID`. Load that POI and call `poi.availableQueueSubtypeIds(LL_QUEUE_TYPE_SECURITY_LANE)` to list the alternative lanes, then request the route again with the chosen lane.

## Show a route in the map UI

These require the map to be ready, otherwise they throw `IllegalStateException`. They also pop the SDK UI back to the main screen first.

Debugging: the SDK writes nothing to logcat since 4.2.9 (on 4.2.8 and earlier, tag `locuslabs` showed `ShowNavigationInputForShowDirectionsAPI`, `CalculateNavPath…`, `ShowNavigationDirectionsSummaryStart`). If the navigation input opens with empty From/To fields instead of the directions summary, a POI ID did not resolve (the fallback is silent), or the SDK's own search-bar "Directions" icon was tapped instead of your button.

```kotlin
private fun onMapReady() {
    mapFragment.showDirections(
        LLNavigationPointForPOI("1025"),          // origin (nullable)
        LLNavigationPointForPOI("566"),           // destination (nullable)
        LLNavAccessibilityType.Direct,
        emptyMap()                                // or mapOf(LL_QUEUE_TYPE_SECURITY_LANE to listOf(LL_SECURITY_LANE_TSAPRE))
    )
}
```

| Method (`LLLocusMapsFragment`) | Shows |
|---|---|
| `showDirections(origin: LLNavigationPoint?, destination: LLNavigationPoint?, accessibilityType, selectedQueueSubtypes)` | Turn-by-turn route guidance |
| `showDirectionsSummary(origin?, destination?, accessibilityType, selectedQueueSubtypes)` | Route overview (summary). Preferred for embedded maps |
| `showMultipointDirections(origin?, destinations: List<LLNavigationPoint?>, accessibilityType, selectedQueueSubtypes)` | 4.2.7+: multi-stop route guidance. The last stop is the destination |
| `showMultipointDirectionsSummary(origin?, destinations: List<LLNavigationPoint?>, accessibilityType, selectedQueueSubtypes)` | 4.2.7+: multi-stop summary |

- Passing `null` for origin or destination, or for any stop, opens the navigation **input** UI so the user can fill in that point. An unknown POI ID also becomes an empty row. Pass an empty list to get one empty destination row.
- Any number of stops is accepted. The user's own "Add Stop" field stops at 7.
- The deprecated overload `showDirections(originPOIID: String, destinationPOIID: String, …)` still exists. Use the `LLNavigationPoint` form.
- In an **embedded** map, use `showDirectionsSummary` and set `LLConfiguration.singleton.hideDirectionsSummaryControls = true` and `hideDirectionsSummaryAccessibilityControls = true` before loading. Since 4.2.7, `hideDirectionsSummaryControls` also hides the route-guidance chrome. Call `mapFragment.setShowQueueSelectionUI(false)` to suppress the lane picker. `getShowQueueSelectionUI()` reads the current setting.
- When the user leaves navigation, back presses must reach `popBackStack()` (displaying-the-map.md).

## Route guidance behaviour and callbacks (4.2.9+)

Listeners on `LLDependencyInjector.singleton` (both report on the main thread, only for guidance **from the current location**, and only once route guidance is displayed, not on the directions summary). Null them in `onDestroy`.

```kotlin
di.onRouteDeviationListener = object : LLOnRouteDeviationListener {
    override fun onRouteDeviation(distanceInMeters: Double) { /* e.g. offer "Re-route?" UI */ }
}
di.onArrivalListener = object : LLOnArrivalListener {
    override fun onArrival() { /* final destination reached */ }
}
LLConfiguration.singleton.offRouteDistanceThresholdInMeters = 10 // default 10
```

- **Deviation:** fires once when the user is further than `offRouteDistanceThresholdInMeters` from the route, and again only after the distance has come back within it (a reroute alone doesn't re-arm it; a new route does). The distance is to the route ahead of the user's last position on it, so walking forward never counts but walking back does. It is measured in lat/lng, so on diagonals it can read a little high. Nothing is reported while the user is on a different floor from the route's current one (wrong elevator, one-report floor blip), or within arrival range of the destination. A user who starts further than the threshold from the nav graph is reported on the first update.
- **Threshold rules:** zero or less is ignored (previous value kept, warning). A value above `distanceFromCurrentLocationToNavPathRequiredToRecalculateRouteInMeters` is clamped to it (the route is rebuilt at that distance, so a larger value could never be reached), with a warning once per route. Warnings go to `onWarningListener`.
- **Arrival:** fires when the user first reaches the final destination by the same rule that makes the guidance header read "Arrived": within 5 m of the destination or of the node the route ends on, same floor. It fires straight away if the user is already in range when guidance starts, is not repeated if they step out and back in, can fire again for a new route, and **never fires for intermediate stops** of a multipoint route. After arrival, a user who keeps walking away gets the route rebuilt from where they are, and one deviation is reported once they are past the threshold.
- **Steps advance by themselves:** during blue-dot guidance the shown step moves on when the user reaches the waypoint it leads to (within 5 m, same floor; a waypoint walked past counts). Elevator and stairs steps complete at the exit on the new floor; a security-checkpoint step completes after the user leaves the checkpoint's last edge. Next/Previous taps hold until the next waypoint is reached, which then shows the step the user is actually at. Works with follow-me on or off. Only guidance advances, not the directions summary or a route from a POI origin.
- Guidance from the current location opens on the first real instruction ("Proceed north 608 feet to / Escalator"), not "Begin route at / Current Location" (that placeholder stays in the steps list and summary). When origin and destination are the same, Next is disabled.
- A step whose distance rounds to zero omits the distance ("Proceed northwest to / Bus"), decided in the displayed unit.
- **Rerouting** is now measured as the distance to the route ahead; a failed recalculation no longer freezes position processing (it reaches `onFailureListener`), and a recalculation with no route for the selected accessibility type keeps the current route on screen with an `onWarningListener` warning instead of a "Route Unavailable" dialog.
- When no route exists through any lane, the No Route Found dialog greys out Get Directions until the user changes a stop. A host `showDirections` / `showDirectionsSummary` call re-enables it.

### Relative step wording (4.2.10, opt-in)

```kotlin
LLConfiguration.singleton.relativeStepDirections = true // default false; set before the route is calculated
```

Walking steps then read "Turn left and walk 90 meters to" instead of "Proceed northwest 300 feet to", using "Continue straight", "Bear left/right", "Make a sharp left/right", "Make a U-turn", or "Follow the route" where there is no direction to turn from (first step, after a train/bus/stop, under 5 m of path either side). The angle comes from the route's shape, not the compass (under 20° continue, under 40° bear, under 100° turn, under 160° sharp, else U-turn). Escalators, elevators, stairs, ramps and checkpoints are see-through. After a reroute, the step in progress turns from the user's recent movement ("Continue straight", "Bear", "Turn" only; sharp turns and U-turns read "Follow the route"). It applies only to routes calculated while the blue dot is shown, is decided once per route (reroutes keep it) and is read when a route is calculated. With it off, with no blue dot, and in headless `LLNavPath.segments()`, wording stays compass-based. iOS has the same setting (`LLConfiguration.relativeStepDirections`). Wording is translated into all supported languages (drafts awaiting linguistic review).

## Request route data (headless)

```kotlin
val navDb = LLNavigationDatabase()   // reuse: caches venue, POIs and nav graph per venue

navDb.getMultipointDirections(
    "lax",
    LLNavigationPointForPOI("1025"),                               // origin
    listOf(LLNavigationPointForPOI("870"), LLNavigationPointForPOI("566")), // stops in order; one item = A→B
    LLNavAccessibilityType.Direct,
    emptyMap(),
    object : LLOnGetDirectionsCallback {
        override fun successCallback(navPath: LLNavPath) {
            val etaMinutes: Double = navPath.transitTime()
            for (s in navPath.segments(Locale.getDefault())) {
                Log.d("Route", "${s.instruction} ${s.destination} ${s.distanceMeters} m ${s.estimatedTimeMinutes} min")
            }
        }
        override fun failureCallback(throwable: Throwable) {
            // "Invalid Request" when origin, destination or any stop can't be resolved, or no route exists (same message)
        }
    }
)
```

Single destination: `navDb.getDirections(venueID, origin: LLNavigationPoint, destination: LLNavigationPoint, accessibilityType, selectedQueueSubtypes, callback)`. The deprecated overload takes POI ID strings.

`LLNavPath`:

| Member | Meaning |
|---|---|
| `transitTime(): Double` | Total minutes for the whole route, including security or queue time |
| `segments(locale: Locale): List<LLSegment>` | Steps, localised to `locale`. Returns an empty list if origin or destination couldn't be resolved |
| `isNoRouteFound(): Boolean` | `true` when the path has no edges. A path from `getDirections`/`getMultipointDirections` reaches `successCallback` only when it has edges, so this is `false` there. Its KDoc contradicts itself; trust the code |

`LLSegment`: `instruction` (localised text; units follow the device region), `destination`, `distanceMeters` (4.2.7+), `estimatedTimeMinutes` (4.2.7+), `poiID: String?` and `queueTypeID: String?` (4.2.8+, set only on the security checkpoint step).

### Detecting "no route"

- In 4.2.10, when no route exists, `getDirections` and `getMultipointDirections` call `failureCallback(Throwable("Invalid Request"))`. The same message is used for an origin or stop that can't be resolved, and for an origin and destination that snap to the same nav node. The message doesn't tell you which case it was. To tell them apart, check the POI IDs with `LLPOIDatabase.getPOIDetails` first.
- `successCallback` only receives paths with at least one edge. Still guard with `isNoRouteFound()` and an empty `segments()` list, because `segments()` is also empty when Current Location isn't known.
- **Multi-stop:** a leg with no route adds no edges, and the call still succeeds if the other legs route. To confirm every leg, call `getDirections` for each leg.

### Total time and distance

- **Time:** use `transitTime()` (minutes). The sum of `estimatedTimeMinutes` is slightly lower (see below).
- **Distance:** `LLNavPath` has no total-distance property. The best available figure is the sum of `segments(locale).map { it.distanceMeters }`. **It under-reports.** The edge that arrives at each stop isn't counted in any segment, so the total is short by that edge's length for every leg. On the demo LAX route 820 → 1060 it was about 14 m short (621 m against about 636 m, roughly 2%). The first "Begin route" step is always 0 m and 0 min by design. Present the sum as approximate, and don't derive distance from `transitTime()`, which includes queue and level-change time.
- Never parse distances out of `instruction`. That text uses feet on US-region devices.

### Why the ETA can be long

`transitTime()` includes the time to pass through security checkpoints. For a checkpoint with a live queue time in the venue's dynamic POI data, the SDK uses that time. Otherwise it uses the fixed transit time from the map data. On the demo LAX route 820 → 1060, about 30 of the 41 minutes was the Terminal 1 security checkpoint. A long ETA for a short walk is expected, not a bug. The checkpoint step is the `LLSegment` with a non-null `queueTypeID`, and its `estimatedTimeMinutes` is the queue time. Subtract it to show walking time alone.

Current location in headless routes:
- From 4.2.7, `LLNavigationPointForCurrentLocation` resolves from the last position you passed to `LLLocusMapsFragment.setCurrentLocation` for that venue.
- To route from a different position, call `navDb.setCurrentLocation(latLng: LLLatLng?, venueID: String?, levelID: String?)` on that instance. It takes precedence for that instance, and passing `null` turns current location off for that instance.
- If no position is known, the call fails with "Invalid Request".

Threading: `getDirections` and `getMultipointDirections` are synchronous. They wrap `runBlocking`, and the callback runs on the calling thread before the call returns. The first call for a venue loads the venue and nav graph. Live queue times are refreshed at most every 30 s. Use a background dispatcher for batches (venue-data-and-headless.md), and don't share one instance across threads at the same time.

Java: `new LLNavigationDatabase().getMultipointDirections(venueID, start, Arrays.asList(...), LLNavAccessibilityType.Direct, new HashMap<>(), new LLOnGetDirectionsCallback() {...})`. Read segment fields with `segment.getInstruction()`, `getDistanceMeters()` and `getEstimatedTimeMinutes()`.

## Pitfalls

- Calling `showDirections*` before the map is ready throws `IllegalStateException`.
- Expecting the headless API to drop an unresolvable stop doesn't work: since 4.2.7 it fails with "Invalid Request".
- Assuming an empty lane map means "fastest lane, including CLEAR or PreCheck" is wrong since 4.2.7. It means the general lane.
- Hard-coding lane strings risks typos. Use the `LL_*` constants, and use `globalEntry`, not `global`.
- Routing from `LLNavigationPointForCurrentLocation` with no blue dot and no `navDb.setCurrentLocation` fails.
- `segments()` text already contains formatted distances. Use `distanceMeters` and `estimatedTimeMinutes` for your own formatting.
- Summing `distanceMeters` gives a total a few metres short per leg. Label it approximate. Use `transitTime()` for total minutes, and expect it to include security queue time.
