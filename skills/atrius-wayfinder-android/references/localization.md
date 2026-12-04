# Localization: UI languages, POI/map localization, RTL, fonts

Covers which languages the SDK UI supports, how POI and map content is localised (separate venue IDs), RTL, and the locale parameters on the APIs.

Sources:
- https://docs.atrius.com/docs/localization-1
- https://docs.atrius.com/docs/overview-4 (Localization overview)
- https://docs.atrius.com/docs/localized-fonts-1
- https://docs.atrius.com/docs/rtl-support-1
- SDK 4.2.10 source: `sdk/src/main/res/values-*` folders; `LLNavPath.segments(locale)`; `LLPOIDatabase.getSearchResults(locale)`; CHANGELOG 4.2.6–4.2.7 (World View labels)

## UI localization (automatic)

The SDK UI (everything except the map content) follows the device or app locale and falls back to English. String resources present in 4.2.8:

| Language | Resource qualifier |
|---|---|
| English (US) | default `values` |
| English (UK) | `en-rGB` |
| Amharic | `am` |
| Arabic (RTL) | `ar` |
| Chinese (Simplified) | `zh-rCN` |
| Chinese (Traditional) | `zh-rTW` |
| Dutch | `nl` |
| French | `fr` |
| French (Canada) | `fr-rCA` |
| German | `de` |
| Greek | `el` (added 4.1.1) |
| Hindi | `hi` |
| Italian | `it` |
| Japanese | `ja` |
| Korean | `ko` |
| Polish | `pl` |
| Portuguese (Brazil) | `pt-rBR` |
| Russian | `ru` |
| Somali | `so` |
| Spanish | `es` |
| Spanish (Latin America) | `b+es+419` |
| Thai | `th` |
| Turkish | `tr` |

- If your app uses AppCompat per-app languages (`AppCompatDelegate.setApplicationLocales`), the SDK UI follows the app locale like any other resource.
- You can override individual SDK strings by defining a string with the same name in your app. Android resource merging lets the app win. This is unofficial, and SDK string names (`ll_*`) are not a public contract.

## POI and map content localization (per-venue)

POI names, descriptions and map labels come from venue data. Atrius produces a **separate localised venue with its own venue ID**, for example `jfkfr` for French JFK. **Your app chooses which venue ID to load** based on the user's locale. Ask the user or Atrius which localised venue IDs exist for their account. `LLVenueListEntry.locale` reports each venue's locale.

```kotlin
val baseVenue = "jfk"
val lang = Locale.getDefault().language          // e.g. "fr"
val candidate = "$baseVenue$lang"                 // "jfkfr" (only if Atrius published it)
val venueId = if (venueList.containsKey(candidate)) candidate else baseVenue
```

## Locale parameters in the APIs

- `LLNavPath.segments(locale: Locale)` returns step text in that locale.
- `LLPOIDatabase.getSearchResults(..., locale: Locale, ...)` uses the locale to lower-case the terms.
- World View place names follow the device language, using the language at map creation time. Non-Latin scripts show the translated name with the English name below it. Changing the app language without recreating the fragment keeps the old labels.

## RTL

The SDK supports right-to-left layouts such as Arabic. Keep `android:supportsRtl="true"` in your manifest.

## Fonts

- Map label fonts cannot be changed from the app. Atrius can change them server-side as part of static map customisation.
- UI font **weight and size** come from the theme (theming-and-ui.md). The font family is fixed.
- Map labels support Thai (4.2.0+). For other scripts, contact Atrius if glyphs are missing.

## Pitfalls

- Expecting POI names to translate automatically: they don't. Load the localised venue ID.
- Inventing localised venue IDs: confirm with the account's venue list.
- Changing the app language while the map is live leaves World View labels stale until the fragment is recreated.
