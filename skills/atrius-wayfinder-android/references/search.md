# Search: general, proximity, multi-term (AND/OR), category, auto-display

Covers programmatic POI search with `LLPOIDatabase.getSearchResults`, which works headless, and showing search results in the map UI with `showSearchResults`.

Sources:
- https://docs.atrius.com/docs/search-2
- https://docs.atrius.com/docs/general-searches-2
- https://docs.atrius.com/docs/proximity-searches-1
- https://docs.atrius.com/docs/multi-term-searches-1
- https://docs.atrius.com/docs/auto-display-searches-1
- SDK 4.2.10 source: `LLPOIDatabase.kt`, `LLLocusMapsFragment.kt`, `LLConfiguration.kt`

## API

```kotlin
// com.locuslabs.sdk.llpublic.LLPOIDatabase
fun getSearchResults(
    venueID: String,                               // lower-cased by the SDK
    searchTermsToORThenAND: List<List<String>>,    // outer list = OR, inner list = AND
    latitude: Double?,                             // proximity: all three of lat/lng/levelID non-null...
    longitude: Double?,
    levelID: String?,                              // ...otherwise proximity is ignored
    locale: Locale,                                // used to lower-case the terms
    callback: LLOnGetSearchResultsCallback         // successCallback(pois: List<LLPOI>) / failureCallback(Throwable)
)
```

Query shape:

| Intent | `searchTermsToORThenAND` |
|---|---|
| "restaurant" | `listOf(listOf("restaurant"))` |
| beer **AND** burger | `listOf(listOf("beer", "burger"))` |
| beer **OR** burger | `listOf(listOf("beer"), listOf("burger"))` |
| Category query | `listOf(listOf("gate:Gate 36"))` (form taken from the source KDoc) |

Matching uses POI keywords, including hidden or programmatic tags. It is accent-insensitive and fuzzy.

## General search

```kotlin
val poiDatabase = LLPOIDatabase()   // keep and reuse; it caches POIs and search indices per venue

poiDatabase.getSearchResults(
    "lax", listOf(listOf("restaurant")), null, null, null, Locale.getDefault(),
    object : LLOnGetSearchResultsCallback {
        override fun successCallback(pois: List<LLPOI>) {
            pois.forEach { Log.d("Search", "${it.name} (${it.id})") }
        }
        override fun failureCallback(throwable: Throwable) { Log.e("Search", "failed", throwable) }
    }
)
```

```java
// Java: the outer list may be Collections.singletonList(terms); pass null for unused proximity args.
poiDatabase.getSearchResults("lax", Collections.singletonList(Arrays.asList("restaurant")),
        null, null, null, Locale.getDefault(), new LLOnGetSearchResultsCallback() {
    @Override public void successCallback(List<LLPOI> pois) { /* ... */ }
    @Override public void failureCallback(Throwable throwable) { /* ... */ }
});
```

## Proximity search (nearest first, same floor)

Pass latitude, longitude **and** a level ID. You can take them from the user's position or from a POI (`poi.latLng.latitude`, `poi.latLng.longitude`, `poi.level.id`). Results on other levels are **filtered out**, and the rest are sorted by distance.

```kotlin
poiDatabase.getSearchResults(
    "lax", listOf(listOf("Starbucks")),
    33.94221, -118.40205, "lax-south-departures",
    Locale.getDefault(),
    object : LLOnGetSearchResultsCallback {
        override fun successCallback(pois: List<LLPOI>) { /* nearest first */ }
        override fun failureCallback(throwable: Throwable) { }
    }
)
```

## Show results in the map UI ("auto display")

```kotlin
mapFragment.showSearchResults("coffee")   // fun showSearchResults(query: String)
```

This highlights the results on the map exactly as if the user had typed the query. **It needs a loaded map.** Calling it before `PROGRESS_BAR_FRACTION_FINISH` throws `IllegalStateException`. It also pops the SDK UI back to the main screen first.

## Threading and lifecycle

- `getSearchResults` is synchronous. The callback runs on the calling thread before the call returns. The first call for a venue loads the venue and builds the search index, which can involve disk or network work. Later calls on the **same instance** are fast.
- When called from the main thread, you can update the UI directly in the callback. When called from a background dispatcher, switch to Main before touching views (see the coroutine wrapper in venue-data-and-headless.md).
- Don't call one `LLPOIDatabase` instance from several threads at once. Its caches are plain mutable maps.
- The search runs headless and does not need a map. The account ID must be set first.

## Related configuration

| `LLConfiguration.singleton` property | Default | Effect |
|---|---|---|
| `maxSearchResults: Int` | `20` | Caps the suggestions in the built-in search UI |
| `cachePrimer: List<String>?` | `listOf("gate")` | Partial queries pre-cached for the built-in search UI |

## Category queries (`category:keyword`, 4.2.9+)

A query such as `eat:pizza` or `gate:Gate 36` (typed in the search box or navigation input, or passed to `getSearchResults`) lists **exactly** the POIs in that category with that keyword, instead of being fuzzy-matched as plain text. It counts as a category query only when the part before the colon is a POI category at the venue; other text containing a colon (such as a POI name) is searched as before. Spaces around the colon are ignored (`eat: pizza`).

- In the UI, no suggestions are shown when the query has exact matches, and Enter highlights them on the map. While there is no exact match yet (a keyword still being typed, `gate:Gate 3`), the usual suggestions and results appear.
- A typed search never finds a POI through a tag that isn't user-searchable, so `category:relax.prayerroom` shows nothing.
- `getSearchResults` and search custom actions now also find POIs where a keyword is user-searchable on some POIs and a hidden tag on others (before, only the hidden-tag POIs were found, so `relax.lounge:relax` returned nothing at STATICDCA).
- On 4.2.8, `eat:pizza` found nothing and `shop:books` returned every shop.
- Operating-hours text in results follows the `locale` you pass (points-of-interest.md).

## Searching and filtering POIs by name

`getSearchResults` matches the POI keyword index (including programmatic keywords and category queries), fuzzily. It isn't a name filter. When the user asks for POIs by **name** ("every POI whose name starts with Gate"), load them all with `LLPOIDatabase.getPOIList` (off the main thread) and filter `poi.name` yourself.

- **Filter on name, not category, when the user says "name".** In the demo `lax` venue, names matching `^gate\b` (case-insensitive) give 190 POIs, but `category == "gate"` gives 145. Some gates are `gate.arrival`, `services` or `checkin`. `contains("gate")` over-matches.
- **Sort exactly as asked.** For a plain alphabetical sort, use `sortedBy { it.name.lowercase() }` or `String.CASE_INSENSITIVE_ORDER`. `sortedBy { it.name }` is case-sensitive and puts "ANA" before "AeroMexico". A natural or numeric comparator puts "Gate 9" before "Gate 11A", which is a different order.
- **Compare POI IDs numerically** (`id.toLongOrNull()`) when ordering or breaking ties. As strings, "1017" sorts before "136".

## Pitfalls

- Passing `listOf("a","b")` as if it were OR fails to type-check: the parameter is `List<List<String>>`. Use `listOf(listOf("a"), listOf("b"))` for OR.
- Proximity search with only some of lat, lng and levelID silently becomes a plain search.
- Proximity search drops results on other floors. Run a plain search if you need venue-wide results.
- Calling `showSearchResults` before the map is ready throws.
- Search results are `LLPOI`, so the traps listed in points-of-interest.md apply, for example `isQueueTimeDynamic` throwing.
