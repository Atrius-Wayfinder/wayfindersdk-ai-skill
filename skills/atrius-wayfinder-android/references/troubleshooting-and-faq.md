# Troubleshooting, FAQ, privacy and security, support

Symptom-to-fix tables for build and runtime problems, the FAQ, privacy notes, and how to contact Atrius support.

Sources:
- https://docs.atrius.com/docs/support-5
- https://docs.atrius.com/docs/faq-4
- https://docs.atrius.com/docs/help-desk-1
- https://docs.atrius.com/docs/security-policy-1
- https://docs.atrius.com/docs/overview-5 (privacy policy)
- https://docs.atrius.com/docs/sdk-map-update-process-1
- SDK 4.2.10 source and published artifact metadata (build errors), `LLLocusMapsFragment.kt`, `LLUtil.isNetworkAvailable`

## Build-time problems

| Symptom | Cause | Fix |
|---|---|---|
| `Could not find com.locuslabs:locuslabs-android-sdk:4.2.10` | GitLab Maven repository missing, or declared in the wrong place | Add it to `dependencyResolutionManagement` (installation.md) |
| HTTP 401/403 from gitlab.com | Token missing or wrong, or header name not `Deploy-Token` | Add `gitLabDeployToken=uyYcyrT7LQiJ7HLH8z6A` to `gradle.properties` and use header auth named `Deploy-Token` |
| `Dependency … requires libraries and applications that depend on it to compile against version 37` (`checkAarMetadata`) | compileSdk < 37 | `compileSdk = 37` |
| `requires Android Gradle plugin 8.9.1 or higher` | Old AGP (androidx.activity 1.13.0 is forced by the SDK) | Upgrade AGP |
| `Module was compiled with an incompatible version of Kotlin … 2.2.0, expected …` | Kotlin < 2.1 | Kotlin Gradle plugin 2.1+ (2.2.x recommended) |
| `class file has wrong version 65.0, should be 61.0` | Gradle on JDK 17 compiling Java that references SDK classes | Run Gradle with JDK 21 |
| Duplicate or conflicting MapLibre/Mapbox classes | App uses a different MapLibre or Mapbox GL | Align on MapLibre 11.13.5, or isolate. After moving off old Mapbox-based SDKs (< 3.2.23), clear the Gradle caches |
| `RepositoriesMode.FAIL_ON_PROJECT_REPOS` error after adding `flatDir` | Project-level repositories (old GRAB or Navigator AARs) | Use `implementation(files("libs/x.aar"))`, or move the repository to settings |

## Runtime problems

| Symptom | Likely cause | Fix |
|---|---|---|
| `IllegalStateException: LLConfiguration.applicationContext/accountID must be set…` | No `Application` init, or the manifest lacks `android:name` | Initialise in `Application.onCreate` (installation.md) |
| Map stays blank; the progress listener never reaches 1.0 | `showVenue` never called, called before the view existed, or a load failure | Use the started-callback pattern. Set `onFailureListener` to see the error |
| `UninitializedPropertyAccessException` from `showVenue` | Called before the fragment's `onViewCreated` | Wait for the fragment to reach STARTED |
| `IllegalStateException: LLLocusMapsFragment should not be called until … PROGRESS_BAR_FRACTION_FINISH` | Visual API called too early | Call it from the map-ready callback |
| "No venue list available on device and no Internet" on a device that is online | `ACCESS_NETWORK_STATE` missing, so the SDK assumes it is offline | Add the permission |
| First launch offline fails | No cache and no map pack | Ship a map pack, or show an "internet required" state |
| Back gesture closes the screen instead of closing a POI or route; "Edit/End route" exits | Back handled in `onBackPressed()` (not called on predictive back) or not handled at all | `OnBackPressedDispatcher` / `BackHandler` → `hasBackStackItems()`/`popBackStack()` |
| POI website, phone or "Order Online" taps do nothing | Listeners not set | Set `onPOIURLClickedListener` / `onPOIPhoneClickedListener` |
| No blue dot | The SDK doesn't locate the user | Feed positions with `setCurrentLocation` after map-ready, and check the level-ID mapping |
| Blue dot ignored | `setPositioningEnabled(false)` was called earlier | `setPositioningEnabled(true)` |
| UI freezes on first venue list or search | Synchronous headless APIs on the main thread with a cold cache | Use the suspend `getVenueList()` or IO wrappers (venue-data-and-headless.md) |
| Map empty after rotation | `showVenue` not called for the new fragment view | Reload per view (displaying-the-map.md). Requirements specify portrait |
| Compose: `IllegalStateException` about the view not being within a FragmentActivity | Host is `ComponentActivity` | Use `AppCompatActivity` or `FragmentActivity` |
| Custom theme fails to load or the venue errors on load | Light theme file missing keys | Start from the full default theme (theming-and-ui.md) |
| `JsonParseException: Expected custom actions file…` | Path or JSON wrong, or an unknown `behavior` | Fix the file (custom-actions-and-deep-linking.md) |
| Unexpected surroundings (roads, water) around the venue | World View on by default since 4.2.7 | `LLConfiguration.singleton.enableWorldView = false` before `showVenue` |
| Your own `Log.d/i/w/e` calls vanish in minified builds | The 4.2.8 consumer rule stripped them app-wide | Upgrade to 4.2.9+ (rule removed). On 4.2.8 use `Log.println`/`Log.v` or a crash reporter |
| No SDK output in logcat at all | Since 4.2.9 the SDK logs nothing (compiled out of the release AAR) | Use `onFailureListener` / `onWarningListener` |
| Blue dot stays put and `onWarningListener` gets `LLUnknownLevelException` | The provider reported a floor ID that isn't a venue level (often outdoors), so the position is ignored (4.2.9+) | Map provider floors to Wayfinder `LLLevel.id`s, or send `setCurrentLocation(null, null)` when outdoors |
| Blue dot changes floor ~1.5 s late | Floor debounce (4.2.9+): new floor needs 2 consecutive reports or 1.5 s | Expected |
| POI missing on 4.2.8 but present on 4.2.9+ | It had a link of an unsupported type; now only that link is skipped, with an `onWarningListener` warning | Upgrade |
| `poi.mobileOrderingURL?.url` no longer compiles | It is `String?` since 4.2.9 | Use `poi.mobileOrderingURL` |
| Search `eat:pizza` returns nothing | On 4.2.8 category queries were fuzzy-matched | Upgrade to 4.2.9+ (search.md) |
| Steps say "Proceed northwest 300 feet" and you want "Turn left" | `relativeStepDirections` is off by default (4.2.10) | `LLConfiguration.singleton.relativeStepDirections = true`; only for routes calculated with a blue dot |
| Activity leak reported by LeakCanary | Activity captured in `LLDependencyInjector.singleton` listeners | Clear listeners in `onDestroy` |

## Map data issues

Open the map, type `about:` in the search bar or tap the Atrius logo, and screenshot the dialog (SDK version, local and server map versions). Send it with a description to **help@atrius.com**. If the local version is older than the server version, load the venue online, wait 10–20 s, then reload.

## FAQ

- **SDK size?** About 3.5 MB plus dependencies. MapLibre is the largest, at about 3–4 MB. Map packs add about 3–7 MB per venue.
- **Faster first display?** Preload with a tiny or invisible map and remove it after `PROGRESS_BAR_FRACTION_FINISH`, or ship a map pack.
- **Tablets or landscape?** Not supported (requirements: phones, portrait).
- **Which venues can I load?** Those returned by `LLVenueDatabase.getVenueList()` for the account ID.
- **Is `llprotected` OK to use?** Only knowingly. It may change in minor releases. `llprivate` must never be used.

## Privacy and security

- The SDK collects anonymous usage analytics with no PII: SDK version, OS, and app activity and usage. Atrius states GDPR and CCPA compliance. Privacy policy: https://www.acuitybrands.com/privacy-statement
- Never send PII through `setAnalyticsUserPropertyString`.
- The GitLab deploy token is published by Atrius and is not a secret; committing it is fine.
- Atrius may block abusive IPs.

## Support

- Email **help@atrius.com**. The support team typically replies within 24 hours.
- Include the SDK version (4.2.10), device and OS, the venue ID, an `about:` screenshot, and the stack traces from `onFailureListener`.
- Account IDs, map packs, localised venues and map styling changes are all requested through help@atrius.com or the user's account manager.
