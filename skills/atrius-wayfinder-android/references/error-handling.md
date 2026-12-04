# Error handling: failure and warning listeners, per-call callbacks, exceptions

Covers the SDK-wide failure and warning listeners, the per-call failure callbacks, and the exceptions the APIs throw directly.

Sources:
- https://docs.atrius.com/docs/error-handling
- https://docs.atrius.com/docs/fullscreen-map-2 (listener sample)
- https://docs.atrius.com/docs/upgrading-to-40-1 (custom-actions error)
- SDK 4.2.10 source: `LLDependencyInjector.kt` (`LLOnFailureListener`, `LLOnWarningListener`), `LLFailureCallback.kt`, llprivate `LLUtil.llLogFailure` / `llLogWarning`, `LLLocusMapsFragment.publicAPIWrapper`, `LLConfiguration.kt`

## Three channels

| Channel | What arrives | Thread |
|---|---|---|
| `LLDependencyInjector.singleton.onFailureListener: LLOnFailureListener?` | Errors the SDK could not recover from, mostly in the visual map. Examples: `showVenue` with no network and no cached map or map pack, a missing asset while offline, a bad custom-actions JSON. A failed route recalculation (4.2.9+, instead of freezing positioning) | Main |
| `LLDependencyInjector.singleton.onWarningListener: LLOnWarningListener?` | Recoverable problems. Examples: no Internet during a background update of an already-cached venue, a skipped malformed POI, an invalid custom-action definition from your provider. **4.2.9+:** `LLUnknownLevelException` (`levelID`, `venueID`) when `setCurrentLocation` is given a level that isn't in the venue (the position is ignored); a POI link of an unsupported type (only that link is skipped, the POI still loads; one warning per skipped link with its type and the POI ID, every time the venue's POIs load); route-deviation threshold clamp/ignore notices; "no route for the selected accessibility type" during a recalculation | Main |
| Per-call `failureCallback(throwable)` (`LLFailureCallback`, inherited by every `LLOn…Callback`) | Errors from that specific headless call, such as an unknown venue or POI or "Invalid Request" for routes | Calling thread (synchronous APIs) |

```kotlin
LLDependencyInjector.singleton.onFailureListener = object : LLOnFailureListener {
    override fun onFailure(throwable: Throwable) {
        Log.e("Wayfinder", "fatal", throwable)
        // Recover: hide/remove the LLLocusMapsFragment, show an error + retry (retry = showVenue again).
        // Consider reporting to your crash tool and to Atrius support (help@atrius.com).
    }
}
LLDependencyInjector.singleton.onWarningListener = object : LLOnWarningListener {
    override fun onWarning(throwable: Throwable) {
        Log.w("Wayfinder", "recoverable", throwable)   // no user-facing action needed; don't hide the map
    }
}
```

- These are global singletons: one listener serves all maps and all headless calls. Clear them on destroy if they capture an Activity.
- **Since 4.2.9 the SDK writes nothing to logcat** (its logging is guarded by `BuildConfig.DEBUG` of the published release AAR). Without listeners you get no signal at all and the map may stay blank. On 4.2.8 and earlier, failures reached logcat (tag `locuslabs`, "LocusMaps failure/warning stack trace").
- Distinguish the unknown-level warning with `if (throwable is LLUnknownLevelException)`; it is expected for outdoor fixes and needs no action.

## Exceptions thrown directly (not delivered to listeners)

| Call | Throws | When |
|---|---|---|
| `showPOI`, `showSearchResults`, `showDirections*`, `showMultipoint*`, `changeMapParams`, `showMarker`, `overrideMapBadge`, `setCurrentLocation`, `setPositioningEnabled` | `IllegalStateException` ("…should not be called until … PROGRESS_BAR_FRACTION_FINISH") | Called before the venue has finished loading |
| `changeMapParams` | `IllegalArgumentException` | Unknown `levelID` |
| `LLConfiguration.accountID = null` | `IllegalArgumentException` | |
| `requireAccountID()` / `requireApplicationContext()`, used internally by most APIs | `IllegalStateException` | Account ID or context not set |
| `setAnalyticsUserPropertyString` | `IllegalArgumentException` / `IllegalStateException` | Invalid key or value, more than 10 properties, no accountID |
| `LLPOI.isQueueTimeDynamic`, deprecated `LLPOI.queueTime` | `IllegalArgumentException` | POI has no dynamic queue data |

Headless database calls catch their own exceptions and report them through `failureCallback`. They do not throw.

## Known spurious failure (seen in 4.2.8; the 4.2.9 and 4.2.10 changelogs don't mention a fix, so keep the guard)

When the map fragment's view is laid out before the venue has finished initialising, which happens in normal hosting (Views and Compose), the SDK reports
`kotlin.UninitializedPropertyAccessException: lateinit property llState has not been initialized` to `onFailureListener`. It comes from a layout listener (`MyLocationButtonViewController.initBottomSheetAwarePlacement` → `llLogFailure`). It is **harmless**: the map loads normally afterwards. Do not show a fatal error for it:

```kotlin
LLDependencyInjector.singleton.onFailureListener = object : LLOnFailureListener {
    override fun onFailure(throwable: Throwable) {
        // seen in 4.2.8: spurious, harmless report during early layout; the map still loads
        if (throwable is UninitializedPropertyAccessException && throwable.message?.contains("llState") == true) return
        showMapError(throwable)
    }
}
```

An app that treats every `onFailure` before map-ready as fatal will show its error screen even though the venue would have loaded.

## Recommended recovery pattern

1. Show a loading UI until `PROGRESS_BAR_FRACTION_FINISH`.
2. On `onFailure` before map-ready (except the known spurious `llState` report above), replace the map with an error view and a Retry button. Retry calls `showVenue(...)` again; it is re-entrant.
3. On `onFailure` after map-ready, log it. Only tear down the map if it is unusable.
4. On `onWarning`, log only.
5. Offline first launch: check `LLVenueDatabase.isVenueAvailableOnDevice` and connectivity before showing the map, or ship a map pack.

## Diagnostics

- Type `about:` in the map search bar or tap the Atrius logo to see the SDK version and the local and server map versions. Screenshot this for support.
- `LLConfiguration.singleton.doLogHTTP = true` / `doLogMapbox = true` were the verbose-logging switches. Since 4.2.9 the published AAR contains no `android.util.Log` calls, so expect no SDK logcat output from them either (inference from `BuildConfig.DEBUG` guards; not tested).
- Fixed in 4.2.9: the SDK's consumer ProGuard rules used to strip `Log.d/e/i/w` from the whole app in minified builds (installation.md). On 4.2.8, route errors through a crash reporter, not `Log`.

## Pitfalls

- Not setting `onFailureListener` leaves you with a blank map and no signal.
- Treating warnings as fatal and hiding the map unnecessarily.
- Calling visual APIs from a button before map-ready causes an uncaught `IllegalStateException`. Gate the button on readiness.
- Expecting `try/catch` around `showVenue` to catch load failures: loading is asynchronous, and failures arrive at `onFailureListener`.
