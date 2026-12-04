# Integrations (Atrius Locator / Navigator SDK)

This file covers feeding indoor positions from the Atrius Locator SDK (also called the Navigator SDK, from BuildingOS) into the Wayfinder map, using the external-location mechanism.

Sources:
- https://docs.atrius.com/docs/integrations-1
- https://docs.atrius.com/docs/atrius-locator-sdk
- https://docs.atrius.com/docs/external-location-data
- SDK 4.2.10 source: `LLConstants.h`, `LLPositionManager.m`

> The Locator/Navigator SDK is a separate product (documented for Locator iOS SDK v4.6.1+ with Wayfinder 3.1+). Its classes are prefixed `ATR` (for example `ATRCore`, `ATRLocationManagerV3`).
>
> **They are not part of `LocusLabsSDK` and couldn't be verified here.** The download (https://buildingos.com/files/) and its docs (https://learn.buildingos.com/docs/atrius-navigator-sdk) need a login. Treat every `ATR*` name below as coming from the Atrius docs only, and check it against the Locator SDK version the user has.

## What you need from Atrius

- The Locator SDK frameworks:
  - `AtriusCore.framework` and `AtriusLocation.framework` (required)
  - `AtriusCoreSwift` and `AtriusLocationSwift` (optional Swift bridging helpers)
- A Partner UUID, an API token and an environment ID (licensing).
- A Locator site ID.
- The beacon region UUID and major range.
- A **floor mapping** from Locator floor IDs (integers) to Wayfinder floor IDs (strings).

## Flow

The docs recommend app-wide setup in the `AppDelegate`:

1. **License and configure.** Call `ATRCore.configureWithApiToken:andPartnerId:andEnvironmentId:` and `ATRCore.setCoordinatePreference:ATRGeographic`. Then create `ATRLocationManagerV3.sharedInstance` with options (for example `useCompassWithBLE = YES`), and add your delegate.
2. **Detect arrival.**
   - Monitor the venue's `CLBeaconRegion`s with your own `CLLocationManager`. This needs Always authorization, so add `NSLocationAlwaysAndWhenInUseUsageDescription`.
   - On region entry, or on `didDetermineState` returning inside, call `loadSite:` if the manager isn't already configured.
   - On region exit, call `terminate`.
3. **When the site loads** (`onSiteLoaded:withFloor:`), enable BLE: `enable:ATR_SOURCE_BLE`.
4. **On each Locator location** (`onLocationUpdate:`), map the floor and post it to Wayfinder:

```swift
// Inside your Locator delegate callback (types per the Atrius docs; verify against your Locator SDK):
func forwardToWayfinder(latitude: Double, longitude: Double, locatorFloorId: Int, lastHeading: Double?) {
    let floorLookup: [Int: String] = [1234: "<wayfinder-floor-id>"]       // your mapping table
    guard let floorId = floorLookup[locatorFloorId] else { return }
    var info: [String: Any] = [
        "latLng": LLLatLng(lat: NSNumber(value: latitude), lng: NSNumber(value: longitude))!,
        "errorRadius": NSNumber(value: 1),
        "floorId": floorId,
        "source": "PersonalNavigator",
    ]
    if let lastHeading { info["heading"] = NSNumber(value: lastHeading) }  // keep last heading
    NotificationCenter.default.post(name: NSNotification.Name(NOTIFICATION_POSITION_SENSOR_POSITION_CHANGED),
                                    object: nil, userInfo: info)
}
```

   - In the Locator docs, `location.y` is the latitude and `location.x` is the longitude, because geographic coordinates were requested.
   - `onAngleUpdate:` gives `angle.degrees`. Store it and post `NOTIFICATION_POSITION_HEADING_CHANGED` with `["heading": NSNumber(value: degrees), "source": "PersonalNavigator"]`.
5. **When the Wayfinder venue loads, switch to external positions:**

```swift
venueDatabase.loadVenueAndMap("<venueId>") { [weak self] venue, _, _, _ in
    guard let self else { return }
    self.venue = venue
    self.mapView.positionManager?.activePositioning = false
    self.mapView.positionManager?.passivePositioning = false
    NotificationCenter.default.post(
        name: NSNotification.Name(NOTIFICATION_SET_POSITIONING_SENSOR_ALGORITHM), object: nil,
        userInfo: ["positioningSensorAlgorithm": NSNumber(value: LLPositioningSensorAlgorithmExternal.rawValue)])
}
```

See `user-location-and-positioning.md` for the notification contract and rate limiting (2 Hz).

## Pitfalls

- **Posting positions without a mapped Wayfinder `floorId`.** They're ignored.
- **Posting the "External" switch before the Wayfinder venue has loaded.** It's lost.
- **Leaving `mapView.positioningEnabled = false`.** That disables external positions too, because the map then has no position manager.
- **Older docs' `onSiteLoaded` snippet called `[self.locationManager enable:ATR_SOURCE_BLE]`;** the property is `navLocationManager`. Use your Locator manager instance.
- **Beacon region monitoring without Always permission.** Region entry won't be detected in the background.
