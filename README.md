# Atrius Wayfinder AI Skills

Agent Skills that teach AI coding assistants how to integrate the Atrius Wayfinder SDKs correctly.

| Skill | SDK | Version |
|---|---|---|
| [`atrius-wayfinder-ios`](skills/atrius-wayfinder-ios/SKILL.md) | Atrius Wayfinder iOS SDK (Swift Package Manager) | 4.2.10 |
| [`atrius-wayfinder-android`](skills/atrius-wayfinder-android/SKILL.md) | Atrius Wayfinder Android SDK (`com.locuslabs:locuslabs-android-sdk`) | 4.2.10 |

Each skill is a folder with a `SKILL.md` (always loaded when the skill triggers) and a `references/` folder the assistant reads on demand.

## Installing

### Claude Code

```
/plugin marketplace add Atrius-Wayfinder/wayfindersdk-ai-skill
/plugin install atrius-wayfinder@atrius
```

Or copy a skill folder into your project's `.claude/skills/` (or `~/.claude/skills/` for all projects).

### Other assistants

Tools that support the Agent Skills format can load the skill folders directly; see your tool's documentation for where skills live. For any other assistant, add the relevant `SKILL.md` to its context (rules file, custom instructions, or attach it to the chat) and keep the `references/` folder alongside it in your repo.

## Updating

The plugin has no fixed version number: every commit to `main` is a new version. Third-party marketplaces don't auto-update by default, so to get the latest skills run:

```
claude plugin update atrius-wayfinder@atrius
```

Or in Claude Code open `/plugin`, go to the Installed tab, select `atrius-wayfinder` and choose "Update now". You can also turn on auto-update for the `atrius` marketplace in the Marketplaces tab.

## Versioning

The skills target a specific SDK release. If your app uses a different SDK version, check the release notes:
[iOS](https://docs.atrius.com/docs/ios-release-notes) · [Android](https://docs.atrius.com/docs/android-release-notes).

## Support

Full documentation: https://docs.atrius.com · Support: help@atrius.com
