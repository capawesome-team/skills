---
name: capacitor-plugin-upgrades
description: "Guides the agent through upgrading a Capacitor plugin to a newer major version. Supports upgrades from Capacitor 4 through 9, including multi-version jumps. Covers automated upgrade via official migration tools, Android SDK targets, Gradle configuration, Java/Kotlin versions, iOS deployment targets, the Swift Package Manager dependency, removed native APIs, the iOS UIScene lifecycle audit for Capacitor 8.5, and manual step-by-step fallback for each version. Do not use for app project upgrade, for the plugins that an app depends on (use capacitor-app-upgrades), or non-Capacitor plugin frameworks."
license: MIT
compatibility: "Requires Node.js and npm; the minimum Node.js version depends on the target Capacitor version."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-plugin-upgrades
---

# Capacitor Plugin Upgrade

Upgrade a Capacitor plugin to a newer major version (4→5, 5→6, 6→7, 7→8, or 8→9).

## Prerequisites

| Target Version | Node.js |
| -------------- | ------- |
| 5              | 16+     |
| 6              | 18+     |
| 7              | 20+     |
| 8              | 22+     |
| 9              | 24+     |

Check the installed Node.js version before the first change:

```bash
node --version
```

If it is older than the row of the target version, stop and tell the user to update Node.js. Do this before Step 2. Each reference file runs a migration tool first, and the tool changes files of the plugin.

The project must be a Capacitor plugin (not an app project).

## Procedures

### Step 1: Detect Current Version

Read `@capacitor/core` version from `package.json` (`devDependencies` or `peerDependencies`). Determine the current major version. If the range allows several major versions (e.g., `>=8.0.0`), use the lowest one (e.g., `8`).

Ask the user for the target version. Default to 9 if not specified.

### Step 2: Execute Upgrade

For each major version jump between the current and target version, apply the corresponding upgrade guide **sequentially**:

| Current → Target | Reference                            |
| ---------------- | ------------------------------------ |
| 4 → 5            | `references/upgrade-v4-to-v5.md`   |
| 5 → 6            | `references/upgrade-v5-to-v6.md`   |
| 6 → 7            | `references/upgrade-v6-to-v7.md`   |
| 7 → 8            | `references/upgrade-v7-to-v8.md`   |
| 8 → 9            | `references/upgrade-v8-to-v9.md`   |

Each reference file runs the official migration tool of its step first, then gives the manual steps as the fallback.

For multi-version jumps (e.g., 6 → 9), apply each upgrade in order:
1. Read and apply `references/upgrade-v6-to-v7.md`
2. Run `npm install && npx cap sync`, build, and verify the plugin's test/example app
3. Read and apply `references/upgrade-v7-to-v8.md`
4. Run `npm install && npx cap sync`, build, and verify the plugin's test/example app
5. Read and apply `references/upgrade-v8-to-v9.md`
6. Run `npm install && npx cap sync`, build, and verify the plugin's test/example app

Do **not** skip intermediate versions.

### Step 3: Audit iOS Code for the UIScene Lifecycle

Apply this step when the target version is 8 or 9 and the plugin has iOS code.

Capacitor 8.5 moved iOS apps to the UIScene lifecycle. Most plugins need no change. Search the plugin's iOS code for these patterns:

| Pattern | Action |
| ------- | ------ |
| `UIApplication.shared.applicationState` | Still works in a single-scene app. In scene-aware code, read the `activationState` of the window scene instead. |
| Observers of `.capacitorOpenURL` or `.capacitorOpenUniversalLink` | No change. Capacitor still posts both notifications with the same payload. |
| `.capacitorSceneOpenURL`, `.capacitorSceneOpenUniversalLink` | These notifications exist only in Capacitor 8.5 and later. A plugin that also supports Capacitor 8.0 to 8.4 must stay on `.capacitorOpenURL` and `.capacitorOpenUniversalLink`. |
| `.capacitorSceneWillConnect` | This notification exists only in Capacitor 8.5 and later. Capacitor posts it in one place only, in `SceneDelegateProxy.scene(_:willConnectTo:options:)`. The Capacitor 9 app template starts the app from `ios/App/App/App.swift` and never calls this method. So the notification is not posted in an app that starts from `App.swift`, and an observer in the plugin never runs. When the target version is 9, tell the user if the plugin depends on this notification. |
| `tmpWindow` or `TmpViewController` | Both were removed in Capacitor 8.5. Delete the code that uses them. Use the `viewController` of the bridge to present screens. |

Source: [Updating to 8.5](https://capacitorjs.com/docs/v8/updating/8-5#audit-your-custom-code-and-plugins). The row for `.capacitorSceneWillConnect` comes from the iOS source code and the app template of Capacitor 9.1.0.

### Step 4: Final Verification

After completing all upgrade steps:

```bash
npm install
npx cap sync
```

Build the plugin's test/example app on both platforms to verify. If the reference file of the step already upgraded that app with the `capacitor-app-upgrades` skill, its sync and builds count. Then do not sync or build the app again here.

## Error Handling

* If automated upgrade tools fail, check the terminal output for which steps failed and apply those manually using the steps in the corresponding reference file.
* If Android build fails after upgrade, run **Tools > AGP Upgrade Assistant** in Android Studio. After the step 8 → 9, the assistant writes flags into `android/gradle.properties` that a Capacitor 9 plugin must not have. Remove them as described in Step 6d of `references/upgrade-v8-to-v9.md`.
* If iOS build fails, verify the deployment target matches the target version requirements in the reference file.
* If Gradle property syntax warnings appear (v8+), search all `.gradle` files for property assignments without `=` and update them.
* If a feature of the plugin works in a debug build of an app and fails in a release build (v9+), R8 removed code that is still in use. See Step 8 of `references/upgrade-v8-to-v9.md`.
* If a multi-version upgrade fails mid-way, fix the current version step before proceeding to the next.

## Related Skills

- **`capacitor-app-upgrades`** — If the app project itself also needs upgrading, use this skill.
- **`capacitor-plugin-spm-support`** — After upgrading a plugin to Capacitor 6+, use this skill to add Swift Package Manager support.
- **`capacitor-plugin-development`** — For creating new Capacitor plugins from scratch, including scaffolding, native implementation, and publishing.
