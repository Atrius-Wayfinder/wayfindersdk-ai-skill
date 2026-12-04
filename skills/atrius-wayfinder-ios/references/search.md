# Search

This file covers programmatic search (general, category, gate, multi-term AND/OR, proximity, autocomplete), showing results in the SDK UI or as your own overlays, and getting full POI data for results.

Sources:
- https://docs.atrius.com/docs/search-1
- https://docs.atrius.com/docs/general-searches-1
- https://docs.atrius.com/docs/proximity-searches
- https://docs.atrius.com/docs/multi-term-searches
- https://docs.atrius.com/docs/category-searches
- https://docs.atrius.com/docs/auto-display-searches
- SDK 4.2.10 source: `LLSearch.h/.m`, `LLSearchDelegate.h`, `LLSearchResults.h`, `LLMultiTermSearchResults.h`, `LLSearchResult.h`, `LLVenue.h`, `LL5Venue.m`, `LLMapView.m`

Searches only work once the venue is loaded. With a map, run them in or after `mapViewReady(_:)`.

## Option A: let the SDK show results (auto-display)

```swift
func mapViewReady(_ mapView: LLMapView!) {
    mapView.smartSearch("coffee")      // same as the user typing "coffee" + Enter
}
```

`smartSearch(_:)`:
- highlights all matches on the map,
- lists them in the bottom results sheet,
- puts the term in the search bar,
- and uses proximity to the current search position when one is available.

Clear the search with `mapView.cancelUserSearch()`.

## Option B: get the data yourself (`LLSearch`)

Get the search object with `venue.search()`. It's a **method** returning `LLSearch!`; it isn't a property. In 4.2.10 it returns the **same cached instance** the map view uses internally.

### Completion-based (preferred)

```swift
var search: LLSearch?

func mapViewReady(_ mapView: LLMapView!) {
    search = venue?.search()          // or set it in the loadVenueAndMap block
    generalSearch("restaurant")
}

func generalSearch(_ term: String) {
    search?.search(term) { [weak self] searchResults in      // called on the main queue
        MainActor.assumeIsolated {                             // optional; silences Swift 6 Sendable warnings
            guard let self, let results = searchResults?.results as? [LLSearchResult] else { return }
            let ids = results.map { $0.poiId! }
            for result in results {
                self.addDot(at: result.position, color: .red)  // see markers-and-icons.md
            }
            // Full POI data (hours, phone, description...) for the results:
            self.venue?.poiDatabase().loadPois(ids) { pois in
                for poi in pois as? [LLPOI] ?? [] { print(poi.name ?? "", poi.position.floorId ?? "") }
            }
        }
    }
}
```

Swift `async` form (from a `@MainActor` context): `let results = await search.search("coffee")`. Because there's also a synchronous delegate-based `search(_:)`, the overload is chosen by context. Use `await` explicitly, or use the completion form.

### Query syntax (for `search` and `search(_:completion:)`)

| Query | Meaning |
|---|---|
| `"restaurant"`, `"Starbucks"` | Fuzzy text search over names, keywords and categories |
| `"category:eat"`, `"category:services"` | All POIs in a category. See the VMS dashboard for categories, or collect `LLPOI.category` from `loadAllPois`. |
| `"gate:64"`, `"gate:D16"` | A specific gate |
| `"about:"` | (Typed in the **search bar UI**) shows the SDK and map version dialog |

### Delegate-based searches

Set `search.delegate = self` (it's `weak`, so keep `search` in a property). Then call one of these methods:

| Call | Result delegate method | Semantics |
|---|---|---|
| `search.search(_ query: String!)` | `search(_ search: LLSearch!, results searchResults: LLSearchResults!)` | General search |
| `search.multiTermSearch(_ queryTerms: [Any]!)` | `search(_ search: LLSearch!, multiTermSearchResults searchResults: LLMultiTermSearchResults!)` | **AND**: POIs matching all terms |
| `search.search(withTerms terms: [Any]!)` | `search(withTerms search: LLSearch!, results searchResults: LLSearchResults!)` | **OR**: POIs matching any term |
| `search.proximitySearch(withTerms:floorId:lat:lng:)` | `proximitySearch(withTerms search: LLSearch!, results searchResults: LLSearchResults!)` | Terms, sorted by proximity to a point on a floor |
| `search.proximitySearch(_ floorId: String!, lat: NSNumber!, lng: NSNumber!)` | `proximitySearch(_ search: LLSearch!, results searchResults: LLSearchResults!)` | Anything near a point |
| `search.autocomplete(_ query: String!)` | `search(_ search: LLSearch!, autocomplete query: String!, completetions: [Any]!)` | Suggested completions. The `completetions` spelling is how it appears in the SDK. |

Example: multi-term and proximity searches.

```swift
final class SearchDemoViewController: UIViewController, LLMapViewDelegate, LLVenueDatabaseDelegate, LLSearchDelegate {
    var mapView: LLMapView!
    var venueDatabase: LLVenueDatabase!
    var venue: LLVenue?
    var search: LLSearch?

    override func viewDidLoad() {
        super.viewDidLoad()
        mapView = LLMapView(frame: view.bounds)
        mapView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        mapView.delegate = self
        view.addSubview(mapView)
        venueDatabase = LLVenueDatabase(mapView: mapView)
        venueDatabase.delegate = self
        venueDatabase.loadVenueAndMap("lax") { [weak self] venue, _, _, _ in   // demo venue
            self?.venue = venue
            self?.search = venue?.search()
            self?.search?.delegate = self
        }
    }

    func mapViewReady(_ mapView: LLMapView!) {
        search?.search(withTerms: ["Beer", "Burger"])          // OR
        search?.multiTermSearch(["Beer", "Burger"])            // AND
        search?.proximitySearch(withTerms: ["Starbucks"], floorId: "lax-south-departures",
                                lat: 33.94221, lng: -118.40205)
    }

    func search(withTerms search: LLSearch!, results searchResults: LLSearchResults!) {
        print("OR results:", searchResults.results.count)
    }

    func search(_ search: LLSearch!, multiTermSearchResults searchResults: LLMultiTermSearchResults!) {
        print("AND results:", searchResults.results.count)
    }

    func proximitySearch(withTerms search: LLSearch!, results searchResults: LLSearchResults!) {
        for case let result as LLSearchResult in searchResults.results {
            print(result.name ?? "", result.position.floorId ?? "")
        }
    }

    func presentingController(for mapView: LLMapView!, for context: LLMapViewPresentationContext) -> UIViewController! { self }
}
```

## Result types

| Type | Properties |
|---|---|
| `LLSearchResults` | `results: [Any]!` (cast to `[LLSearchResult]`), `otherResults: [Any]!` (for example proximity matches on other floors), `query: String!`, `hasMore() -> Bool` |
| `LLMultiTermSearchResults` | `results`, `otherResults`, `queryTerms: [Any]!`, `hasMore()` |
| `LLSearchResult` (`LLPOIData`) | `poiId`, `name`, `position: LLPosition!`, `nearbyLandmark` (`gate`/`terminal` are deprecated) |

Elements can be `LLPOI` objects, since `LLPOI` subclasses `LLSearchResult`. Cast to `LLSearchResult` for the common fields, or load full `LLPOI`s via `poiDatabase().loadPois(_:with:)`.

## Coordinates for proximity searches

- From the user: `positionManager(_:positionChanged:)` gives `position.latLng` and `position.floorId` (see `user-location-and-positioning.md`).
- From a POI: `poi.position.latLng.lat`, `poi.position.latLng.lng`, `poi.position.floorId`.
- `lat` and `lng` are `NSNumber`. In Swift, pass `Double` literals or `NSNumber(value:)`.

## Searching and filtering POIs by name

SDK search matches a keyword index (search terms, category terms, programmatic keywords and the POI name), with fuzzy scoring. It isn't a name filter. When the user asks for POIs by **name** ("every POI whose name starts with Gate"), load them all with `poiDatabase().loadAllPois` and filter `poi.name` yourself.

- **Filter on name, not category, when the user says "name".** In the demo `lax` venue, names matching `^gate\b` give 190 POIs, but `category == "gate"` gives 145. Some gates are `gate.arrival`, `services` or `checkin`. `contains("gate")` over-matches.
- **Sort exactly as asked.** For a plain alphabetical sort, compare `name.lowercased()` (or use `caseInsensitiveCompare`). A case-sensitive `<` puts "ANA" before "AeroMexico". `localizedStandardCompare` is a natural sort ("Gate 9" before "Gate 11A"), which is a different order. Use it only when the user wants natural order.
- **Compare POI IDs numerically** (`Int(poiId)`) when ordering or breaking ties. As strings, "1017" sorts before "136".

## Pitfalls

- **`venue.search` without parentheses** is a method reference, not an `LLSearch`. Always write `venue.search()`. Some doc samples get this wrong.
- **Setting `search.delegate` replaces the map view's delegate** on the shared `LLSearch`. After that, delegate-based `search(_:)` calls no longer highlight results on the map. Prefer completion-based search when you also show a map.
- **Not retaining `LLSearch` while using the delegate.** `delegate` is `weak`. Keep both the search object and your delegate alive.
- **Searching before the venue is loaded or before `mapViewReady`.** The search returns nothing or never calls back.
- **Comparing `results.count` for multi-term searches** without checking `otherResults` and `hasMore()` may undercount.
- **Objective-C typos in the docs:** `self.seach`, and `self.venue.poiDatabase loadPois:` missing brackets. The correct calls are `[self.search search:@"category:eat" completion:^(LLSearchResults *r){…}]` and `[self.venue.poiDatabase loadPois:ids withBlock:^(NSArray *pois){…}]`.
