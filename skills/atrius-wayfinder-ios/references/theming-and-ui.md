# Theming and UI customization

This file covers changing the SDK UI's fonts and colors with `LLThemeBuilder`, the complete list of theme keys, dark mode with custom themes, overriding SDK images, high-contrast maps, and what can't be changed from the app.

Sources:
- https://docs.atrius.com/docs/theming-2
- https://docs.atrius.com/docs/ui-customization
- https://docs.atrius.com/docs/changing-fonts
- https://docs.atrius.com/docs/changing-colors
- https://docs.atrius.com/docs/theme-keys
- https://docs.atrius.com/docs/dark-mode
- https://docs.atrius.com/docs/design-guide
- https://docs.atrius.com/docs/localized-fonts
- SDK 4.2.10 source: `LLTheme.h/.m`, `LLThemeBuilder.h/.m`, `LLMapView.h/.m`, `LLConfiguration.h/.m`, `LLLocusLabs.h`, `themes/default.json`, `themes/dark.json`

## What you can customize

| Area | How |
|---|---|
| SDK UI fonts and colors (search bar, sheets, directions, buttons and so on) | `LLThemeBuilder` → `mapView.theme` (this file) |
| SDK UI icons and images | Supply same-named images through `LLConfiguration.shared().assetsOverrideBundle` |
| Map colors, map fonts and map labels (fill, stroke) | **Not from the app.** Done server-side by Atrius (contact help@atrius.com). |
| Dark mode | `mapView.darkMode` / `mapView.setDarkMode(_:theme:)` |

To see which UI elements each key affects, use the Figma design guide: https://www.figma.com/file/dV9gl9xLVbUxPxmJ19wjVm/Theming-Documentation?node-id=145%3A6167

## Applying a theme

```swift
func applyTheme(to mapView: LLMapView) {
    let builder = LLThemeBuilder(theme: LLTheme.default())       // start from the default (or LLTheme.dark())
    if let font = UIFont(name: "AmericanTypewriter", size: 16) {
        builder.setProperty("fonts.H2_Regular", value: font)       // search bar placeholder etc.
        builder.setProperty("fonts.H3_Semibold", value: font)      // action bar text etc.
    }
    builder.setProperty("colors.globalSecondaryText", value: UIColor.orange)   // search bar icons
    builder.setProperty("colors.globalPrimaryText", value: UIColor.gray)       // action bar item text
    builder.setProperty("colors.globalPrimary", value: UIColor.systemIndigo)
    mapView.theme = builder.theme
}
```

- Set it **after creating the map view and before `loadVenueAndMap`** to avoid visual changes during loading. Themes and dark mode can also be changed at any time while the map is showing (confirmed in 4.2.8); the SDK UI restyles immediately. The header's "only reflected if set before `mapViewReady`" note is outdated.
- Recommended practice is to change only the **global** `colors.*` and `fonts.*` keys. Component keys refer to them (`"@colors.globalPrimary"`), and references are resolved when values are read, so one global change updates every element that uses it.
- `LLThemeBuilder` API:
  - `LLThemeBuilder(theme: LLTheme?)`
  - `setProperty(_ key: String, value: NSObject) -> LLThemeBuilder`. It returns the builder, so calls can be chained. Ignoring the result is fine.
  - `loadProperties(from: LLTheme) -> LLThemeBuilder`
  - `theme: LLTheme` (read-only)
- Value types: `UIColor` for colors, `UIFont` for fonts (font keys hold name and size together), `NSNumber` for sizes, radii and alphas, and `NSString`.
- `LLTheme` API:
  - `LLTheme.default()` and `LLTheme.dark()` (Objective-C: `defaultTheme` / `darkTheme`)
  - `LLTheme(fromPath:)` loads a JSON theme in the same format as the key tree below
  - getters `getPropertyAsColor(_:)`, `getPropertyAsFont(_:)`, `getPropertyAsNumber(_:)`, `getPropertyAs(_:)` (string), `getPropertyAsDictionary(_:)`, `getProperty(_:)`
- `mapView.theme` merges your theme over `LLTheme.default()`. Keys you don't set keep their default values.

Custom fonts must be registered in the app as usual (`UIAppFonts` in Info.plist plus the font file). Then use `UIFont(name:size:)`. You can't change the font of the map itself from the app.

## Dark mode with custom themes

`mapView.darkMode = true` swaps in `LLTheme.dark()`, and `false` swaps in `LLTheme.default()`. Either way, **your custom theme is discarded**. With custom themes, always use `setDarkMode(_:theme:)`:

```swift
func lightTheme() -> LLTheme {
    let b = LLThemeBuilder(theme: LLTheme.default())
    b.setProperty("colors.globalPrimary", value: UIColor.systemIndigo)
    return b.theme
}
func darkTheme() -> LLTheme {
    let b = LLThemeBuilder(theme: LLTheme.dark())
    b.setProperty("colors.globalPrimary", value: UIColor.systemTeal)
    return b.theme
}

func updateAppearance() {
    let dark = traitCollection.userInterfaceStyle == .dark
    mapView.setDarkMode(dark, theme: dark ? darkTheme() : lightTheme())
}
```

- `darkMode` also switches the map rendering to dark colors.
- World View follows it too (since 4.2.8).
- Call `updateAppearance()` from `viewDidLoad` (before loading) and from `traitCollectionDidChange(_:)`. On iOS 17+, use `registerForTraitChanges`. In SwiftUI, call it from `updateUIViewController` when `colorScheme` changes.

## Overriding SDK images

Set `LLConfiguration.shared().assetsOverrideBundle = Bundle.main`, or a dedicated bundle. The SDK looks there first for its images and falls back to its own bundle for anything missing. Images must use the SDK's names; ask Atrius for the naming and size specifications.

## High-contrast map

`LLLocusLabs.setup().showHighContrastMap` was removed in 4.2.9. For high-contrast surroundings, see `worldViewHighContrastEnabled` (`custom-actions-and-deep-linking.md`).

## Global keys

### `colors.*`

| Key | Default | Dark | Typical use |
|---|---|---|---|
| `globalPrimary` | `#2266DD` | `#226699` | Accent and selection |
| `globalPrimaryText` | `#333333` | `#DBDBDB` | Main text |
| `globalPrimaryButton` | `#2266DD` | `#226699` | Primary buttons |
| `globalPrimaryButtonHover` | `#124CB1` | `#407ADE` | Primary pressed |
| `globalPrimaryButtonText` | `#FFFFFF` | `#FFFFFF` | |
| `globalSecondary` | `#999999` | `#666666` | |
| `globalSecondaryText` | `#666666` | `#C9C9C9` | Secondary text, search bar icons |
| `globalSecondaryButton` | `#EBEBEB` | `#1C2533` | |
| `globalSecondaryButtonHover` | `#D9D9D9` | `#323F54` | |
| `globalSecondaryButtonText` | `#2266DD` | `#226699` | |
| `globalBackground` | `#FFFFFF` | `#000000` | Sheets and lists |
| `globalOverlay` | `#000000` | `#33323A` | Dimming overlays |
| `mapNavBackground` / `mapNavText` | `#333333` / `#FFFFFF` | `#226699` / `#FFFFFF` | Toasts, nav bar |
| `mapNavSearchResults` / `mapNavSearchResultsText` | `#CA4800` / `#FFFFFF` | same | |
| `mapNavEndRoute` / `mapNavEndRouteHighlight` | `#E52727` / `#a81d1d` | inherits | End-route button (source only) |
| `widgetBackground` / `widgetText` / `widgetIcons` | `#F9F9F9` / `#333333` / `#333333` | `#111720` / `#FFFFFF` / `#FFFFFF` | Directions widgets |
| `myLocationPrimary` | `#2266DD` | `#226699` | Blue-dot button |
| `statusWaitTimeBackground` / `statusWaitTimeText` | `#E52727` / `#FFFFFF` | inherits | Queue time badges |
| `statusOnTimeAndOpenBackground` / `statusOnTimeAndOpenText` | `#219653` / `#FFFFFF` | inherits | Open badges |
| `statusClosedDepartedArrivedOccupiedBackground` / `…Text` | `#EBEBEB` / `#333333` | inherits | Closed badges |
| `statusOpenSensorBackground` / `statusOpenSensorText` | `#2F9C5D` / `#FFFFFF` | inherits | Sensor open (source only) |
| `statusClosedSensorBackground` / `statusClosedSensorText` | `#D8D8D8` / `#333333` | inherits | Sensor closed (source only) |

### `fonts.*`

Each font key holds a font name and size together. Set a `UIFont`.

| Key | Default |
|---|---|
| `H1_Regular`, `H1_Semibold` | SF Pro Text 20 |
| `H2_Light`, `H2_Regular`, `H2_Medium`, `H2_Semibold`, `H2_Bold` | SF Pro Text 17 |
| `H3_Light`, `H3_Regular`, `H3_Medium`, `H3_Semibold` | SF Pro Text 15 |
| `H4_Regular`, `H4_Medium`, `H4_Semibold` | SF Pro Text 14 |
| `H5_Medium` | SF Pro Text 12 |

## Component keys (complete list from 4.2.10 `themes/default.json`)

Each line gives the prefix and the leaf keys beneath it. Join them with a dot, for example `MapView.POIView` + `HeaderView.Title.font` gives `"MapView.POIView.HeaderView.Title.font"`. A key ending in `.alpha` overrides the alpha of the color key it's attached to.

Keys added to the Theme Keys page in October 2026 (missing from older copies):
- `colors.mapNavEndRoute*`, `colors.status*Sensor*`
- `MapView.RouteGuidanceView.EndRouteButton*`, `MapView.RouteGuidanceView.NextPrevButton*`
- `MapView.POIView.HeaderView.SensorOpen*` / `SensorClosed*`
- `MapView.LevelsMenu.closeButton`

- `buttons.Primary`: `cornerRadius`, `backgroundColor`, `highlightedBackgroundColor`, `disabledBackgroundColor`, `disabledBackgroundColor.alpha`, `Title.font`, `Title.textColor`, `Title.disabledTextColor`, `Title.disabledTextColor.alpha`, `Icon.tintColor`, `Icon.disabledTintColor`, `Icon.disabledTintColor.alpha`
- `buttons.Secondary`: `cornerRadius`, `backgroundColor`, `highlightedBackgroundColor`, `selectedBackgroundColor`, `Title.font`, `Title.textColor`, `Title.disabledTextColor`, `Title.disabledTextColor.alpha`, `Title.selectedTextColor`, `Icon.tintColor`, `Icon.disabledTintColor`, `Icon.disabledTintColor.alpha`, `Icon.selectedTintColor`
- `views.POIBookingOpenBadge`: `backgroundColor`, `Title.font`, `Title.textColor`
- `views.POIBookingOccupiedBadge`: `backgroundColor`, `Title.font`, `Title.textColor`
- `MapView.DirectionsView`: `backgroundColor`, `fieldsBackgroundColor`, `fieldsBackgroundColor.alpha`, `Title.font`, `Title.textColor`, `CancelButton.font`, `CancelButton.textColor`, `StartField.Label.font`, `StartField.Label.textColor`, `StartField.Label.textColor.alpha`, `StartField.Text.font`, `StartField.Text.textColor`, `EndField.Label.font`, `EndField.Label.textColor`, `EndField.Label.textColor.alpha`, `EndField.Text.font`, `EndField.Text.textColor`, `ReverseButton.backgroundColor`, `ReverseButton.tintColor`, `RouteSelector.cornerRadius`, `RouteSelector.backgroundColor`, `RouteSelector.backgroundColor.alpha`, `RouteSelector.selectedBackgroundColor`, `RouteSelector.Button.Title.font`, `RouteSelector.Button.Title.textColor`, `RouteSelector.Button.Title.selectedTextColor`, `RouteSelector.Button.Icon.tintColor`, `RouteSelector.Button.Icon.selectedTintColor`, `ResultsTable.backgroundColor`, `ResultsTable.backgroundColor.alpha`, `ResultsTable.POI.backgroundColor`, `ResultsTable.POI.selectedBackgroundColor`, `ResultsTable.POI.selectedBackgroundColor.alpha`, `ResultsTable.POI.Title.font`, `ResultsTable.POI.Title.textColor`, `ResultsTable.POI.Detail.font`, `ResultsTable.POI.Detail.textColor`, `ResultsTable.POI.Distance.font`, `ResultsTable.POI.Distance.textColor`, `ResultsTable.POI.POIBookingOpenBadge`, `ResultsTable.POI.POIBookingOccupiedBadge`, `ResultsTable.SearchSuggestion.backgroundColor`, `ResultsTable.SearchSuggestion.selectedBackgroundColor`, `ResultsTable.SearchSuggestion.selectedBackgroundColor.alpha`, `ResultsTable.SearchSuggestion.Title.font`, `ResultsTable.SearchSuggestion.Title.textColor`, `ResultsTable.SearchSuggestion.Icon.tintColor`, `ResultsTable.CurrentLocation.backgroundColor`, `ResultsTable.CurrentLocation.selectedBackgroundColor`, `ResultsTable.CurrentLocation.selectedBackgroundColor.alpha`, `ResultsTable.CurrentLocation.Title.font`, `ResultsTable.CurrentLocation.Title.textColor`, `ResultsTable.CurrentLocation.Icon.tintColor`
- `MapView.ToastView`: `backgroundColor`, `Title.font`, `Title.textColor`
- `MapView.RouteSummaryBar`: `backgroundColor`, `TotalTravelTimeText.font`, `TotalTravelTimeText.textColor`, `TotalTravelTimeText.ClosedBadge.backgroundColor`, `TotalTravelTimeText.ClosedBadge.Title.font`, `TotalTravelTimeText.ClosedBadge.Title.textColor`
- `MapView.RouteGuidanceView`: `backgroundColor`, `Button`, `Button.cornerRadius`, `GoButton`, `GoButton.cornerRadius`, `NextPrevButton`, `NextPrevButton.cornerRadius`, `EndRouteButton`, `EndRouteButton.backgroundColor`, `EndRouteButton.highlightedBackgroundColor`, `EndRouteButton.cornerRadius`, `StepByStepView.Title.font`, `StepByStepView.Title.textColor`, `StepByStepView.Detail.font`, `StepByStepView.Detail.textColor`, `StepByStepView.DetailEmphasised.font`, `StepByStepView.DetailEmphasised.textColor`, `StepByStepView.TimeBadge.backgroundColor`, `StepByStepView.TimeBadge.Title.font`, `StepByStepView.TimeBadge.Title.textColor`, `StepByStepView.TimeBadge.Icon.tintColor`, `StepByStepView.ClosedBadge.backgroundColor`, `StepByStepView.ClosedBadge.Title.font`, `StepByStepView.ClosedBadge.Title.textColor`, `List.backgroundColor`, `List.selectedBackgroundColor`, `List.selectedBackgroundColor.alpha`, `List.selectionIndicatorColor`, `List.Title.font`, `List.Title.textColor`, `List.Detail.font`, `List.Detail.textColor`, `List.TimeBadge.backgroundColor`, `List.TimeBadge.Title.font`, `List.TimeBadge.Title.textColor`, `List.TimeBadge.Icon.tintColor`, `List.ClosedBadge.backgroundColor`, `List.ClosedBadge.Title.font`, `List.ClosedBadge.Title.textColor`
- `MapView.CheckInView`: `navBarColor`, `navBarTextColor`, `backgroundColor`, `Title.font`, `Title.textColor`, `Description.font`, `Description.font.lineHeight`, `Description.textColor`, `DataBackgroundView.backgroundColor`, `DataBackgroundView.backgroundColor.alpha`, `DataBackgroundView.borderColor`, `DataBackgroundView.borderColor.alpha`, `LocationHeader.font`, `LocationHeader.textColor`, `LocationTerminal.font`, `LocationTerminal.textColor`, `GuestHeader.font`, `GuestHeader.textColor`, `GuestValue.font.size`, `GuestValue.font`, `GuestValue.textColor`, `CancelButton.font`, `CancelButton.textColor`, `SubmitButton.backgroundColor`, `SubmitButton.font`, `SubmitButton.textColor`, `Code.font`, `Code.font.size`, `Code.textColor`, `Name.font`, `Name.textColor`, `GateDateTime.font`, `GateDateTime.textColor`
- `MapView.POIView`: `cornerRadius`, `backgroundColor`, `HeaderView.backgroundColor`, `HeaderView.Title.font`, `HeaderView.Title.textColor`, `HeaderView.SensorClosed.backgroundColor`, `HeaderView.SensorClosed.Title.font`, `HeaderView.SensorClosed.Title.textColor`, `HeaderView.SensorOpen.backgroundColor`, `HeaderView.SensorOpen.Title.font`, `HeaderView.SensorOpen.Title.textColor`, `HeaderView.ClosedBadge.backgroundColor`, `HeaderView.ClosedBadge.Title.font`, `HeaderView.ClosedBadge.Title.textColor`, `HeaderView.TimeBadge.backgroundColor`, `HeaderView.TimeBadge.Title.font`, `HeaderView.TimeBadge.Title.textColor`, `HeaderView.TimeBadge.Icon.tintColor`, `HeaderView.Location.Title.font`, `HeaderView.Location.Title.textColor`, `HeaderView.Location.Icon.tintColor`, `HeaderView.Level.Title.font`, `HeaderView.Level.Title.textColor`, `HeaderView.Level.Icon.tintColor`, `HeaderView.Building.Title.font`, `HeaderView.Building.Title.textColor`, `HeaderView.Building.Icon.tintColor`, `Divider.backgroundColor`, `Divider.backgroundColor.alpha`, `ImagesView.CounterView.backgroundColor`, `ImagesView.CounterView.backgroundColor.alpha`, `ImagesView.CounterView.Title.font`, `ImagesView.CounterView.Title.textColor`, `ImagesView.MessageView.backgroundColor`, `ImagesView.MessageView.backgroundColor.alpha`, `ImagesView.MessageView.tintColor`, `ImagesView.MessageView.Title.font`, `ImagesView.MessageView.Title.textColor`, `ButtonBar.DirectionsButton`, `ButtonBar.SingleButton`, `ButtonBar.Button`, `ButtonBar.Button.cornerRadius`, `ButtonBar.Button.Title.font`, `SecurityLanes.backgroundColor`, `SecurityLanes.backgroundColor.alpha`, `SecurityLanes.Header.font`, `SecurityLanes.Header.font.size`, `SecurityLanes.Header.font.letterSpacing`, `SecurityLanes.Header.textColor`, `SecurityLanes.Button.backgroundColor`, `SecurityLanes.Button.borderWidth`, `SecurityLanes.Button.borderColor`, `SecurityLanes.Button.borderColor.alpha`, `SecurityLanes.Button.cornerRadius`, `SecurityLanes.Button.Title.font`, `SecurityLanes.Button.Title.font.letterSpacing`, `SecurityLanes.Button.Title.textColor`, `Description.font`, `Description.font.lineSpacing`, `Description.textColor`, `Description.Expand.font`, `Description.Expand.font.underline`, `Description.Expand.textColor`, `KeywordsView.Keyword.borderWidth`, `KeywordsView.Keyword.borderColor`, `KeywordsView.Keyword.highlightedBorderColor`, `KeywordsView.Keyword.cornerRadius`, `KeywordsView.Keyword.backgroundColor`, `KeywordsView.Keyword.Title.font`, `KeywordsView.Keyword.Title.textColor`, `KeywordsView.Keyword.Title.highlightedTextColor`, `InfoHeader.backgroundColor`, `InfoHeader.backgroundColor.alpha`, `InfoHeader.font`, `InfoHeader.font.size`, `InfoHeader.textColor`, `HoursView.CollapsedHours.font`, `HoursView.CollapsedHours.textColor`, `HoursView.ExpandedHours.CurrentDay.font`, `HoursView.ExpandedHours.CurrentDay.textColor`, `HoursView.ExpandedHours.OtherDays.font`, `HoursView.ExpandedHours.OtherDays.textColor`, `HoursView.Icon.tintColor`, `HoursView.Sidebar.backgroundColor`, `PhoneView.Title.font`, `PhoneView.Title.textColor`, `PhoneView.Icon.tintColor`, `WebsiteView.Title.font`, `WebsiteView.Title.textColor`, `WebsiteView.Icon.tintColor`, `AmenityView.backgroundColor`, `AmenityView.backgroundColor.alpha`, `AmenityView.cornerRadius`, `AmenityView.borderWidth`, `AmenityView.borderColor`, `AmenityView.borderColor.alpha`, `AmenityView.Title.font`, `AmenityView.Title.textColor`, `AmenityView.AmenityItem.font`, `AmenityView.AmenityItem.textColor`, `AmenityView.AmenityItem.Icon.tintColor`
- `MapView.BookingView`: `cornerRadius`, `backgroundColor`, `separatorColor`, `separatorColor.alpha`, `ButtonBar.Button`, `ButtonBar.Button.cornerRadius`, `ButtonBar.Button.Title.font`, `Label.font`, `Label.textColor`, `DateAndTimeSummaryLabel.font`, `DateAndTimeSummaryLabel.textColor`, `SlotsView.CellView.disabledBackgroundColor`, `SlotsView.CellView.selectedBackgroundColor`, `SlotsView.CellView.borderColor`, `SlotsView.CellView.selectedBorderColor`, `SlotsView.CellView.disabledBorderColor`, `SlotsView.CellView.highlightedBorderColor`, `SlotsView.CellView.Title.font`, `SlotsView.CellView.Title.textColor`, `SlotsView.CellView.Title.selectedTextColor`, `SlotsView.CellView.Title.disabledTextColor`, `SlotsView.CellView.Title.disabledTextColor.alpha`, `ValidationMessage.font`, `ValidationMessage.textColor`, `TextField.backgroundColor`, `TextField.backgroundColor.alpha`, `TextField.invalidBackgroundColor`, `TextField.invalidBackgroundColor.alpha`, `TextField.Text.font`, `TextField.Text.textColor`, `TextField.Text.invalidTextColor`, `TextField.Text.placeholderTextColor`, `TextField.Text.placeholderTextColor.alpha`
- `MapView.LevelsMenu`: `overlayColor`, `overlayColor.alpha`, `backgroundColor`, `separatorColor`, `separatorColor.alpha`, `closeButton`, `Building.backgroundColor`, `Building.Title.font`, `Building.Title.textColor`, `Building.SearchResults.font`, `Building.SearchResults.textColor`, `Building.SearchResults.backgroundColor`, `Level.backgroundColor`, `Level.backgroundColor.alpha`, `Level.selectedBackgroundColor`, `Level.selectedBackgroundColor.alpha`, `Level.selectionIndicatorColor`, `Level.Title.font`, `Level.Title.textColor`, `Level.Detail.font`, `Level.Detail.textColor`, `Level.SearchResults.font`, `Level.SearchResults.textColor`, `Level.SearchResults.backgroundColor`
- `MapView.TopBar`: `BackButton.backgroundColor`, `BackButton.Icon.tintColor`
- `MapView.LoadingBar`: `CancelButton.backgroundColor`, `CancelButton.highlightedBackgroundColor`, `CancelButton.Title.font`, `CancelButton.Title.textColor`
- `MapView.BottomBar`: `backgroundColor`, `SearchBar.backgroundColor`, `SearchBar.backgroundColor.alpha`, `SearchBar.borderWidth`, `SearchBar.borderColor`, `SearchBar.Text.font`, `SearchBar.Text.textColor`, `SearchBar.Text.placeholderTextColor`, `SearchBar.Text.placeholderTextColor.alpha`, `SearchBar.Icon.tintColor`, `SearchBar.CancelButton.Title.font`, `SearchBar.CancelButton.Title.textColor`, `Button.Icon.tintColor`, `Button.Icon.disabledColor`, `Button.Icon.disabledColor.alpha`, `Button.Icon.emphasisedTintColor`
- `MapView.ActionsView`: `Action.backgroundColor`, `Action.selectedBackgroundColor`, `Action.selectedBackgroundColor.alpha`, `Action.Title.font`, `Action.Title.textColor`
- `MapView.SearchView`: `backgroundColor`, `AutocompleteResult.backgroundColor`, `AutocompleteResult.selectedBackgroundColor`, `AutocompleteResult.selectedBackgroundColor.alpha`, `AutocompleteResult.Title.font`, `AutocompleteResult.Title.textColor`, `AutocompleteResult.Icon.tintColor`, `SearchSuggestion.backgroundColor`, `SearchSuggestion.selectedBackgroundColor`, `SearchSuggestion.selectedBackgroundColor.alpha`, `SearchSuggestion.Title.font`, `SearchSuggestion.Title.textColor`, `SearchSuggestion.Icon.tintColor`, `POIResult.backgroundColor`, `POIResult.selectedBackgroundColor`, `POIResult.selectedBackgroundColor.alpha`, `POIResult.Title.font`, `POIResult.Title.textColor`, `POIResult.Detail.font`, `POIResult.Detail.textColor`, `POIResult.Distance.font`, `POIResult.Distance.textColor`, `POIResult.POIBookingOpenBadge`, `POIResult.POIBookingOccupiedBadge`, `Header.backgroundColor`, `Header.backgroundColor.alpha`, `Header.font`, `Header.textColor`
- `MapView.AlertView`: `overlayColor`, `overlayColor.alpha`, `backgroundColor`, `cornerRadius`, `Title.font`, `Title.textColor`, `Message.font`, `Message.emphasisedFont`, `Message.textColor`, `Button`, `CancelButton`
- `MapView.ActionSheet`: `overlayColor`, `overlayColor.alpha`, `backgroundColor`, `cornerRadius`, `Title.font`, `Title.textColor`, `Description.font`, `Description.font.lineHeight`, `Description.textColor`, `OptionButton`, `OptionButton.Icon.tintColor`, `ActionButton`, `ActionButton.cornerRadius`
- `MapView.MyLocationButton`: `backgroundColor`, `tintColor`

## Other UI switches (on `LLMapView`)

For these, see `displaying-the-map.md`:
- `bottomBarHidden`
- `showBackButton`
- `hideMapControls`
- `hideDirectionsSummaryControls`
- `recommendedPlacesHidden`
- `showQueueSelectionUI`
- `compassEnabled`
- `structureLabelsEnabled`
- `showTopSafeAreaOverlay`
- `showNavButton`

## Pitfalls

- **Setting `mapView.darkMode` after applying a custom theme.** It silently replaces the custom theme. Use `setDarkMode(_:theme:)`.
- **Applying a theme after `mapViewReady`.** Some elements may keep their old styling. Apply it before loading.
- **Misspelled keys.** They're silently ignored. Copy key paths exactly; they're case-sensitive.
- **Passing a hex `String` where a color is expected.** Pass a `UIColor`.
- **Expecting map label or font changes.** Map styling is server-side.
- **Fixed in 4.2.9 (affects 4.2.8 and earlier):** the bundled default theme sets `MapView.POIView.KeywordsView.Keyword.Title.highlightedTextColor` to the misspelled `@colors.globalPrimaryButtonHove`, so overriding `colors.globalPrimaryButtonHover` doesn't change that text. Set `MapView.POIView.KeywordsView.Keyword.Title.highlightedTextColor` explicitly if you rely on it. A fix is planned for a future release.
