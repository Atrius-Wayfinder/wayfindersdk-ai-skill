# Accessibility

This file covers wheelchair-accessible routing (as the default or forced), VoiceOver and WCAG support, high-contrast maps, and accessibility identifiers for UI tests.

Sources:
- https://docs.atrius.com/docs/accessibility (Accessibility Preferences)
- https://docs.atrius.com/docs/accessibility-1 (Accessibility)
- https://docs.atrius.com/docs/world-view-3
- https://docs.atrius.com/docs/ios-release-notes (3.3.10–3.3.11, 4.2.0, 4.2.6)
- SDK 4.2.10 source: `LLUserPreferences.h`, `LLDirectionsRequest.h`, `LLLocusLabs.h`, `LLMapView.h`, `LLAccessibilityIdentifier.h`

## Wheelchair-accessible routing

The directions UI has a **Direct / Accessible** toggle. Accessible routes avoid stairs and escalators, and the ETA and steps are recalculated.

To make Accessible the default:

```swift
LLUserPreferences.shared().preferWheelchairAccessibleNavigation = true    // e.g. at launch, after accountId
```

The preference persists. Users can still switch it in the UI. `LLUserPreferences.shared().purge()` clears all user preferences, including saved queue lanes.

To force accessible routes programmatically:

```swift
let request = LLDirectionsRequest(start: start, end: end)
request.forceWheelchairAccessibleRoute = true      // fails if no accessible route exists
venue.navigate(request) { path, error in /* ... */ }
// or: mapView.showMultipointDirections(request) { error in ... }
```

See `directions.md` for complete route-data code.

## Screen readers and WCAG

- **VoiceOver** is supported throughout the UI (since 3.3.11) and was improved in later releases.
- **4.2.0 achieved WCAG 2.2 Level AA conformance**, verified by an independent third-party audit. It includes:
  - keyboard navigation and focus management,
  - large text support in navigation,
  - contrast fixes,
  - announced status messages,
  - pointer support for map manipulation.
- The SDK UI needs no app code for this. Don't override `accessibilityElementsHidden` or similar on the map view.

## High contrast

| Setting | Effect |
|---|---|
| `mapView.worldViewHighContrastEnabled = true` | High-contrast World View surroundings. It's turned on automatically when iOS "Increase Contrast" is on. Only applies when `worldViewEnabled` is on (it is by default since 4.2.9). |

`LLLocusLabs.setup().showHighContrastMap` was **removed in 4.2.9** (along with its bundled theme and sprite). Delete any use and use `worldViewHighContrastEnabled`.

That's the Increase Contrast setting. Set it before showing the map.

## UI-test identifiers

`LLAccessibilityIdentifier.h` exports `accessibilityIdentifier` constants (`String`) for XCUITest:

| Constant | Element |
|---|---|
| `llAccessibilityIdentifierMapViewBackButton` | Map back button |
| `llAccessibilityIdentifierPOIViewCloseButton` | POI sheet close |
| `llAccessibilityIdentifierPOIViewPhoneView` | POI phone row |
| `llAccessibilityIdentifierPOIViewSwapButton` | POI swap button |
| `llAccessibilityIdentifierDirectionsViewCancelButton` | Directions cancel |
| `llAccessibilityIdentifierQueueSelectorNextButton` | Lane selector "next" |
| `llAccessibilityIdentifierBottomBarViewNavButton` | Bottom bar directions button |
| `llAccessibilityIdentifierBottomBarViewCancelButton` | Bottom bar cancel |
| `llAccessibilityIdentifierBottomBarViewLevelsButton` | Levels button |
| `llAccessibilityIdentifierLevelSelectorViewCloseButton` | Level selector close |

In a UI test target, either import `LocusLabsSDK` or copy the string values.

## Pitfalls

- **`forceWheelchairAccessibleRoute = true` without error handling.** Venues without an accessible path return an error.
- **Setting `preferWheelchairAccessibleNavigation` after the directions UI is already open.** It applies to the next directions request.
- **Using `showHighContrastMap`.** It no longer exists (removed in 4.2.9). Use `worldViewHighContrastEnabled`.
