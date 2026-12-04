# Troubleshooting, FAQ, privacy and support

This file covers diagnosing common integration failures, the official FAQ answers, security and privacy facts, logging, and how to get support.

Sources:
- https://docs.atrius.com/docs/faq-3
- https://docs.atrius.com/docs/help-desk
- https://docs.atrius.com/docs/support-4
- https://docs.atrius.com/docs/sdk-map-update-process
- https://docs.atrius.com/docs/security-policy
- https://docs.atrius.com/docs/overview-2
- https://docs.atrius.com/docs/security-privacy-faq
- SDK 4.2.10 source: `LLLocusLabs.m`, `LLVenueDatabase.m`, `LLLogger.h`, `LLPositionManager.m`

## Diagnostics first

1. **Turn on SDK logging** while integrating:
   ```swift
   LLLogger.default().logLevel = .debug          // .none (default), .error, .warn, .info, .debug, .verbose
   LLLogger.default().logTopics = .allTopics     // or .positioning / .loading / .analytics / .mapRendering
   LLLogger.default().logMessagePrefix = "[Wayfinder] "
   ```
2. **Open the `about:` dialog.** Type `about:` in the map's search bar, or tap the Atrius logo. It shows the SDK version, the venue, and the local and server map versions. It needs `presentingController(for:for:)`.
3. **Log `LLLocusLabs.version()`** and the `venueLoadFailed` message.

## Symptom → cause → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| Crash: `NSInternalInconsistencyException` "You must set LLLocusLabs.setup.accountId…" | `accountId` not set before the first SDK use | Set it at launch. |
| Map stays blank or "Loading map…" forever; `venueLoadFailed` fires | Wrong account or venue ID, an uppercase venue ID, or no network on first load. The SDK never dismisses its loading overlay after a failure | Use a lowercase venue ID and the correct account. Check the network, or bundle a map pack. In `venueLoadFailed`, show an error and close or retry (the overlay will not go away by itself). Log the `message`. |
| `loadVenueAndMap` completion never called | The load failed (only the delegate is told), or the database or delegate was deallocated | Implement `venueDatabase(_:venueLoadFailed:code:message:)`. Keep strong references. |
| "Using loadVenueAndMap: method when LLVenueDatabase was initiated with no LLMapView is not supported" in the log | Created with `LLVenueDatabase()` | Use `LLVenueDatabase(mapView:)`. |
| "Using loadVenue: method when LLVenueDatabase was initiated with LLMapView…" | Called the headless load on a map database | Use `loadVenueAndMap`, or a separate `LLVenueDatabase()`. |
| `showPoi`, `mapCenter` or search do nothing | Called before `mapViewReady` | Move the calls into `mapViewReady(_:)`. |
| Delegate method never called | Typo in the signature, the delegate wasn't set, or the delegate was deallocated (`weak`) | Copy the exact signatures from this skill. Keep the object alive. |
| No alerts, no `about:` dialog, no navigation disclaimer | `presentingController(for:for:)` not implemented | Return the hosting view controller. |
| Build errors or missing symbols around MapLibre or Mapbox | Wrong MapLibre version, or old Mapbox still linked | Use exact MapLibre 6.25.0 only. See `installation.md`. |
| `No such module 'LocusLabsSDK'` | The package product isn't linked to the target | Add `LocusLabsSDK` to the target's frameworks. |
| CocoaPods build fails in a script phase | User Script Sandboxing | Set `ENABLE_USER_SCRIPT_SANDBOXING = NO`. |
| Grab/Cursus compile errors | Legacy Grab integration | Remove Grab (`migration-and-versions.md`). The old workaround of excluding arm64 for the Simulator isn't needed after removal. |
| Custom theme disappears | `darkMode` set after the theme | Use `setDarkMode(_:theme:)`. |
| Custom marker not shown | Missing or unresolvable `iconUrl`, a bad `floorId`, `map` not set, or it's on another floor | See `markers-and-icons.md`. |
| "…architectures (Intel 64-bit) include none that iPhone … can execute (arm64)" on an Apple Silicon simulator | Old Mapbox-era workaround `EXCLUDED_ARCHS[sdk=iphonesimulator*] = arm64` in the target's build settings | Remove that setting. SDK 4.2.10 and MapLibre 6.25.0 both ship arm64 simulator slices |
| Swift: "value of optional type 'LLMapView?' must be unwrapped" | The `init!` initializers infer an Optional | Annotate the type, or use `LLMapView!` properties. |
| Swift 6 warnings: "main actor-isolated … referenced from a Sendable closure" | Imported `@Sendable` completion blocks | Wrap the body in `MainActor.assumeIsolated { }` (the SDK calls back on main), or use the `async` overloads. |

## Blue dot not showing (FAQ)

1. You must be **in a venue with positioning**: beacons, Apple indoor positioning or another service.
2. Wi-Fi, Bluetooth and Location Services must be on.
3. Settings → Privacy → Location Services → your app must be set to "While Using the App" or "Always".
4. `NSLocationWhenInUseUsageDescription` must be present, and `mapView.positioningEnabled` must be `true`.
5. On iOS 14+ with **reduced accuracy**, the docs recommend `positioningEnabled = false`.
6. If it still doesn't work, send support a screenshot of the `about:` dialog.

For Apple indoor positioning, the SDK displays whatever Apple's positioning reports. Inaccuracy usually means the venue needs an Apple re-survey (Apple Indoor Survey app, register.apple.com/indoor) after Wi-Fi or structural changes.

You can't use Xcode's location simulation for the blue dot. Use the SDK simulation (`user-location-and-positioning.md`).

## FAQ (condensed)

- **Technical support or an account ID?** Email help@atrius.com. Responses typically come within 24 hours.
- **Sample code doesn't work?** First check that the doc version matches your SDK version. Several doc samples contain known errors, listed in each reference file's pitfalls.
- **How do I center the map on a whole terminal?** Use the terminal's POI: `position` for the center and `radius` for `mapRadius`.
- **Is the SDK thread-safe?** Yes, but UI-affecting calls must be made on the main thread.
- **Do I need a map to use `LLVenueDatabase`?** No. Use headless mode: `LLVenueDatabase()`, which is the same as Objective-C `[LLVenueDatabase venueDatabase]`, plus `loadVenue`.
- **How big is the SDK?**
  - The docs say about 13 MB unpacked, plus the map renderer. The App Clips page says about 18 MB compiled.
  - Map packs add 5–10 MB per venue.
  - These figures are from older docs. Measure your own build.
- **How do I preload a map?** Create a small invisible map, load it, and remove it after it's ready. The cache then speeds up the real display.
- **How do I check map freshness?** Compare "Local Ver" and "Server Ver" in `about:`. Updates download automatically in the background.

## Map issues (support procedure)

1. Open the map and type `about:` (or tap the Atrius logo). Screenshot the dialog.
2. Email help@atrius.com with the screenshot, the venue ID, the SDK version, the device and iOS version, and a description of the issue.

## Security and privacy facts

- The SDK collects **anonymous** usage analytics: SDK version, OS, and app activity and usage. **It doesn't collect PII.** Never send PII through analytics properties.
- It complies with GDPR and CCPA. See the Acuity Brands privacy policy: https://www.acuitybrands.com/privacy-policy
- **Location:**
  - The SDK asks for location permission (When In Use by default).
  - It doesn't track location in the background, apart from a second or two when the app goes to the background.
  - It meets Apple's iOS 14+ privacy requirements.
- Cached venue files are written with file protection (4.2.3+).
- The SDK includes privacy manifest entries (for example FMDB, since 4.0.1). Still review your app's own privacy manifest and App Store privacy labels for location and analytics usage.
