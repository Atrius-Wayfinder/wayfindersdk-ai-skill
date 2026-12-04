# API index (SDK 4.2.10, Swift spellings)

This is an alphabetical index of every public symbol used in this skill, plus other public 4.2.10 API, with Swift spellings and the reference file that covers each one.

- Everything here was checked against the 4.2.10 public headers. Swift names come from the synthesized Swift interface of those headers.
- The Objective-C selector is given where it differs meaningfully.
- **If a symbol isn't listed here, assume it doesn't exist in 4.2.10.**
- File keys:
  - DM = displaying-the-map
  - MI = map-interactivity
  - POI = points-of-interest
  - S = search
  - D = directions
  - UL = user-location-and-positioning
  - VD = venue-data-and-headless
  - CA = custom-actions-and-deep-linking
  - MK = markers-and-icons
  - TH = theming-and-ui
  - L10N = localization
  - A11Y = accessibility
  - AN = analytics
  - INT = integrations
  - MIG = migration-and-versions
  - TS = troubleshooting-and-faq
  - INST = installation

## Classes and protocols

- `LLAccessibilityIdentifier` constants: `llAccessibilityIdentifierMapViewBackButton` and 9 more `String` UI-test identifiers. [A11Y]
- `LLAirline`: `name`, `smallLogo`. Flight display model; undocumented. [—]
- `LLBeacon`: Beacon model (`uuid`, `majorId`, `minorId`, `rssi`, `floorId`, `position`). Internal use. [—]
- `LLBeaconDetection`: `startMonitor()`, `stopMonitor()`. Undocumented; avoid. [—]
- `LLBuilding`: `buildingId`, `name`, `floors: [LLFloor]!`, `defaultFloorId`, `getFloorId(forOrdinal:)`, `getFloorId(forCLFloor:)`. [VD]
- `LLBuildingDelegate`: legacy delegate (`building(_:floorList:)`, `building(_:floorLoaded:)`). Use `floors` instead. [VD]
- `LLBuildingInfo`: `buildingId`, `name`. [VD]
- `LLCircle`: circle overlay. `LLCircle()`, `position`, `radius` (m), `fillColor`, `strokeColor`, `strokeWidth`, `map`. [MK]
- `LLConfiguration`: `LLConfiguration.shared()` (Objective-C `sharedConfiguration`). Members:
  - `language`
  - `assetsOverrideBundle`
  - `cancelButtonLabel`
  - `currentLevelFadeDuration`, `currentLevelFadeDelay`
  - `offRouteDistanceThresholdInMeters: Double` (default 10; above 15 is treated as 15; zero, negative or NaN is ignored with a warning). [D]
  - `rerouteHysteresis: Bool` (default `true`, 4.2.9+). [D]
  - `relativeStepDirections: Bool` (default `false`, 4.2.10+). [D]
  - `cachedImage(fromSDKBundle:)`
  - `clearCache()` (image cache)
  - `sdkBundleName`
  - `bottomBarGrabButtonLabel` (deprecated)

  [L10N, TH, MIG]
- `LLConstants`: header for the `NOTIFICATION_*` constants and `LLPositioningSensorAlgorithm`. [UL]
- `LLCurvedPath`: `curves`, `addCurve(_:)`. [MK]
- `LLDirectionsRequest`: route request. Members:
  - `init(start: LLPosition, end: LLPosition)`, `init(start: LLPosition, end: [LLPosition])`
  - `startPosition`, `endPosition`, `endPositions`
  - `forceWheelchairAccessibleRoute`
  - `setQueueSubtypeIds(_:forQueueTypeId:)`, `queueRoutingOptions`

  [D]
- `LLFlight`, `LLFlightType` (`LLFlightTypeArriving`, `LLFlightTypeDeparting`): flight info used with `mapView.departingFlight` / `flights`. Undocumented. [—]
- `LLFloor`: `floorId`, `name`, `ordinal`, `floor`, `buildingId`, `venueId`, `listBeaconsCompletion(_:)`. [VD]
- `LLFloorDelegate`: legacy (`floor(_:mapLoaded:)`, `floor(_:beaconList:)`). [—]
- `LLFloorInfo`: `floorId`, `name`, `details`, `floor`. [VD]
- `LLIconButton`: `NSObject` describing an extra POI-sheet button. `LLIconButton(icon:label:action:)`, `LLIconButton(icon:label:analyticsLabel:analyticsValue:action:)`. [POI]
- `LLImages`: `getImageURL(_:)`, `getImageURL(_:forWidth:andHeight:)`, `getImageURLCenterCrop(_:forWidth:andHeight:)`. Image URL helpers; undocumented. [—]
- `LLLatLng`: `LLLatLng(lat: NSNumber, lng: NSNumber)` (`init!`), `lat`, `lng`, `distance(_:)`, `bearing(_:)`, `geohash`. [UL, MI]
- `LLLocation`: base of `LLVenue`/`LLBuilding`/`LLFloor`. `identifier`, `name`, `details`, `address`, `website`, `hours`, `phone`, `category`, `keywords`, `access`, `attributes`. [VD]
- `LLLocationAuthorizationPermissionToRequest`: `.always`, `.whenInUse` (default). [UL, INST]
- `LLLocusLabs`: global singleton, accessed as `LLLocusLabs.setup()`. [INST, UL, AN, A11Y]
  - Account and version: `accountId`, `installId`, `LLLocusLabs.version()`, `LLLocusLabs.reset()`
  - Location: `locationAuthorizationPermissionToRequest`, `useBestForNavigation`, `useHeading`, `disableFollowMeMode`, `positionUpdatesDelay`
  - ~~`showHighContrastMap`~~ was **removed in 4.2.9**; use `LLMapView.worldViewHighContrastEnabled`
  - Analytics: `setAnalyticsUserProperty(_:forName:)`, `resetAnalyticsUserProperties()`, `anyAnalyticsEvents(toSend:)`, `sendAllAnalyticsEvents(_:)`
  - Other: `delegate` (`LLLocusLabsDelegate`), `poiCheckinDelegate`, `login(_:)`, `logout(_:)`
  - Deprecated: `idfa`, `grab*`
- `LLLocusLabsDelegate`: `locusLabs(_:loginSuccessful:)`, `locusLabs(_:logoutSuccessful:)`. Person login; undocumented. [—]
- `LLLogger`: `LLLogger.default()`, `logLevel: LLLogLevel`, `logTopics: LLLogTopic`, `logMessagePrefix`. [TS]
- `LLLogLevel`: `.unknown`, `.none`, `.error`, `.warn`, `.info`, `.debug`, `.verbose`, `.trace`. [TS]
- `LLLogTopic`: `.allTopics`, `.noSpecificTopic`, `.positioning`, `.loading`, `.analytics`, `.mapRendering`. [TS]
- `LLMap` (`mapView.map`): `radius`, `centerPosition`, `heading`, `floorId`, `venueId`, `buildingId`, `zoom(toExtentOfPositions:)`. `center` and `getOrdinalForFloorId(_:)` are deprecated. [MI, MK]
- `LLMapPack`: bundled map packs. [VD]
  - Static: `LLMapPack.mapPackInstall(completionBlock:)` / `try await LLMapPack.mapPackInstall()`, `mapPackNewestAvailable()`
  - Initializers: `LLMapPack(newestAvailableWithDirectory:)`, `LLMapPack(newestAvailableWith:)`, `LLMapPack(path:)`
  - Instance: `path`, `version()`, `installedVersion()`, `needsInstall()`, `install(completionBlock:)`
- `LLMapPackFinder`: `LLMapPackFinder(directory:)`, `mapPackFilenamePattern()`, `directory`, `mapPackPaths()`, `newestMapPackPath()`. [VD]
- `LLMapTips`, `LLMapTipsPopupMethod` (`.default`, `.push`, `.modal`): undocumented map tips UI (`mapView.mapTipsNavigationController`, `mapTipsPopupMethod`). Avoid. [—]
- `LLMapView`: the map `UIView`. Initializer: `LLMapView(frame:)` (`init!`). Members by area:
  - **Core:** `delegate`, `map`, `venue`
  - **Camera and floor:** `mapCenter`, `mapRadius`, `levelSelected(_:)` [MI]
  - **POIs and search:** `showPoi(byPoiId:)`, `show(_:)` (Objective-C `showPoi:`), `smartSearch(_:)`, `cancelUserSearch()` [POI, S]
  - **Directions:** `openNavigationView(withStart:andEnd:)`, `openNavigationView(withStart:andEnd:andCurrent:)`, `openNavigationView(with:)`, `navigate(fromStart:end:)`, `showMultipointDirections(_:error:)`, `cancelUserNavigation()`, `navigationDisclaimer`, `showQueueSelectionUI` [D]
  - **Positioning:** `positioningEnabled`, `startInFollowMeMode`, `positionManager` [UL]
  - **UI flags:** `bottomBarHidden`, `showBackButton`, `hasBackStackItems` (readonly), `popBackStack()`, `showTopSafeAreaOverlay`, `showNavButton`, `hideMapControls`, `hideDirectionsSummaryControls`, `recommendedPlacesHidden`, `compassEnabled`, `structureLabelsEnabled` [DM]
  - **Theme:** `theme`, `darkMode`, `setDarkMode(_:theme:)` [TH]
  - **World View:** `worldViewEnabled`, `worldViewHighContrastEnabled`, `worldViewClampPan`, `worldViewMaxPanMilesOverride`, `worldViewMinZoomOverride` [CA]
  - **Places:** `refreshPlaces()` [CA]
  - **User POIs:** `addUserPOI(_:userLabel:)`, `removeUserPOI(_:)` [POI]
  - **State:** `isLoadingMap`, `isLoadingDirections`, `willInitializeDirections`
  - **Other:** `shouldAllowSpaceForStatusBar`, `departingFlight`, `flights`, `didTap(_:)` (programmatic marker tap), `shouldShowClosestBeacon`
  - **Deprecated:** `sessionId`, `desaturationGreyscale`, `showSecurityTypeSelectionUI`
- `LLMapViewDelegate` (all optional): [DM, MI, POI, MK, CA]
  - `mapViewReady(_:)`
  - `mapView(_:venueUpdated:)`
  - `mapView(_:didTap:) -> Bool` (marker; Objective-C `mapView:didTapMarker:`)
  - `mapView(_:didTapAt:)` (`LLLatLng`; Objective-C `mapView:didTapAtLatLng:`)
  - `mapView(_:didTapAt:)` (`LLPosition`; Objective-C `mapView:didTapAtPosition:`)
  - `mapView(_:didTapPOI:) -> Bool`
  - `mapView(_:additionalViewsForPOI:) -> [Any]!`
  - `mapViewDidClickBack(_:)`
  - `mapView(_:didDeviateFromRouteByDistance:)` (`Double`, metres; 4.2.10, main thread) [D]
  - `mapViewDidArriveAtDestination(_:)` (4.2.10, main thread) [D]
  - `mapView(_:floorChanged:)`
  - `mapView(_:modeChanged:)`
  - `mapView(_:markerIconUrlFor:) -> String!` (Objective-C `mapView:markerIconUrlForPOI:`)
  - `mapView(_:isSponsoredSearchResult:) -> Bool`
  - `presentingController(for:for:) -> UIViewController!` (Objective-C `presentingControllerForMapView:forContext:`)
  - `mapViewPath(forPlacesConfiguration:) -> String!`
  - `mapView(_:willPresentPlaces:) -> [Any]!`
  - `mapView(_:willPresentSearchSuggestions:) -> [String]!`
  - Deprecated: `mapView(_:markerAnchorForPOI:)`
- `LLMapViewMode`: `LLMapViewModeNormal`, `LLMapViewModeNavigation`. [MI]
- `LLMapViewPresentationContext`: `.alert`, `.checkIn`, `.vouchers`, `.POI`. [DM]
- `LLMapViewPreferences`: `LLMapViewPreferences.shared()`, keys `.pointPOIsHideForRadiusGreaterThan` and `.pointPOIsResize`. Deprecated, unused since 3.0. [MIG]
- `LLMarker`: marker overlay. `LLMarker()`, `position` (`LLPosition`), `iconUrl`, `userData`, `anchor` (`LLPoint`), `opacity`, `minScale`, `maxScale`, `map`. `floorId` is deprecated. [MK]
- `LLMultiTermSearchResults`: `results`, `otherResults`, `queryTerms`, `hasMore()`. [S]
- `LLMultipointDirectionsErrorCode`: `.notEnoughPositions`, `.invalidPosition`, `.routeNotFound`. [D]
- `LLNavigation` / `LLNavigationDelegate`: legacy `initTracking()` / `navigationStarted(_:endPoint:)`. Undocumented; avoid. [—]
- `LLNavigationPath`: `waypoints`, `distance` (m), `eta` (min). `navigationPoints` holds a non-public type, so don't use it. [D]
- `LLOperatingHours`: `day`, `startHour`, `startMinute`, `endHour`, `endMinute`, `startIsAm`, `endIsAm`, `startTime`, `endTime`, `hours`, `isOpen24Hours`. [POI]
- `LLOverlay`: base overlay class. `identifier`, `map` (weak). `LLOverlay(map:)` is deprecated. [MK]
- `LLPath`: `LLPath()`, `add(_:)`, `points()`. [MK]
- `LLPerson`, `LLPersonLoader`, `LLPersonLoaderDelegate`: person/login models. Undocumented. [—]
- `LLPlace`: custom action. `LLPlace(behavior:values:displayName:icon:)` (`init!`), `behavior`, `values`, `displayName`, `icon`. [CA]
- `LLPlaceBehavior`: `.search`, `.POI`. [CA]
- `LLPOI` (subclass of `LLSearchResult`): full POI. See the property table in [POI]. Includes `availableQueueSubtypeIds(queueTypeId:)` [D] and `mobileOrderingUrl`. [POI]
- `LLPOICheckinDelegate`, `LLPOICheckinButtonOptions`: check-in integration (`LLLocusLabs.poiCheckinDelegate`). Undocumented. [—]
- `LLPOIData` (protocol): `poiId`, `name`, `position`, `gate`, `terminal`. [S]
- `LLPOIDatabase` (`venue.poiDatabase()`): `loadPOI(_:completion:)` (also `async`), `loadPOI(_:)` (delegate), `loadPois(_:with:)`, `loadAllPois(_:)`, `delegate`. Since 4.2.9 also `loadPOI(_:resultHandler:)`, `loadPois(_:resultHandler:)`, `loadAllPois(resultHandler:)`, which pass an `Error?` on failure. [POI, VD]
- `LLPOIDatabaseDelegate`: `poiDatabase(_:poiLoaded:)`; since 4.2.9 also `poiDatabase(_:poiLoadFailed:error:)` (`NSError`). [POI]
- `LLPoint`: `LLPoint(x:y:)`, `x`, `y`. Used for marker `anchor`. [MK]
- `LLPolycurve`: `floorId`, `curvedPath`, `strokeWidth`, `strokeColor`, `map`. [MK]
- `LLPolyline`: `floorId`, `path`, `strokeWidth`, `strokeColor`, `map`. [MK]
- `LLPosition`: `LLPosition(floorId:latLng:)`, `LLPosition(floorId:latLng:name:)` (`init!`). Properties: `latLng`, `floorId`, `buildingId`, `venueId`, `name`, `heading`, `errorRadius`, `nearVenue`. [D, UL]
- `LLPositionManager`: `LLPositionManager(venues:)`, `LLPositionManager(venuesBeaconsOnly:)`, `delegate`, `activePositioning`, `passivePositioning`, `positioningAvailable`, `venues`. `positioningEnabled` is deprecated. [UL]
- `LLPositionManagerDelegate`: `positionManager(_:positionChanged:)`, `positionManager(_:positioningAvailable:)`. [UL]
- `LLPositioningSensorAlgorithm`: `LLPositioningSensorAlgorithmInternal`, `LLPositioningSensorAlgorithmExternal`. `LLPositioningSensorAlgorithmHybrid` is deprecated. Use `.rawValue` to build the `NSNumber`. [UL]
- `LLQueueType`: `typeId`, `subtypes`. `categoryId` and `types` are deprecated. [D]
- `LLQueueSubtype`: `subtypeId`, `displayText`, `logo`, `isDefault`. `typeId` is deprecated. [D]
- `LLSearch` (`venue.search()`): [S]
  - `delegate`, `searchInProgress`
  - `search(_:)` (delegate), `search(_:completion:)` (also `async`)
  - `multiTermSearch(_:)`, `search(withTerms:)`, `autocomplete(_:)`
  - `proximitySearch(_:lat:lng:)`, `proximitySearch(withTerms:floorId:lat:lng:)`
- `LLSearchDelegate`: [S]
  - `search(_:results:)`
  - `search(_:multiTermSearchResults:)`
  - `search(_:autocomplete:completetions:)` (the API spells it "completetions")
  - `proximitySearch(_:results:)`
  - `proximitySearch(withTerms:results:)`
  - `search(withTerms:results:)`
- `LLSearchResult`: `poiId`, `name`, `position`, `nearbyLandmark`. `gate` and `terminal` are deprecated. [S]
- `LLSearchResults`: `results`, `otherResults`, `query`, `hasMore()`. [S]
- `LLSensorStatus`: `LLSensorStatusOPEN`, `LLSensorStatusCLOSED`, `LLSensorStatusUNAVAILABLE`. [POI]
- `LLTheme`: `LLTheme.default()`, `LLTheme.dark()`, `LLTheme(fromPath:)`, plus the getters `getPropertyAsColor(_:)`, `getPropertyAsFont(_:)`, `getPropertyAsNumber(_:)`, `getPropertyAs(_:)`, `getPropertyAsDictionary(_:)`, `getProperty(_:)`. [TH]
- `LLThemeBuilder`: `LLThemeBuilder(theme:)`, `setProperty(_:value:)`, `loadProperties(from:)`, `theme`. [TH]
- `LLUserPreferences`: `LLUserPreferences.shared()`, `preferWheelchairAccessibleNavigation`, `setQueueSubtypeIds(_:forQueueTypeId:)`, `getQueueSubtypeIds(forTypeId:)`, `purge()`. [D, A11Y]
- `LLVenue` (subclass of `LLLocation`): [VD, D, S]
  - **Identity:** `venueId`, `airportCode`, `version`, `assetVersion`
  - **Structure:** `buildings`, `defaultBuildingId`, `position`, `getOrdinalForFloorId(_:)`, `isLatLng(inVenue:)`
  - **Data and search:** `search()`, `poiDatabase()`, `queueTypes`, `searchSuggestions`
  - **Routing:** `navigate(_:completion:)` (also `async`), `timeEstimate(_:completion:)` (also `async`), `timeEstimate(from:to:completion:)`, `navigate(from:to:)`, `navigate(from:toDestinations:)`, `updatePath(from:to:)`
  - **Positioning and capabilities:** `clearPosition()`, `positioningSupported`, `beaconRegions`, `hasDynamicPOIs`, `hasDynamicSecurityWaitTimePOIs`, `supportsStepwiseDirections`, `uber`
  - **Delegate:** `delegate`
  - **Deprecated:** `securityCategories`, `listBuildings()`, `loadBuilding(_:)`, `loadBuildingSync(_:)`, `timeEstimate(from:to:)`
- `LLVenueDatabase`: initializers `LLVenueDatabase(mapView:)` (`init!`) and `LLVenueDatabase()` (headless). Members:
  - **Loading:** `loadVenueAndMap(_:block:)`, `loadVenueAndMap(_:initialSearch:iconUrl:block:)`, `loadVenue(_:)`
  - **Listing venues:** `listVenues()`, `listVenues(completion:)` / `async`, `listVenues(forLocale:)`, `listVenues(forLocale:completion:)`
  - **Updates and cache:** `downloadConstraint`, `getLatestAssetVersion(_:block:)`, `isVenueAvailable(onDevice:forVersion:block:)`, `isVenue(onPhone:block:)`, `downloadLatestVenue(_:)`
  - **Other:** `delegate`
  - **Deprecated:** `getInstallId(_:)`

  [DM, VD]
- `LLVenueDatabaseDelegate`: [DM, VD]
  - `venueDatabase(_:venueList:)`
  - `venueDatabase(_:venueListFailed:)`
  - `venueDatabase(_:venueLoaded:)`
  - `venueDatabase(_:venueLoadStarted:)`
  - `venueDatabase(_:venueLoadCompleted:)`
  - `venueDatabase(_:venueLoadStatus:percentage:)`
  - `venueDatabase(_:venueLoadFailed:code:message:)`
- `LLVenueDelegate`: `venue(_:navigationPath:from:toDestinations:)`, `venue(_:timeEstimate:from:to:)`, `venue(_:update:from:to:)`, `venue(_:buildingList:)`, `venue(_:buildingLoaded:)`. [D]
- `LLVenueDownloadConstraint`: `.downloadViaWifiOrPhone`, `.downloadOnlyViaWifi`, `.disallowDownloading`. [VD]
- `LLVenueInfo`: `venueId`, `name`, `venueCode`, `locale`, `hasDynamicPOIs`, `hasDynamicSecurityWaitTimePOIs`, `positioningSupported`. `airportCode` is deprecated. [VD]
- `LLWaypoint` (subclass of `LLPosition`): `distance`, `eta`, `isDestination`, `isPortal`, `portalType`, `details`, `action`, `levelDifference`, `curvePath`, `securityCheckpoint`, `queueTypeId`, `poiId`. [D]

## Constants

- `LLDownloaderError`: `ACCOUNT_NOT_FOUND`, `VENUE_NOT_FOUND`, `CORRUPTED_VENUE_DATA`, `UNABLE_TO_STORE_FILE_LOCALLY`, `FILE_NOT_DOWNLOADED_CORRECTEDLY`, `DOWNLOAD_FAILURE`. [DM]
- Queue types: `LLQueueTypeSecurityLane`, `LLQueueTypeImmigrationLane`. [D]
- Security lanes: `LLSecurityLaneGeneral`, `LLSecurityLaneTSAPre`, `LLSecurityLaneClear`, `LLSecurityLanePriority`, `LLSecurityLaneFastTrack`, `LLSecurityLaneSkyPriority`, `LLSecurityLaneLocusPriority`. [D]
- Immigration lanes: `LLImmigrationLaneResident`, `LLImmigrationLaneVisitor`, `LLImmigrationLaneGlobalEntry`. `LLImmigrationLaneGlobal` is deprecated. [D]
- Deprecated aliases: `LLSecurityCategorySecurityLane`, `LLSecurityCategoryImmigrationLane`. [MIG]

## Notifications (`String` constants; wrap them with `NSNotification.Name(_:)`)

- `NOTIFICATION_SET_POSITIONING_SENSOR_ALGORITHM`: app → SDK. Switches between external and internal positioning. [UL]
- `NOTIFICATION_POSITION_SENSOR_POSITION_CHANGED`: app → SDK. External position (`latLng`, `floorId`, `errorRadius`, `heading`, `source`). [UL, INT]
- `NOTIFICATION_POSITION_HEADING_CHANGED`: app → SDK. External heading. [UL, INT]
- `NOTIFICATION_POSITION_CLEAR`: app → SDK. Removes the blue dot. [UL]
- `NOTIFICATION_POSITION_CHANGED`: SDK → app. `object` is the new `LLPosition`. [UL]
- `NOTIFICATION_CHANGE_POSITIONING_PARAMETERS`: app → SDK. Beacon algorithm tuning (advanced). [UL]
- `NOTIFICATION_CLOSEST_BEACON_CHANGED`, `NOTIFICATION_DID_ENTER_BEACON_REGION`, `NOTIFICATION_DID_EXIT_BEACON_REGION`: beacon internals. [—]
- `NOTIFICATION_POSITION_SENSOR_STATE_CHANGED`, `NOTIFICATION_POSITION_SENSOR_SERVICE_INTERRUPTION`: deprecated and unused. [—]

## Info.plist keys

- `NSLocationWhenInUseUsageDescription`: required. [INST]
- `MGLMapboxMetricsEnabledSettingShownInApp`: no longer needed (Mapbox-era). Don't add it. [INST]
- `NSLocationAlwaysAndWhenInUseUsageDescription`: only with `.always` permission, or for Locator beacon monitoring. [INST, INT]
- `BGTaskSchedulerPermittedIdentifiers`, `UIBackgroundModes` (`processing`): background analytics. [AN]

## Does NOT exist in 4.2.10 (common hallucinations)

- `LLLocusMapsViewController`, `LLMapViewController`, `WayfinderView`, and any SwiftUI view from the SDK.
- `LLMapView.load(...)`, `LLMapView(venueId:)`, `mapView.showDirections(...)`, `mapView.setCamera(...)`.
- `LLVenue.pois`, `LLVenue.floors`. Use `buildings` → `floors` and `poiDatabase().loadAllPois`.
- `LLIconButton.topIconButton(withPadding:image:andLabel:)`, and `addTarget` on `LLIconButton`.
- `setAnalyticsUserPropertyString(_:key:)` in Swift. The real name is `setAnalyticsUserProperty(_:forName:)`.
- `LLConfiguration.sharedConfiguration()` in Swift. The real name is `LLConfiguration.shared()`.
- `LLLocusLabs.showHighContrastMap` (removed in 4.2.9), a public method to force a route recalculation, and Android-style listener objects (`LLOnRouteDeviationListener`, `LLOnArrivalListener`). iOS uses `LLMapViewDelegate` methods.
