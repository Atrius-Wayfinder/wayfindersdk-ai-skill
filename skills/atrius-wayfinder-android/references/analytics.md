# Analytics: automatic events and custom user properties

Covers what the SDK reports automatically, how to attach custom user properties, and the privacy rules that apply.

Sources:
- https://docs.atrius.com/docs/analytics-1
- https://docs.atrius.com/docs/getting-started-1 (allowBackup and installID)
- https://docs.atrius.com/docs/overview-5 (privacy)
- SDK 4.2.10 source: `LLConfiguration.kt` (`setAnalyticsUserPropertyString`, `resetAnalyticsUserProperties`, `analyticsServerType`), llprivate `AnalyticsEventSynchronizer.kt`, `AnalyticsEventsConstants.kt`, `BusinessLogic.isValidAnalyticsUserPropertyKey`, `Constants.ANALYTICS_USER_PROPERTIES_MAX_COUNT`

## Automatic events

The SDK queues anonymous usage events such as venue loads, map impressions, searches, directions and POI views. A WorkManager periodic job uploads them **every 15 minutes** when online. The job is scheduled as soon as `LLConfiguration.singleton.applicationContext` is set. There is no setup beyond the normal initialisation.

- Every event carries an anonymous `installID`. Keep `android:allowBackup="true"`, or back up `ll_shared_preferences_file_version_2.xml`, to preserve it across reinstalls.
- There is **no public callback** for receiving analytics events in 4.2.10. `OnAnalyticsEventListener` exists in `llpublic`, but nothing in `LLDependencyInjector` accepts it. Don't try to register one.
- Since 4.2.9 the `userPosition` event also carries `userPositionErrorRadius`: the accuracy you passed to `setCurrentLocation(latLng, levelID, horizontalAccuracyMeters)`, after the 30 m limit, or null if none was reported. This is automatic; there is no setup. Positions with an unknown level ID are ignored and aren't reported.
- Leave `LLConfiguration.analyticsServerType` alone. Its type (`AnalyticsServerType`) is in `llprivate`.

## Custom user properties

```kotlin
// After accountID is set (otherwise IllegalStateException)
LLConfiguration.singleton.setAnalyticsUserPropertyString("loyaltyTier", "gold")
LLConfiguration.singleton.setAnalyticsUserPropertyString("loyaltyTier", null)   // remove one property
LLConfiguration.singleton.resetAnalyticsUserProperties()                         // remove all
```

```java
LLConfiguration.Companion.getSingleton().setAnalyticsUserPropertyString("loyaltyTier", "gold");
LLConfiguration.Companion.getSingleton().resetAnalyticsUserProperties();
```

| Rule (enforced in 4.2.10) | Violation |
|---|---|
| Key: 1–128 characters matching `^[a-zA-Z][_a-zA-Z0-9]*$` (letter first; letters, digits, underscore) | `IllegalArgumentException` |
| Value: ≤ 128 characters, or `null` to remove | `IllegalArgumentException` |
| At most **10** properties stored | `IllegalArgumentException` |
| `accountID` must already be set | `IllegalStateException` |

- Properties persist across launches but not across reinstalls. Changes are uploaded at the next sync, within about 15 min.
- The calls block briefly because they write shared preferences and log an event. Calling them on the main thread is acceptable.
- **No personally identifying information** (names, emails, phone numbers, device identifiers) may be sent. This is contractual and a privacy requirement.

## Pitfalls

- Calling the property APIs before `accountID` is set throws.
- Keys with hyphens or spaces, or keys starting with a digit, throw.
- An 11th property throws. Reset or remove properties first.
- Sending PII violates Atrius's terms and GDPR/CCPA.
