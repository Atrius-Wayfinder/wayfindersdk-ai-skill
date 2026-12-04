# Custom actions, recommended searches, deep linking, App Clips and World View

This file covers customizing the action buttons under the search bar, the search suggestions, handling universal links into the map, App Clip alternatives, and World View.

Sources:
- https://docs.atrius.com/docs/custom-actions-1
- https://docs.atrius.com/docs/recommended-searches
- https://docs.atrius.com/docs/deep-linking-2
- https://docs.atrius.com/docs/app-clips
- https://docs.atrius.com/docs/world-view-3
- https://docs.atrius.com/docs/ios-release-notes (4.2.6, 4.2.8, 4.2.9, 4.2.10)
- SDK 4.2.10 source: `LLMapViewDelegate.h`, `LLPlace.h`, `LLMapView.h`, `LLActionsViewController.m`, `DefaultPlaces.json`

## Custom actions (the "places" row under the search bar)

The SDK shows default actions (Coffee, Bars, ATMs, Lounges and so on, from its `DefaultPlaces.json`). Implement `mapView(_:willPresentPlaces:)` to change them:

```swift
func mapView(_ mapView: LLMapView!, willPresentPlaces places: [Any]!) -> [Any]! {
    // return []            // no actions
    // return places        // SDK defaults
    return customActions() + (places ?? [])       // custom first, then defaults
}

func customActions() -> [Any] {
    [
        // Open a POI (demo LAX: gate 68A = 4002660)
        LLPlace(behavior: .POI, values: ["4002660"], displayName: "Departure Gate", icon: "map-icon-airports.png")!,
        // Run a search
        LLPlace(behavior: .search, values: ["check-in"], displayName: "Check-In", icon: "map-icon-search.png")!,
    ]
}
```

`LLPlace(behavior:values:displayName:icon:)`:

| Parameter | Notes |
|---|---|
| `behavior: LLPlaceBehavior` | `.search` (`LLPlaceBehaviorSearch`) or `.POI` (`LLPlaceBehaviorPOI`). |
| `values: [String]!` | For `.POI`, POI IDs. For `.search`, search terms. Query syntax works, for example `"category:portal.bus"`. |
| `displayName: String!` | Label. |
| `icon: String!` | Image name. It's resolved from the venue's icon spritesheet (for example `"eat.bar"`), then `UIImage(named:)` in your app, then the SDK bundle (for example `"map-icon-airports.png"`, `"map-icon-search.png"`, `"places-eat.coffee"`). |

Related:
- `mapView.refreshPlaces()` asks the delegate again. Call it after your data changes, for example when the departure gate becomes known.
- `mapView.recommendedPlacesHidden = true` hides the row.
- `mapViewPath(forPlacesConfiguration:) -> String!` (`LLMapViewDelegate`) returns a path to your own places JSON, in the same format as the SDK's `DefaultPlaces.json`: `{"places":[{"behavior":"search","value":"coffee","name":"Coffee","icon":"places-eat.coffee"}, …]}`. This is source-derived; the docs don't cover it.
- Since 4.2.1, an **"Order Online"** action appears automatically when the venue has POIs with `mobileordering` links.

## Recommended searches

These are the suggestions shown when the user taps the search bar. Keep 5–10.

```swift
func mapView(_ mapView: LLMapView!, willPresentSearchSuggestions suggestions: [String]!) -> [String]! {
    return ["Restaurants", "Bars", "Pharmacies", "Baggage"]
}
```

Return a modified `suggestions` array to add to the defaults, or `[]` to show none. `venue.searchSuggestions` holds the venue's defaults.

## Sponsored results

`func mapView(_ mapView: LLMapView!, isSponsoredSearchResult poiId: String!) -> Bool` lets you flag POIs as sponsored in search results. It's public but undocumented, so use it only if Atrius has enabled it for the account.

## Deep linking

The SDK has no URL parser. Your app handles the universal link and then drives the map.

1. **Design the link format.** It needs an action plus the data, which is usually POI IDs, a venue ID, or a search term. For example `https://example.com/map/lax/poi/870` or `…/lax/route?from=1025&to=566`.
2. **Get POI IDs.**
   - Static: ask Atrius or use the VMS dashboard.
   - Dynamic: use the SDK search APIs (`search.md`) or the JS SDK.
3. **Handle the link.**
   1. Parse it in `scene(_:continue:)` / `onOpenURL`.
   2. Show the map screen and load the venue.
   3. In `mapViewReady(_:)`, run the action.

```swift
enum MapDeepLink { case poi(String), route(from: String?, to: String), search(String) }

@MainActor
func perform(_ link: MapDeepLink, on mapView: LLMapView, venue: LLVenue) {
    switch link {
    case .poi(let id):
        mapView.showPoi(byPoiId: id)
    case .search(let term):
        mapView.smartSearch(term)
    case .route(let fromId, let toId):
        let ids = [fromId, toId].compactMap { $0 }
        venue.poiDatabase().loadPois(ids) { pois in
            let byId = Dictionary(uniqueKeysWithValues: (pois as? [LLPOI] ?? []).map { ($0.poiId!, $0) })
            // No start => the SDK uses the user's current position as origin (4.2.3+ fix)
            mapView.openNavigationView(withStart: fromId.flatMap { byId[$0]?.position },
                                       andEnd: byId[toId]?.position,
                                       andCurrent: nil)
        }
    }
}
```

Deep-link rules:
- Store the pending link, and run it from `mapViewReady(_:)`. The venue must be loaded first.
- `openNavigationView(withStart:andEnd:andCurrent:)` supports routing "from current location". Pass `nil` for the start (and, optionally, the user's `LLPosition` as `current`).
- `loadVenueAndMap(_:initialSearch:iconUrl:block:)` loads the venue, zooms to the first result of `initialSearch` (radius 50) and places an `LLMarker` there using `iconUrl`. The marker is returned as the block's `marker`, and is `nil` if nothing was found. `"images/pin-plane-takeoff.svg"` and `"images/pin-plane-landing.svg"` map to built-in pins. Other values are resolved like `LLMarker.iconUrl` (see `markers-and-icons.md`).

```swift
venueDatabase.loadVenueAndMap("lax", initialSearch: "gate:64", iconUrl: "images/pin-plane-takeoff.svg") { venue, map, _, marker in
    // marker is non-nil if a POI was found
}
```

## App Clips

The compiled SDK is about 18 MB, which is too big for a standard App Clip. For App Clips, use one of these:
- a **Wayfinder on Web** instance (a URL for your venue) in a `WKWebView`, or
- the **JS SDK** (`https://maps.locuslabs.com/sdk/LocusMapsSDK.js`) in a local HTML file.

```swift
import WebKit

let webView = WKWebView(frame: view.bounds)
webView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
view.addSubview(webView)
webView.load(URLRequest(url: URL(string: "https://maps.heathrow.com")!))   // your venue's Wayfinder on Web URL
```

JS SDK HTML (bundle it as, for example, `fullscreen_map.html`, then call `webView.loadFileURL(url, allowingReadAccessTo: url)`):

```html
<!DOCTYPE html>
<html lang="en"><head>
<meta name="viewport" content="initial-scale=1.0" />
<script type="module">
  import LMInit from 'https://maps.locuslabs.com/sdk/LocusMapsSDK.js'
  const config = { venueId: 'lax', accountId: 'A11F4Y6SZRXH4X', headless: false } // demo values: replace
  LMInit.newMap('.mymap', config).then(m => { window.map = m }).catch(e => console.error(e))
</script>
<style>html, body, .mymap { height: 100%; margin: 0; padding: 0; }</style>
</head><body><div class="mymap"></div></body></html>
```

## World View (4.2.6+)

World View draws real-world surroundings around the venue: roads, rail, water, parks, place names, and at airports runways, taxiways and aprons. It only works at venues that have World View data. Elsewhere it has no visible effect.

```swift
mapView.worldViewEnabled = false                 // on by default since 4.2.9; set false to opt out. Before load or at runtime
mapView.worldViewHighContrastEnabled = true      // optional; auto-enabled when iOS "Increase Contrast" is on
```

| `LLMapView` property | Default | Notes |
|---|---|---|
| `worldViewEnabled` | `true` (was `false` before 4.2.9) | Matches Android's default. Only has a visible effect at venues with World View data. Unlike Android, iOS applies a runtime change. While it's on, the camera limits relax to the surroundings. |
| `worldViewHighContrastEnabled` | `false` | High-contrast palette. The SDK sets it to `true` automatically when "Increase Contrast" is on. It has no effect unless World View is enabled. |
| `worldViewClampPan` | `true` | Limits panning to a box around the venue center. |
| `worldViewMaxPanMilesOverride` | `nil` (5 miles) | Radius of that box. |
| `worldViewMinZoomOverride` | `12` | Zoom-out floor. Set `nil` to allow zooming all the way out. |

Behaviour details:
- `worldViewClampPan`, `worldViewMaxPanMilesOverride` and `worldViewMinZoomOverride` are read when World View activates, so set them **before the venue loads**. Because World View is on by default since 4.2.9, setting them "before enabling" now means before the load.
- **Dark style (4.2.8):** World View follows `mapView.darkMode` and switches without a reload. High contrast takes priority over dark.
- Place names follow the SDK language (`LLConfiguration.shared().language`).
- VoiceOver reads a description of the surroundings.

## Pitfalls

- **`LLPlace(...)` is `init!`.** Unwrap it, or the array element is an Optional and the SDK ignores it.
- **Returning `nil` from `willPresentPlaces` or `willPresentSearchSuggestions`.** Return `[]` to show nothing.
- **Running deep-link actions before `mapViewReady`.**
- **Bundling the SDK in an App Clip.** It's too large. Use the web options.
- **Expecting World View everywhere.** Only some venues have the data.
- **Changing the clamp or zoom overrides after World View is active.** The change has no effect until World View is re-enabled or the venue reloads.
