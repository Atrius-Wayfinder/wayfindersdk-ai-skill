# Accessibility: accessible routing, TalkBack, high contrast, host-app responsibilities

Covers what the SDK provides for accessibility and what the host app must do to keep it working.

Sources:
- https://docs.atrius.com/docs/accessibility-2
- https://docs.atrius.com/docs/android-release-notes (4.2.0 WCAG 2.2 AA work; 4.2.6–4.2.8 World View and arrival announcements)
- SDK 4.2.10 source: `LLNavAccessibilityType.kt`, `LLConfiguration.kt`, `LLLocusMapsFragment.kt` (pointer-gesture buttons, map content description)

## Accessible routes

- Users can switch between Direct and Accessible routes in the directions UI, unless you hide the toggle with `LLConfiguration.singleton.hideDirectionsSummaryAccessibilityControls = true`.
- Programmatically, pass `LLNavAccessibilityType.Accessible` to `showDirections`, `showDirectionsSummary`, `showMultipoint*`, `LLNavigationDatabase.getDirections` or `getMultipointDirections`. The route avoids stairs and escalators, and the ETA and distance are recalculated to match (directions.md).

## Built into the SDK UI

- TalkBack labels and content descriptions throughout. The 4.2.0 release targeted WCAG 2.2 AA.
- Contrast ratios, tap-target sizes and font sizes were audited with Android Accessibility Scanner.
- On-screen pan and zoom buttons appear when a hardware keyboard or mouse is connected (pointer-gesture alternative).
- The map view's content description includes the venue and, with World View, the surroundings (4.2.7+).
- When the traveller arrives during blue-dot navigation, TalkBack announces it once (4.2.8+).
- High-contrast World View is available through `LLConfiguration.singleton.worldViewHighContrast = true`, which can be toggled live. **Your app owns this toggle.** It does not follow the OS high-contrast setting, so offer a setting or mirror it yourself.
- Dark mode: `LLConfiguration.singleton.darkMode` (theming-and-ui.md).

## Host-app responsibilities

- Route back presses to `hasBackStackItems()`/`popBackStack()` (displaying-the-map.md). This keeps keyboard and switch-access navigation consistent with the SDK's own back buttons.
- Keep text scaling working: theme font sizes are in `sp`, so don't override them with fixed pixel sizes.
- If you replace colours in a custom theme, re-check contrast. The defaults were tuned for contrast in 3.2.43 and 4.2.x.
- `LLConfiguration.singleton.preventInfinitelyRepeatingAnimations = true` stops infinitely looping SDK animations. It exists for automated UI tests but is also useful for reduced-motion needs.

## Pitfalls

- Hiding the accessibility toggle without passing `Accessible` for users who need it.
- Assuming `worldViewHighContrast` follows the OS setting: it doesn't.
- Custom theme colours with low contrast undo the SDK's WCAG tuning.
