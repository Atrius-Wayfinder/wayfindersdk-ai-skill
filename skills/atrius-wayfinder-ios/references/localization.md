# Localization

This file covers the SDK UI language (automatic, or forced in code), supported languages, localized maps and POI text, RTL, and localized fonts.

Sources:
- https://docs.atrius.com/docs/localization
- https://docs.atrius.com/docs/overview-1
- https://docs.atrius.com/docs/programmatic-localization
- https://docs.atrius.com/docs/localized-fonts
- https://docs.atrius.com/docs/rtl-support
- https://docs.atrius.com/docs/ios-release-notes
- SDK 4.2.10 source: `LLConfiguration.h/.m`, `LLBundle.m`, `LocusLabsSDKResources/*.lproj`

There are two separate things to localize:

| What | How |
|---|---|
| **SDK UI** (buttons, search, directions text) | Built in. Follows the app's language, or `LLConfiguration.shared().language`. |
| **Map and POI content** (POI names, descriptions, map labels) | Venue data. Atrius produces a localized copy of the map with its **own venue ID**, for example `jfkfr` for French JFK. Your app loads the right venue ID for the user's locale. |

## SDK UI language

### Automatic (documented approach)

The SDK picks its language from the `.lproj` localizations that **your app** declares. A language that isn't in your app falls back to English. To enable a language:

1. Add a `Localizable.strings` file (or any localized resource) to the app, then select it and click **Localize…**.
2. In Project → Info → Localizations, click **+** and add the language (for example French).
3. Set the device or simulator language to that language. The SDK UI is then translated.

Any mechanism that makes the app declare the localization (a localized resource, or a String Catalog with that language) should work. The docs describe only the `.strings` route.

### Forced (programmatic)

```swift
LLConfiguration.shared().language = "fr"     // set before showing the map
```

- `language` must be one of the SDK bundle's localization codes listed below. An unsupported value logs a warning and resets to the default (the first of the SDK bundle's preferred localizations).
- It's `null_resettable`: assigning `nil` resets it.
- World View place names also follow this language (4.2.6+).
- Objective-C: `LLConfiguration.sharedConfiguration.language = @"fr";`

### Languages in SDK 4.2.10 (`.lproj` codes)

| Code | Language | Code | Language |
|---|---|---|---|
| `en` | English (US) | `en-GB` | English (UK) |
| `ar` | Arabic (RTL) | `am` | Amharic (4.2.1+) |
| `de` | German | `el` | Greek* |
| `es` | Spanish | `es-419` | Spanish (Latin America) |
| `fr` | French | `fr-CA` | French (Canada) |
| `hi` | Hindi | `it` | Italian |
| `ja` | Japanese | `ko` | Korean |
| `nl` | Dutch | `pl` | Polish* |
| `pt-BR` | Portuguese (Brazil) | `ru` | Russian |
| `so` | Somali (4.2.1+) | `th` | Thai |
| `tr` | Turkish | `zh-Hans` / `zh-Hant` | Chinese Simplified / Traditional |

\* Amharic, Greek, Polish and Somali are in the 4.2.10 bundle and listed on the Localization Overview page.

For other languages, contact help@atrius.com.

## Localized maps and POI text

- Ask Atrius to produce a translated venue. It gets its own venue ID.
- Choose the venue ID at runtime, for example:

```swift
func venueId(base: String, preferredLanguage: String? = Locale.preferredLanguages.first) -> String {
    // Example mapping only: use the localized venue IDs Atrius gives you
    let localized: [String: String] = ["fr": base + "fr"]
    let lang = preferredLanguage.map { String($0.prefix(2)) } ?? "en"
    return localized[lang] ?? base
}
```

- `listVenues(forLocale:)` / `listVenues(forLocale:completion:)` list the venues available for a locale, and `LLVenueInfo.locale` tells you a venue's locale.
- Thai map labels have been supported since 4.2.0.

## RTL

The SDK UI supports right-to-left languages such as Arabic.

## Localized fonts

- UI fonts can be changed with theme keys (see `theming-and-ui.md`), including custom fonts registered by your app.
- The map's font can't be changed from the app. Atrius changes it server-side.

## Pitfalls

- **Expecting POI names to translate** when the UI language changes. They come from venue data, so load the localized venue ID.
- **Setting `LLConfiguration.shared().language` to an unsupported code** (for example `"pt"` instead of `"pt-BR"`). It silently resets to the default.
- **The app doesn't declare the language** in its own localizations. The SDK UI then stays in English even if the device language is set.
- **Changing the language while a map is showing.** Set it before creating the map; some UI may not refresh.
