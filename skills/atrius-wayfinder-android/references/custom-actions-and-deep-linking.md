# Custom Actions, extra POI button, deep linking, World View

Covers shortcut actions under the search bar (JSON file or provider callback), adding your own button to the POI view, handling incoming deep links, and the World View surroundings overlay.

Sources:
- https://docs.atrius.com/docs/custom-actions-2
- https://docs.atrius.com/docs/adding-a-button
- https://docs.atrius.com/docs/deep-linking-3
- https://docs.atrius.com/docs/world-view-2
- https://docs.atrius.com/docs/upgrading-to-40-1 (custom-actions error message)
- SDK 4.2.10 source: `LLCustomActions.kt`, `LLDependencyInjector.kt`, `LLConfiguration.kt`; llprivate `LLViewModel.loadCustomActions`, `DataTransformationLogic.kt`, `CustomActionBehavior.kt`, `CustomActionsAdapter.kt`; `CHANGELOG.md` 4.2.5–4.2.10

## Custom Actions (shortcuts under the search bar)

The SDK chooses the action list **once per `showVenue`** using this precedence, where each later source replaces the earlier ones:

1. Built-in defaults (`locuslabs/llplaces/defaultLLCustomActions.json` in the SDK).
2. Actions in the venue's server data, if any.
3. Your JSON file, if `LLConfiguration.singleton.customActionsFilePathRelativeToAssetsDir` is set to something other than the default.
4. **Your provider (4.2.5+)**, if `LLDependencyInjector.singleton.customActionsProvider` returns a non-null list.

An "Order Online" action is then prepended automatically when any POI has a mobile-ordering link.

### Option A: JSON file in assets (documented)

`src/main/assets/locuslabs/LLCustomActions.json`:

```json
{
  "places": [
    {
      "behavior": "search",
      "value": "chocolate",
      "name": "Chocolate",
      "icon": "ll_places_icon_coffee.png",
      "normalColor": "290d0a"
    }
  ]
}
```

| Key (all required) | Meaning |
|---|---|
| `behavior` | `"search"` runs a search for `value`. `"poi"` (also accepted: `"show_poi"`, `"show poi"`) opens a POI, with `value` as the POI ID. Any other value makes the file fail to parse |
| `value` | For `search`: the query. Release note 3.2.38 says space-separated values are OR-ed. For `poi`: one or more POI IDs, **comma-separated** (`"870,869"`) |
| `name` | Label shown under the icon |
| `icon` | **Drawable resource name** in your app's `res/drawable*`. A `.png` suffix is stripped. Use a white PNG on a transparent background, ≤ 60×60 px. `ll_places_icon_*` names are SDK drawables |
| `normalColor` | Hex RGB for the circle background, with or without `#` |

```kotlin
// before showVenue (global)
LLConfiguration.singleton.customActionsFilePathRelativeToAssetsDir = "locuslabs/LLCustomActions.json"
```

```java
LLConfiguration.Companion.getSingleton().setCustomActionsFilePathRelativeToAssetsDir("locuslabs/LLCustomActions.json");
```

A missing or invalid file produces a `JsonParseException` whose message begins with "Expected custom actions file". It is reported through `onFailureListener` when the venue loads.

### Option B: provider callback (4.2.5+)

This mirrors the iOS Custom Actions example: a "Departure Gate" action that opens a POI, and a "Check-In" action that runs a search.

```kotlin
LLDependencyInjector.singleton.customActionsProvider = object : LLCustomActionsProvider {
    override suspend fun getCustomActions(context: LLCustomActionsContext): List<LLCustomActionDefinition>? {
        // context.accountId, context.venueId
        if (context.venueId != "lax") return null           // null → fall back to file/server/defaults
        return listOf(
            // Open a POI: 4002660 is gate 68A at the demo venue lax
            LLCustomActionDefinition(
                behavior = LLCustomActionBehavior.POI,
                value = "4002660",
                name = "Departure Gate",
                icon = "ll_places_icon_gate",                  // drawable resource name
                normalColorHex = "092ED0"
            ),
            // Run a search
            LLCustomActionDefinition(
                behavior = LLCustomActionBehavior.Search,
                value = "check-in",
                name = "Check-In",
                icon = "ll_places_icon_ticketing",
                normalColorHex = "092ED0"
            )
        )                                                     // emptyList() → show no custom actions
    }
}
```

`getCustomActions` is a Kotlin `suspend` function. Java can still implement it: the method takes an extra `Continuation` parameter, and returning the list directly completes it without suspending:

```java
LLDependencyInjector.Companion.getSingleton().setCustomActionsProvider(new LLCustomActionsProvider() {
    @Override
    public Object getCustomActions(@NonNull LLCustomActionsContext context,
                                   @NonNull Continuation<? super List<LLCustomActionDefinition>> continuation) {
        if (!"lax".equals(context.getVenueId())) return null;   // fall back to file/server/defaults
        List<LLCustomActionDefinition> actions = new ArrayList<>();
        actions.add(new LLCustomActionDefinition(LLCustomActionBehavior.POI, "4002660", "Departure Gate", "ll_places_icon_gate", "092ED0"));
        actions.add(new LLCustomActionDefinition(LLCustomActionBehavior.Search, "check-in", "Check-In", "ll_places_icon_ticketing", "092ED0"));
        return actions;
    }
});
```

Java code that needs to do asynchronous work here is easier to write with the JSON file (Option A).

- The provider is called on `Dispatchers.IO` during venue load, so it may suspend, for example to fetch remote config.
- If it throws, or a single definition is invalid such as a bad colour, the SDK logs a warning through `onWarningListener` and skips it.

## Extra button on the POI view

```kotlin
LLDependencyInjector.singleton.poiExtraButtonHandler = object : LLPOIExtraButtonHandler {
    override fun doShowExtraButtonForPOI(venue: LLVenue, poi: LLPOI): Boolean = poi.id == "870"
    override fun getExtraButtonLabelForPOI(venue: LLVenue, poi: LLPOI): String = "Custom1"
    override fun getExtraButtonIconForPOI(venue: LLVenue, poi: LLPOI): Drawable =
        ContextCompat.getDrawable(appContext, R.drawable.my_button_icon)!!   // non-null Drawable required
    override fun onExtraButtonClickedListener(venue: LLVenue, poi: LLPOI) {
        // your action: dialog, web page, deep link into your app...
    }
}
```

- Call order: `doShowExtraButtonForPOI`, then label and icon (only when it returns true), then `onExtraButtonClickedListener` on tap. All run on the main thread.
- Kotlin return types are **non-null** (`String`, `Drawable`). Older docs' Java sample returned `null` for the label, which violates the Kotlin contract, so return `""`.
- At most **3** buttons are formally supported.
- Older docs used `llPublicDI().poiExtraButtonHandler`. `llPublicDI()` is in `llprivate`, so use `LLDependencyInjector.singleton` instead.
- Capture an application context or clear the handler on destroy, because the handler lives in a singleton.

## Deep linking (pattern; the SDK has no deep-link API)

The SDK does not parse URLs. Your app handles the link and then drives the map:

1. Declare the App Link or intent filter in the manifest (`android:exported="true"`, `android:autoVerify="true"` for https App Links).
2. Parse the action and its IDs from `intent.data`, for example `https://example.com/map?venue=lax&poi=870` or `…&from=1025&to=566`.
3. Load the map (displaying-the-map.md). In the map-ready callback (`PROGRESS_BAR_FRACTION_FINISH`), run the action:

```kotlin
private var pendingDeepLink: Uri? = null   // set in onCreate / onNewIntent from intent.data

private fun onMapReady() {
    val uri = pendingDeepLink ?: return
    pendingDeepLink = null
    val poi = uri.getQueryParameter("poi")
    val from = uri.getQueryParameter("from")
    val to = uri.getQueryParameter("to")
    when {
        poi != null -> mapFragment.showPOI(poi)
        from != null && to != null -> mapFragment.showDirections(
            LLNavigationPointForPOI(from), LLNavigationPointForPOI(to),
            LLNavAccessibilityType.Direct, emptyMap()
        )
    }
}
```

- Get POI IDs from Atrius, from the Venue Management System (VMS), from the SDK search APIs, or from Atrius's JS SDK.
- If the link names a venue, pass it to `showVenue`. If the map is already showing another venue, call `showVenue` again and act on the next map-ready callback.
- Handle `onNewIntent` for links that arrive while the activity is running (`singleTop`).

## World View (surroundings overlay)

World View draws roads, rail, water, parks, runways and taxiways, and place names around the venue. Venues without World View data are unaffected.

| `LLConfiguration.singleton` | Default | Notes |
|---|---|---|
| `enableWorldView: Boolean` | **`true` since 4.2.7** | On by default. Set it to `false` **before `showVenue`** to opt out. It is read only when the venue loads; changing it on a live map takes effect at the next `showVenue` |
| `worldViewHighContrast: Boolean` | `false` | High-contrast accessibility palette. Can be toggled live, with no reload. Your app owns this toggle; it does not follow the OS accessibility setting |
| `darkMode: Boolean` | `false` | 4.2.8+: World View uses a dark palette and switches live. High contrast wins if both are on. The rest of the UI reads `darkMode` only at load (theming-and-ui.md) |
| `worldViewMinZoomOverride: Double?` | `12.0` | Minimum zoom while World View is active. `null` removes the floor |
| `worldViewClampPan: Boolean` | `true` | Clamp panning to a box around the venue |
| `worldViewMaxPanMilesOverride: Double?` | `null` (= 5 miles) | Pan-clamp radius |
| `worldViewTileHostOverride: String?` | `null` (= `tiles.atrius.com`) | For non-production tile hosts only. Give the host only, with no scheme or slash |

Labels follow the device language at map creation. Changing the app language without recreating the fragment keeps the old labels (known limitation in 4.2.7).

## Pitfalls

- An unknown `behavior` string (anything other than search, poi or show_poi) or a missing key makes the whole JSON file fail to parse. That failure is fatal for the custom-actions load and is reported to `onFailureListener`.
- If the `icon` drawable isn't present in your resources, no icon is shown.
- Setting `customActionsFilePathRelativeToAssetsDir` after `showVenue` has no effect until the next load.
- A provider that returns `emptyList()` hides all actions. Return `null` to fall back.
- Assuming World View is off by default is wrong since 4.2.7. Disable it explicitly if it is unwanted.
- `llPublicDI()` (from the docs) is `llprivate`. Use `LLDependencyInjector.singleton`.
