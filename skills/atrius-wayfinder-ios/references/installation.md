# Installation

This file covers adding SDK 4.2.10 and MapLibre 6.25.0 to an app (SPM recommended, or CocoaPods, or a manual XCFramework), the Info.plist keys, build settings, imports and the account setup.

Sources:
- https://docs.atrius.com/docs/getting-started
- https://docs.atrius.com/docs/swift-package-manager
- https://docs.atrius.com/docs/sdk-sources
- https://docs.atrius.com/docs/upgrading-maplibre
- https://docs.atrius.com/docs/ios-15-minimum-in-428
- https://docs.atrius.com/docs/minimum-hardware-software-requirements
- SDK 4.2.10 source: `LocusLabs-iOS-SDK.podspec`, `LocusLabsSDK.xcodeproj` (MapLibre pin), the public `Package.swift` of `wayfinder-ios-sdk`

## Before you start

| Check | Required |
|---|---|
| App deployment target | **iOS 15.0+**. If the app must support iOS 10–14, use SDK **4.2.7** instead and keep the same steps. |
| Xcode | **16 or later**. Tested with Xcode 27. |
| Account ID | Provided by Atrius. Ask the user. `A11F4Y6SZRXH4X` is the public **demo/test** account from the docs. |
| Venue ID | Lowercase, for example `lax` (demo). Ask the user which venue or venues they need. |

## Option 1: Swift Package Manager (recommended)

SPM support was added in 4.0.8. You add **two** packages:

| Package URL | Version rule | Product to link to the app target |
|---|---|---|
| `https://github.com/Atrius-Wayfinder/wayfinder-ios-sdk` | `4.2.10` (Exact, or Up to Next Minor from 4.2.10) | `LocusLabsSDK` |
| `https://github.com/maplibre/maplibre-gl-native-distribution` | **Exact Version `6.25.0`** | `MapLibre` |

In Xcode, use File → Add Package Dependencies…, enter each URL, set the rule, and add the product to the app target.

Why both:
- The SDK package is a single binary target (`LocusLabsSDK.xcframework`) with **no declared dependencies**.
- The SDK binary links against `MapLibre` 6.25.0 (`@import MapLibre`), so the app must provide that exact version.

For an app that already uses `Package.swift`-based modules (for example a local package wrapping the map feature):

```swift
// In a Package.swift that wraps the map feature
dependencies: [
    .package(url: "https://github.com/Atrius-Wayfinder/wayfinder-ios-sdk", exact: "4.2.10"),
    .package(url: "https://github.com/maplibre/maplibre-gl-native-distribution", exact: "6.25.0"),
],
targets: [
    .target(name: "VenueMap", dependencies: [
        .product(name: "LocusLabsSDK", package: "wayfinder-ios-sdk"),
        .product(name: "MapLibre", package: "maplibre-gl-native-distribution"),
    ]),
]
```

The product names come from the SDK's public `Package.swift` and the SDK project's MapLibre product dependency. The package identity strings are SwiftPM's defaults (the last URL path component). Platforms are not declared by the SDK package, so declare `.iOS(.v15)` in your own package.

## Option 2: CocoaPods (deprecated) + MapLibre via SPM

CocoaPods is deprecated and will be removed in a future release. Use it only if the project already depends on CocoaPods.

1. Add the SDK to the `Podfile`:
   ```ruby
   platform :ios, '15.0'
   target 'YourApp' do
     use_frameworks!
     pod 'LocusLabs-iOS-SDK', '4.2.10'
   end
   ```
2. Run `pod install` and open the `.xcworkspace`.
3. In the app target's Build Settings, set **User Script Sandboxing** (`ENABLE_USER_SCRIPT_SANDBOXING`) to **No**.
4. Add MapLibre via SPM: `https://github.com/maplibre/maplibre-gl-native-distribution`, **Exact `6.25.0`**, product `MapLibre`.

   The Getting Started page still says 5.12.2 for this option. That is outdated. SDK 4.2.3+ requires 6.25.0.
5. The 4.2.10 podspec declares `ios.deployment_target = '15.0'` (the 4.2.8 podspec still said 10.0). Keep `platform :ios, '15.0'` in your Podfile.

## Option 3: Manual (XCFramework or dynamic)

1. Download either archive:
   - XCFramework (recommended): `https://dist.locuslabs.com/ios/locuslabs-ios-sdk-4.2.10-xcframework.tar.bz2`
   - Dynamic: `https://dist.locuslabs.com/ios/locuslabs-ios-sdk-4.2.10-dynamic.tar.bz2`
2. Drag the frameworks from the `xcframework` or `dynamic` folder into the project, with "Copy items if needed" checked and the correct target selected.
3. In General → Frameworks, Libraries, and Embedded Content, set them to **Embed & Sign**.
4. Add MapLibre 6.25.0, either via SPM as above or manually (see MapLibre's install docs). The Getting Started page says 5.12.2 here too, which is outdated.

## Info.plist

| Key | Value | Required? |
|---|---|---|
| `NSLocationWhenInUseUsageDescription` ("Privacy - Location When In Use Usage Description") | A user-facing reason, for example "Shows your location on the venue map." | **Yes** |
| `NSLocationAlwaysAndWhenInUseUsageDescription` | A reason | Only if you set `LLLocusLabs.setup().locationAuthorizationPermissionToRequest = .always`. The default is `.whenInUse`. |
| `BGTaskSchedulerPermittedIdentifiers` and `UIBackgroundModes` → `processing` | Your task identifier | Only for background analytics upload (see `analytics.md`) |

Raw plist snippet:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Your location is shown on the venue map to help you find your way.</string>
```

On iOS 14+, the user can grant **reduced accuracy** location. The docs recommend turning SDK positioning off in that case (`mapView.positioningEnabled = false`). See `user-location-and-positioning.md`.

## Import

```swift
import LocusLabsSDK
```

- The SDK ships as a framework module, so this works with SPM, CocoaPods (`use_frameworks!`) and manual XCFramework installs.
- The docs also describe an Objective-C bridging header containing `#import <LocusLabsSDK/LocusLabsSDK.h>` (Build Settings → Objective-C Bridging Header). You only need it if the module import isn't available in your setup, for example static linking without modules.
- Objective-C: `#import <LocusLabsSDK/LocusLabsSDK.h>`, or `@import LocusLabsSDK;`.

## Account setup (once per process)

```swift
import UIKit
import LocusLabsSDK

@main
final class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        LLLocusLabs.setup().accountId = "<ACCOUNT_ID>"   // demo/test only: "A11F4Y6SZRXH4X"
        // Optional global settings (defaults shown):
        // LLLocusLabs.setup().locationAuthorizationPermissionToRequest = .whenInUse
        // LLLogger.default().logLevel = .none        // .error/.warn/.info/.debug/.verbose while integrating
        return true
    }
}
```

Account setup rules:
- In SwiftUI, put the same line in your `App` struct's `init()`.
- `LLLocusLabs.setup()` is a **method** that returns the singleton. Objective-C uses `[LLLocusLabs setup].accountId = @"…";`.
- `LLLocusLabs.version()` returns the SDK version string. It's useful for logs and support tickets.

## Optional build settings

| Setting | When |
|---|---|
| `ENABLE_USER_SCRIPT_SANDBOXING = NO` | CocoaPods installs (docs step). |
| "Validate Workspace" = Yes | Legacy advice for Xcode 12.3+ build errors with the binary. Try it only if you hit such errors. |
| Excluded Architectures (arm64 for iOS Simulator) | **Only** for legacy Grab/Cursus compile errors. Instead, remove Grab entirely (see `migration-and-versions.md`). |

## Verify the install

1. The app builds with `import LocusLabsSDK`, and `print(LLLocusLabs.version())` should print `4.2.10`.
2. Show a map (`displaying-the-map.md`). `mapViewReady(_:)` fires, and typing `about:` in the map search bar shows the version dialog.

## Pitfalls

- **Wrong or extra MapLibre version.** Use exact 6.25.0 only. Remove any old `Mapbox` or MapLibre 5.x package first. The headers were renamed from Mapbox to MapLibre, so a leftover Mapbox link causes duplicate or missing symbol errors. Check Build Phases → Link Binary With Libraries: only `MapLibre` should be listed.
- **Deployment target below 15.0.** SDK 4.2.8 and later won't run there. Raise the target or use 4.2.7.
- **Adding `MGLMapboxMetricsEnabledSettingShownInApp`.** Older docs list it, but it's a Mapbox-era key that isn't needed with MapLibre. Don't add it. Existing apps can remove it.
- **No `accountId` before first use.** The SDK raises `NSInternalInconsistencyException`.
- **SPM dependencies are in the project but not linked.** If the products aren't linked to the app target you get `No such module 'LocusLabsSDK'` or missing MapLibre symbols at launch.
