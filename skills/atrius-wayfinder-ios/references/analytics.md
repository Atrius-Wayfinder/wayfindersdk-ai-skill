# Analytics

This file covers the SDK's automatic analytics, up to 10 custom user properties, the install ID, and making sure unsent events are uploaded via a background task.

Sources:
- https://docs.atrius.com/docs/analytics
- https://docs.atrius.com/docs/overview-2 (privacy)
- https://docs.atrius.com/docs/grab-migration-guide (ordering events)
- SDK 4.2.10 source: `LLLocusLabs.h/.m`

## Automatic behaviour

- The SDK records anonymous usage events (map loads, searches, POI views, navigation, positions and so on). No personally identifying information is collected.
- Events are uploaded about **every 5 minutes** while the device is online, the app is active and the SDK is loaded.
- Ordering taps (Order Online) are reported as external-action events with `actionType` `"mobileordering"`, which replaced `"grab"` in 4.2.1.
- `accountId` must be set. Analytics APIs called without it are ignored and logged as errors.

## Custom user properties

```swift
LLLocusLabs.setup().setAnalyticsUserProperty("gold", forName: "loyaltyTier")
LLLocusLabs.setup().setAnalyticsUserProperty(nil, forName: "loyaltyTier")   // nil removes it
LLLocusLabs.setup().resetAnalyticsUserProperties()                          // clear all
```

| Rule | Value |
|---|---|
| Max properties | 10 |
| Name | 1–128 alphanumeric characters or underscores, starting with a letter |
| Value | Up to 128 characters. `nil` removes the property. |
| Persistence | Kept across launches, but not across reinstalls. Changes are reported immediately. |
| **PII** | **Forbidden.** Never send names, emails, device IDs and so on. |

Spellings:
- Swift: `setAnalyticsUserProperty(_:forName:)`
- Objective-C: `[[LLLocusLabs setup] setAnalyticsUserPropertyString:@"gold" forName:@"loyaltyTier"]`
- The Swift spelling `setAnalyticsUserPropertyString(_:key:)` from older docs **doesn't exist**.

`LLLocusLabs.setup().installId` (`String`) is the analytics install identifier for the current `accountId`. Replace the deprecated `idfa` property and `LLVenueDatabase.getInstallId(_:)` with it.

## Background upload of unsent events (optional)

1. In Signing & Capabilities → Background Modes, enable **Background processing**.
2. In Info.plist, add `BGTaskSchedulerPermittedIdentifiers` (an array) containing your identifier, for example `com.myapp.ll_analytics_reporting`.
3. Register the task at launch, schedule it when the app goes to the background, and send the events:

```swift
import UIKit
import BackgroundTasks
import LocusLabsSDK

enum WayfinderAnalyticsSync {
    static let taskId = "com.myapp.ll_analytics_reporting"   // must match Info.plist

    /// Call from application(_:didFinishLaunchingWithOptions:) (before it returns).
    static func register() {
        BGTaskScheduler.shared.register(forTaskWithIdentifier: taskId, using: nil) { task in
            LLLocusLabs.setup().sendAllAnalyticsEvents { error in
                if error != nil { schedule() }                 // retry later
                task.setTaskCompleted(success: error == nil)
            }
        }
    }

    /// Call when the app enters the background (sceneDidEnterBackground / applicationDidEnterBackground).
    static func scheduleIfNeeded() {
        LLLocusLabs.setup().anyAnalyticsEvents(toSend: { anyToSend, error in
            if let error { print("Analytics check failed:", error); return }
            if anyToSend { schedule() }
        })
    }

    static func schedule() {
        let request = BGProcessingTaskRequest(identifier: taskId)
        request.requiresNetworkConnectivity = true
        do { try BGTaskScheduler.shared.submit(request) }
        catch { print("Couldn't schedule analytics sync:", error) }
    }
}
```

| API (Swift) | Notes |
|---|---|
| `LLLocusLabs.setup().anyAnalyticsEvents(toSend: (Bool, Error?) -> Void)` | Checks for unsent events. |
| `LLLocusLabs.setup().sendAllAnalyticsEvents(_ callback: ((Error?) -> Void)? = nil)` | Uploads everything. The callback gets `nil` on success. |

## Pitfalls

- **Copying older docs' Swift analytics sample.**
  - It calls `task.setTaskCompleted(success: error != nil)`, which is inverted. Use `error == nil`.
  - It uses the nonexistent `setAnalyticsUserPropertyString(_:key:)`.
  - It writes `LLLocusLabs.setup.anyAnalyticsEvents` without `()`.
  - It has a malformed closure, `[self] task in {`.
- **Registering the BGTask after launch finishes.** iOS requires it before `didFinishLaunching` returns.
- **Sending PII in custom properties.** It's a contractual and privacy violation.
- **Calling analytics APIs before `accountId` is set.** The calls are ignored.
