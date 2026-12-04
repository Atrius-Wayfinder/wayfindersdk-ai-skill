# API index (Android SDK 4.2.10)

An alphabetical quick index of every SDK symbol used in this skill, each verified against the 4.2.10 source. **Package**: P = `com.locuslabs.sdk.llpublic` (stable within a major version); **Pr** = `com.locuslabs.sdk.llprotected` (may change in minor releases, so flag any use). **Ref** is the reference file that covers the symbol. If a symbol isn't here or in https://docs.locuslabs.com/android/v4.2.8/com/locuslabs/sdk/llpublic/package-summary.html, assume it does not exist.

Sources: SDK 4.2.10 source (`sdk/src/main/java/com/locuslabs/sdk/llpublic/*`, `llprotected/*`); https://docs.atrius.com/docs/sdk-reference-docs-1

Java notes:
- Companion members are reached with `.Companion`: `LLConfiguration.Companion.getSingleton()`, `LLDependencyInjector.Companion.getSingleton()`, `LLMapPackFinder.Companion.installMapPack(...)`.
- Top-level constants are reached with `LLConstantsKt.PROGRESS_BAR_FRACTION_FINISH` and so on.
- Objects are reached with `.INSTANCE`, for example `LLNavigationPointForCurrentLocation.INSTANCE`.
- Kotlin properties become getters and setters (`setHideMapControls(true)`).

Kotlin note: all listener and callback types are plain Kotlin `interface`s, not `fun interface`s. In Kotlin you must implement them with `object : X { override fun … }`, because lambdas don't compile.

## Classes, objects and interfaces

| Symbol | Pkg | Description | Ref |
|---|---|---|---|
| `LLBuilding` | P | Building: `id`, `name`, `shouldDisplay`, `levels`, `defaultLevel`, `center` | venue-data-and-headless |
| `LLConfiguration` | P | Global configuration singleton (`LLConfiguration.singleton`) | installation, theming-and-ui |
| `LLCustomActionBehavior` | P | Enum `Search`, `POI` | custom-actions-and-deep-linking |
| `LLCustomActionDefinition` | P | Data class `(behavior, value, name, icon, normalColorHex)` | custom-actions-and-deep-linking |
| `LLCustomActionsContext` | P | Data class `(accountId, venueId)` passed to the provider | custom-actions-and-deep-linking |
| `LLCustomActionsProvider` | P | `suspend fun getCustomActions(context): List<LLCustomActionDefinition>?` (4.2.5+) | custom-actions-and-deep-linking |
| `LLDependencyInjector` | P | Global listener and handler singleton (`LLDependencyInjector.singleton`) | error-handling, displaying-the-map |
| `LLFailureCallback` | P | Base: `failureCallback(throwable)` | error-handling |
| `LLIsVenueAvailableOnDeviceCallback` | P | `successCallback(isAvailable: Boolean)` | venue-data-and-headless |
| `LLLatLng` | P | `LLLatLng(lat: Double, long: Double)`; `latitude`, `longitude` | map-interactivity |
| `LLLevel` | P | Floor: `id`, `ordinal`, `name`, `details`, `building` | venue-data-and-headless |
| `LLLocusMapsFragment` | P | The map (an AndroidX `Fragment`) | displaying-the-map |
| `LLMapPackFinder` | P | `installMapPack(accountId, mapPackName?, LLOnUnpackCallback)` (companion) | venue-data-and-headless |
| `LLNavAccessibilityType` | P | Enum `Accessible`, `Direct` | directions |
| `LLNavigationDatabase` | P | Headless routing | directions |
| `LLNavigationPoint` | P | Sealed base for route points | directions |
| `LLNavigationPointForCurrentLocation` | P | `object`: the user's current location | directions |
| `LLNavigationPointForPOI` | P | `(poiID: String)` | directions |
| `LLNavigationPointForPosition` | P | `(name, latitude, longitude, levelID)` | directions |
| `LLNavPath` | P | Route result: `transitTime()`, `segments(locale)`, `isNoRouteFound()` | directions |
| `LLOnClickAtLatLngListener` | P | `onClickAtLatLng(latLng: LLLatLng)` | map-interactivity |
| `LLOnFailureListener` | P | `onFailure(throwable)` | error-handling |
| `LLOnArrivalListener` | P | `onArrival()` (4.2.9+) | directions |
| `LLOnGetDirectionsCallback` | P | `successCallback(navPath: LLNavPath)` | directions |
| `LLOnGetLatestAssetDataListener` | P | `successCallback(latestAssetData: LLVenueListEntry)` | venue-data-and-headless |
| `LLOnGetLatestAssetVersionListener` | P | `successCallback(latestAssetVersion: String)` | venue-data-and-headless |
| `LLOnGetPOIDetailsCallback` | P | `successCallback(poi: LLPOI)` | points-of-interest |
| `LLOnGetPOIListCallback` | P | `successCallback(pois: List<LLPOI>)` | points-of-interest |
| `LLOnGetSearchResultsCallback` | P | `successCallback(pois: List<LLPOI>)` | search |
| `LLOnGetVenueDetailsCallback` | P | `successCallback(venue: LLVenue)` | venue-data-and-headless |
| `LLOnGetVenueListCallback` | P | `successCallback(venueList: LLVenueList)` | venue-data-and-headless |
| `LLOnMapUpdateListener` | P | `onMapDataUpdated()` | venue-data-and-headless |
| `LLOnMarkerClickListener` | P | `onMarkerClick(markerID: String)` | markers-and-icons |
| `LLOnRouteDeviationListener` | P | `onRouteDeviation(distanceInMeters: Double)` (4.2.9+) | directions |
| `LLOnPOIPhoneClickedListener` | P | `onPOIPhoneClicked(phone: String)` | points-of-interest |
| `LLOnPOIURLClickedListener` | P | `onPOIURLClicked(url: String)` | points-of-interest |
| `LLOnPositionChangedListener` | P | `onPositionChanged(latLng: LLLatLng?, level: LLLevel?)` | user-location-and-positioning |
| `LLOnProgressListener` | P | `onProgressUpdate(fractionComplete: Double, progressDescription: String)` | displaying-the-map |
| `LLOnUnpackCallback` | P | `onUnpack(didInstall: Boolean, throwable: Throwable?)` | venue-data-and-headless |
| `LLOnWarningListener` | P | `onWarning(throwable)` | error-handling |
| `LLUnknownLevelException` | P | `IllegalArgumentException` subclass with `levelID`, `venueID`; passed to `onWarningListener` (4.2.9+) | error-handling, user-location-and-positioning |
| `LLOperatingHoursClause` | P | `day`, `startTime`, `endTime`, `startHour`, `startMinute`, `endHour`, `endMinute`, `hours` | points-of-interest |
| `LLPOI` | P | Point of interest (see the field table) | points-of-interest |
| `LLPOIDatabase` | P | Headless POI list, details and search | points-of-interest, search |
| `LLPOIExtraButtonHandler` | P | Extra POI-view button (4 methods) | custom-actions-and-deep-linking |
| `LLQueueSubtype` | P | Lane: `id`, `displayText`, `isDefault`, `logo` (4.2.8+) | directions |
| `LLQueueType` | P | Queue type: `id`, `subtypes` (4.2.8+) | directions |
| `LLSegment` | P | Route step: `instruction`, `destination`, `distanceMeters`, `estimatedTimeMinutes`, `poiID`, `queueTypeID` | directions |
| `LLVenue` | P | Venue details: `id`, `assetVersion`, `venueFiles`, `name`, `details`, `category`, `venueCenter`, `buildings`, `hasDynamicPOIs`, `queueTypes`. Do **not** use its `venue` property (`llprivate` type) | venue-data-and-headless |
| `LLVenueDatabase` | P | Venue list, details, availability, latest versions | venue-data-and-headless |
| `LLVenueFiles` | P | Data class of 7 asset URLs; pass it through to `showVenue` | displaying-the-map |
| `LLVenueList` | P | `HashMap<String, LLVenueListEntry>` | venue-data-and-headless |
| `LLVenueListEntry` | P | `airportCode`, `assetVersion`, `beaconRegions`, `hasDynamicPOIs`, `hasDynamicSecurityWaitTimePOIs`, `id: String?`, `locale`, `name`, `positioningSupported`, `files` | venue-data-and-headless |
| `LLWeeklyOperatingHours` | P | `clauses: List<List<LLOperatingHoursClause>>` | points-of-interest |
| `LLBeaconRegionEntry` | **Pr** | `(uuid)`; the type of `LLVenueListEntry.beaconRegions` | venue-data-and-headless |
| `awaitPOI(venueID, poiID)` | **Pr** | Top-level suspend wrapper for `getPOIDetails` | venue-data-and-headless |
| `awaitVenueList()` | **Pr** | Top-level suspend wrapper for `getVenueList` | venue-data-and-headless |

## `LLLocusMapsFragment` methods

| Method | Description | Ref |
|---|---|---|
| `showVenue(venueID: String, assetVersionToDownload: String, venueFilesToDownload: LLVenueFiles)` | Load or switch venue. Re-entrant. Call after the view exists | displaying-the-map |
| `showPOI(poiID: String)` | Open the POI view (needs map-ready) | points-of-interest |
| `showSearchResults(query: String)` | Show search results on the map (needs map-ready) | search |
| `showDirections(origin: LLNavigationPoint?, destination: LLNavigationPoint?, accessibilityType, selectedQueueSubtypes)` | Route guidance UI | directions |
| `showDirectionsSummary(origin?, destination?, accessibilityType, selectedQueueSubtypes)` | Route summary UI | directions |
| `showMultipointDirections(origin?, destinations: List<LLNavigationPoint?>, accessibilityType, selectedQueueSubtypes)` | Multi-stop guidance (4.2.7+) | directions |
| `showMultipointDirectionsSummary(...)` | Multi-stop summary (4.2.7+) | directions |
| `changeMapParams(latLng: LLLatLng?, levelID: String?, zoomRadius: Int?)` | Camera, floor and zoom | map-interactivity |
| `getMapLatLng(): LLLatLng`, `getMapLevelId(): String?`, `getMapZoomRadius(): Double` | Read camera and level | map-interactivity |
| `zoomIn()`, `zoomOut()`, `panMapCamera(direction: String)` | Programmatic zoom and pan (undocumented) | map-interactivity |
| `showMarker(markerID: String, ordinal: Int, position: LLLatLng, bitmap: Bitmap, onMarkerClickCallback: LLOnMarkerClickListener? = null)` | Add a marker | markers-and-icons |
| `overrideMapBadge(poiID: String, bitmap: Bitmap)` | Replace a POI icon | markers-and-icons |
| `setCurrentLocation(latLng: LLLatLng?, levelID: String?)` | Blue dot. `(null, null)` removes it | user-location-and-positioning |
| `setCurrentLocation(latLng: LLLatLng?, levelID: String?, horizontalAccuracyMeters: Double?)` | 4.2.9+: also draws the accuracy ring (capped at 30 m) | user-location-and-positioning |
| `setPositioningEnabled(isEnabled: Boolean)` | Enable or disable positioning | user-location-and-positioning |
| `setShowQueueSelectionUI(Boolean)`, `getShowQueueSelectionUI()` | Security-lane picker on/off | directions |
| `hasBackStackItems(): Boolean`, `popBackStack()` | Back handling (required) | displaying-the-map |
| Deprecated: `loadVenue(...)`, `showDirections(originPOIID: String, destinationPOIID: String, …)`, `showMarker(markerID, levelID: String, …)` (2 overloads) | Use the replacements above | migration-and-versions |
| Do not use: `mapView`, `llViewModel`, `llState()` | Testing or internal; they expose MapLibre or `llprivate` types | displaying-the-map |

## `LLDependencyInjector.singleton` properties

`onFailureListener`, `onWarningListener` (error-handling) · `onRouteDeviationListener`, `onArrivalListener` (4.2.9+; directions) · `onInitializationProgressListener`, `onLevelLoadingProgressListener` (displaying-the-map) · `onClickAtLatLngListener` (map-interactivity) · `onMapUpdateListener` (venue-data-and-headless) · `onPositionChangedListener` (user-location-and-positioning) · `onPOIURLClickedListener`, `onPOIPhoneClickedListener` (points-of-interest) · `poiExtraButtonHandler`, `customActionsProvider` (custom-actions-and-deep-linking). All are nullable `var`s; set `null` to clear.

## `LLConfiguration.singleton` members

| Member | Default | Ref |
|---|---|---|
| `applicationContext: Context?` (set first), `requireApplicationContext()` | `null` | installation |
| `accountID: String?` (non-null setter), `requireAccountID()` | `null` | installation |
| `hideMapControls` | `false` | theming-and-ui |
| `hideFollowMeModeButton: Boolean?` | `null` | theming-and-ui |
| `hideDirectionsSummaryControls`, `hideDirectionsSummaryAccessibilityControls` | `false` | directions |
| `preventInitialPanAndZoom` | `false` | map-interactivity |
| `cameraAnimationDurationMilliseconds: Long` | `250L` | map-interactivity |
| `followMeCameraRadiusInMeters: Int` | `35` | user-location-and-positioning |
| `distanceFromCurrentLocationToNavPathRequiredToRecalculateRouteInMeters: Int` | `10` | user-location-and-positioning |
| `offRouteDistanceThresholdInMeters: Int` | `10` (4.2.9+; ≤ 0 ignored) | directions |
| `continuousCourseUp: Boolean` | `true` (4.2.9+) | user-location-and-positioning |
| `relativeStepDirections: Boolean` | `false` (4.2.10+) | directions |
| `darkMode` | `false` | theming-and-ui |
| `llUIThemeDefaultFilePathRelativeToAssetsDir` | `"locuslabs/lluithemes/default.json"` | theming-and-ui |
| `llUIThemeDarkFilePathRelativeToAssetsDir` | `"locuslabs/lluithemes/dark.json"` | theming-and-ui |
| `customActionsFilePathRelativeToAssetsDir` | `"locuslabs/llplaces/defaultLLCustomActions.json"` | custom-actions-and-deep-linking |
| `enableWorldView` | `true` | custom-actions-and-deep-linking |
| `worldViewHighContrast` | `false` | custom-actions-and-deep-linking |
| `worldViewMinZoomOverride: Double?` | `12.0` | custom-actions-and-deep-linking |
| `worldViewClampPan` | `true` | custom-actions-and-deep-linking |
| `worldViewMaxPanMilesOverride: Double?` | `null` | custom-actions-and-deep-linking |
| `worldViewTileHostOverride: String?` | `null` | custom-actions-and-deep-linking |
| `disableBookParkingPOIButtons` | `false` | points-of-interest |
| `maxSearchResults: Int` | `20` | search |
| `cachePrimer: List<String>?` | `listOf("gate")` | search |
| `doShowAboutOnShake`, `doLogMapbox`, `doLogHTTP`, `preventInfinitelyRepeatingAnimations`, `doPreventDebouncingAnalyticsEvents` | `false` | theming-and-ui, troubleshooting-and-faq |
| `setAnalyticsUserPropertyString(key: String, value: String?)`, `resetAnalyticsUserProperties()` | — | analytics |
| `purgeDiskCache()`, `purgeLocusLabsSharedPreferences()` | — | venue-data-and-headless |
| `assetStage` | `"PROD"`; don't change | theming-and-ui |
| `analyticsServerType` | Don't use (`llprivate` type) | analytics |
| Deprecated: `grabCustomerId`, `grabStyles` | no-ops | migration-and-versions |

## Database methods

| Method | Notes | Ref |
|---|---|---|
| `LLVenueDatabase.getVenueList(callback)` / `suspend getVenueList(): LLVenueList` | Sync callback / suspend | venue-data-and-headless |
| `LLVenueDatabase.getVenueDetails(venueID, LLOnGetVenueDetailsCallback)` | Sync | venue-data-and-headless |
| `LLVenueDatabase.isVenueAvailableOnDevice(venueID, cb)` / `suspend isVenueAvailableOnDevice(venueID)` | | venue-data-and-headless |
| `LLVenueDatabase.isVersionOfVenueAvailableOnDevice(venueID, assetVersion, cb)` / suspend overload | | venue-data-and-headless |
| `LLVenueDatabase.getLatestAssetVersion(venueID, LLOnGetLatestAssetVersionListener)` | Sync | venue-data-and-headless |
| `LLVenueDatabase.getLatestAssetData(venueID, LLOnGetLatestAssetDataListener)` | Async, callback on Main | venue-data-and-headless |
| `LLPOIDatabase.getPOIList(venueID, cb)`, `getPOIDetails(venueID, poiID, cb)` | Sync | points-of-interest |
| `LLPOIDatabase.getSearchResults(venueID, searchTermsToORThenAND, latitude?, longitude?, levelID?, locale, cb)` | Sync | search |
| `LLNavigationDatabase.getDirections(venueID, origin, destination, accessibilityType, selectedQueueSubtypes, cb)` | Sync. A deprecated POI-ID overload exists | directions |
| `LLNavigationDatabase.getMultipointDirections(venueID, origin, destinations, accessibilityType, selectedQueueSubtypes, cb)` | Sync | directions |
| `LLNavigationDatabase.setCurrentLocation(latLng?, venueID?, levelID?)` | Per-instance override | directions |
| `LLPOI.availableQueueSubtypeIds(queueTypeId: String): List<String>` | 4.2.8+ | directions |

## Constants (top-level in `LLConstants.kt`, P)

| Constant | Value | Ref |
|---|---|---|
| `PROGRESS_BAR_FRACTION_START` / `PROGRESS_BAR_FRACTION_FINISH` | `0.0` / `1.0` | displaying-the-map |
| `FRACTION_TO_PERCENT_CONVERSION_RATIO` | `100` | displaying-the-map |
| `POI_SENSOR_STATUS_OPEN` / `_CLOSED` / `_UNAVAILABLE` | `1` / `2` / `3` | points-of-interest |
| `LL_QUEUE_TYPE_SECURITY_LANE` / `LL_QUEUE_TYPE_IMMIGRATION_LANE` | `"SecurityLane"` / `"ImmigrationLane"` | directions |
| `LL_SECURITY_LANE_GENERAL`, `_TSAPRE`, `_CLEAR`, `_PRIORITY`, `_FAST_TRACK`, `_SKY_PRIORITY`, `_LOCUS_PRIORITY` | `general`, `tsapre`, `clear`, `priority`, `fastTrack`, `skyPriority`, `locusPriority` | directions |
| `LL_IMMIGRATION_LANE_RESIDENT`, `_VISITOR`, `_GLOBAL_ENTRY` | `resident`, `visitor`, `globalEntry` | directions |
| `LL_IMMIGRATION_LANE_GLOBAL` | `"global"`, deprecated | migration-and-versions |

## Present but not usable

- `OnAnalyticsEventListener` (P): nothing in the public DI accepts it in 4.2.10.
- `LLPOI.mobileOrderingURL`: `String?` from 4.2.9 (it was the internal `llprivate.Link?` in 4.2.8, so it is no longer a "present but not usable" case).
- `llPublicDI()` and `llConfig()`: these are **`llprivate`** helpers that appear in some doc samples. Use `LLDependencyInjector.singleton` and `LLConfiguration.singleton`.
