# Theming and UI: colors, fonts, theme keys, dark mode, UI visibility options

Covers customising the SDK's UI colours and font sizes and weights through JSON theme files, dark mode, and the configuration flags that show or hide UI.

Sources:
- https://docs.atrius.com/docs/theming-3
- https://docs.atrius.com/docs/ui-customization-1
- https://docs.atrius.com/docs/changing-fonts-1
- https://docs.atrius.com/docs/changing-colors-1
- https://docs.atrius.com/docs/dark-mode-1
- https://docs.atrius.com/docs/theme-keys-1
- https://docs.atrius.com/docs/upgrading-to-40-1 (theme migration)
- SDK 4.2.10 source: `LLConfiguration.kt`; llprivate `LLViewModel.loadLLUITheme`, `DataTransformationLogic.parseLLUIThemeJson`; SDK assets `locuslabs/lluithemes/default.json` and `dark.json`

## What can be customised

| Area | How |
|---|---|
| UI colours (text, buttons, backgrounds, status chips) | JSON theme `colors` |
| UI font **weight and size** | JSON theme `fonts`. The font **family** cannot be changed |
| Map fill and stroke colours, and map label fonts | Not from the app. Atrius changes them server-side (help@atrius.com) |
| UI icons | Supply replacement images using Atrius's naming and size specs; work with Atrius |
| Visibility of controls | `LLConfiguration` flags (table below) |

## Custom light theme

1. Copy the **complete** default theme below into `src/main/assets/locuslabs/LLCustomTheme.json` and change only the values you need. **Every key in `colors` and `fonts` must be present.** The SDK reads each key from this file without a fallback, so a missing key fails the venue load. Prefer changing the `global*` keys for consistency.
2. Point the SDK at it **before `showVenue`**. The theme is read while the venue loads.

```kotlin
LLConfiguration.singleton.llUIThemeDefaultFilePathRelativeToAssetsDir = "locuslabs/LLCustomTheme.json"
```

```java
LLConfiguration.Companion.getSingleton().setLlUIThemeDefaultFilePathRelativeToAssetsDir("locuslabs/LLCustomTheme.json");
```

Default theme (4.2.8 `default.json`; values verified in source):

```json
{
  "colors": {
    "globalPrimary": "#2266DD",
    "globalPrimaryText": "#333333",
    "globalPrimaryButton": "#2266DD",
    "globalPrimaryButtonHover": "#124CB1",
    "globalPrimaryButtonText": "#FFFFFF",
    "globalSecondary": "#888888",
    "globalSecondaryText": "#666666",
    "globalSecondaryButton": "#EBEBEB",
    "globalSecondaryButtonHover": "#D9D9D9",
    "globalSecondaryButtonText": "#092ED0",
    "globalBackground": "#FFFFFF",
    "globalOverlay": "#000000",
    "mapNavBackground": "#333333",
    "mapNavText": "#FFFFFF",
    "mapNavSearchResults": "#CA4800",
    "mapNavSearchResultsText": "#FFFFFF",
    "widgetBackground": "#F9F9F9",
    "widgetText": "#333333",
    "widgetIcons": "#333333",
    "myLocationPrimaryButton": "#2266DD",
    "myLocationPrimaryButtonHover": "#124CB1",
    "statusWaitTimeBackground": "#E52727",
    "statusWaitTimeText": "#FFFFFF",
    "statusOnTimeAndOpenBackground": "#219653",
    "statusOnTimeAndOpenText": "#FFFFFF",
    "statusClosedDepartedArrivedOccupiedBackground": "#EBEBEB",
    "statusClosedDepartedArrivedOccupiedText": "#333333",
    "statusSuccessBackground": "#00662B"
  },
  "fonts": {
    "H1_Regular": { "fontWeight": "normal", "fontSize": "20sp" },
    "H1_Medium":  { "fontWeight": "500",    "fontSize": "20sp" },
    "H2_Light":   { "fontWeight": "300",    "fontSize": "17sp" },
    "H2_Regular": { "fontWeight": "normal", "fontSize": "17sp" },
    "H2_Medium":  { "fontWeight": "500",    "fontSize": "17sp" },
    "H2_Bold":    { "fontWeight": "bold",   "fontSize": "17sp" },
    "H3_Regular": { "fontWeight": "normal", "fontSize": "15sp" },
    "H3_Medium":  { "fontWeight": "500",    "fontSize": "15sp" },
    "H3_Bold":    { "fontWeight": "bold",   "fontSize": "15sp" },
    "H4_Regular": { "fontWeight": "normal", "fontSize": "14sp" },
    "H4_Medium":  { "fontWeight": "500",    "fontSize": "14sp" },
    "H5_Regular": { "fontWeight": "normal", "fontSize": "13sp" },
    "H5_Medium":  { "fontWeight": "500",    "fontSize": "13sp" },
    "H6_Regular": { "fontWeight": "normal", "fontSize": "12sp" },
    "H6_Medium":  { "fontWeight": "500",    "fontSize": "12sp" }
  }
}
```

Older versions of the Theme Keys page showed `globalSecondary #999999`, `globalSecondaryButtonText #2266DD` and `statusSuccessBackground #229653`. The 4.2.8 defaults differ (`#888888`, `#092ED0`, `#00662B`) because of contrast fixes. Use the values above.

Value formats:
- Colours: `#RRGGBB` or `#AARRGGBB` (Android `Color.parseColor`).
- `fontWeight`: `"normal"`, `"bold"`, or a numeric weight string such as `"300"` or `"500"`. Numeric weights apply on API 28+ only; on older devices they fall back to normal.
- `fontSize`: a number with an optional `sp` suffix.

Key usage examples from the docs: `H2_Regular` is the search bar text, and `globalPrimaryText` is the primary text including the search field.

## Dark mode

```kotlin
// before showVenue
LLConfiguration.singleton.darkMode = true
// optional: custom dark overrides (partial file allowed)
LLConfiguration.singleton.llUIThemeDarkFilePathRelativeToAssetsDir = "locuslabs/LLCustomThemeDark.json"
```

```java
LLConfiguration.Companion.getSingleton().setDarkMode(true);
LLConfiguration.Companion.getSingleton().setLlUIThemeDarkFilePathRelativeToAssetsDir("locuslabs/LLCustomThemeDark.json");
```

- With `darkMode = true`, every key in the dark file **overrides** the same key in the light (default) file. The dark file may be partial. The SDK's built-in `dark.json` contains only a `colors` subset.
- The UI theme is read at `showVenue`. Toggling `darkMode` while a map is live restyles **World View only** (4.2.8). Reload the venue (`showVenue`) to restyle the UI.
- `darkMode` does not follow the system setting. Your app decides, for example by checking `resources.configuration.uiMode and Configuration.UI_MODE_NIGHT_MASK`.

## UI visibility and behaviour flags (`LLConfiguration.singleton`; global; set before `showVenue`)

| Property | Default | Effect |
|---|---|---|
| `hideMapControls` | `false` | Hides search, navigation input, level selector, and the follow-me button unless `hideFollowMeModeButton` is set |
| `hideFollowMeModeButton: Boolean?` | `null` | 4.2.8+. `null` follows `hideMapControls`. `false` keeps the button, `true` hides it |
| `hideDirectionsSummaryControls` | `false` | Hides the summary's Go/Steps sheet and, since 4.2.7, the route-guidance bar and Previous/Next/Edit/End sheet |
| `hideDirectionsSummaryAccessibilityControls` | `false` | Hides the Direct/Accessible toggle |
| `disableBookParkingPOIButtons` | `false` | Hides "Reserve parking" buttons on parking POIs |
| `preventInitialPanAndZoom` | `false` | See map-interactivity.md |
| `preventInfinitelyRepeatingAnimations` | `false` | For UI tests (Espresso idling) |
| `doShowAboutOnShake` | `false` | Shake the device to open the About/version dialog |
| `doLogMapbox`, `doLogHTTP` | `false` | Verbose MapLibre and HTTP logging switches, for debugging only. The published AAR writes nothing to logcat since 4.2.9 |
| `enableWorldView`, `worldViewHighContrast`, … | see custom-actions-and-deep-linking.md#world-view | |
| `assetStage` | `"PROD"` | **Do not change** unless Atrius tells you to |

Per-instance: `LLLocusMapsFragment.setShowQueueSelectionUI(Boolean)` shows or hides the security-lane picker.

Edge-to-edge layouts are supported since 4.2.0. The SDK applies insets to its sheets.

## Pitfalls

- A partial light theme file fails the venue load because a key is missing. Start from the full default.
- Changing `darkMode` or the theme path after `showVenue` has no UI effect until the next `showVenue`.
- Trying to change the font family isn't possible. Only weight and size can change.
- Trying to recolour the map itself through the UI theme won't work; that is done server-side by Atrius.
- `LLConfiguration` is global, so every map instance shares the theme and flags.
- `analyticsServerType` is a public property whose type is in `llprivate`. Don't touch it.
