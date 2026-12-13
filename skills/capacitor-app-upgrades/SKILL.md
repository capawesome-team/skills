---
name: capacitor-app-upgrades
description: "Guides the agent through upgrading a Capacitor app project to a newer major version: Capacitor itself and the official plugins. For the Capawesome, Capacitor Firebase and Capacitor ML Kit plugins of the app it then runs capawesome-capacitor-plugin-upgrades. Supports upgrades from Capacitor 4 through 9, including multi-version jumps. Also covers the Capacitor 8.5 update that moves an iOS app to the UIScene lifecycle, which Xcode 27 and Capacitor 9 require. Performs all upgrade steps by hand and does not use the `npx cap migrate` command. Do not use for plugin library upgrade or non-Capacitor mobile frameworks."
license: MIT
compatibility: "Requires Node.js and npm. Xcode on macOS is required for iOS and Android Studio with a matching JDK for Android; the minimum versions depend on the target Capacitor version."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-app-upgrades
---

# Capacitor App Upgrade

Upgrade a Capacitor app project to a newer major version (4→5, 5→6, 6→7, 7→8, or 8→9).

This skill upgrades Capacitor itself and the official plugins (`@capacitor/*`). Step 3 then hands the other plugins of the app over to the skills that upgrade them.

## Prerequisites

| Target Version | Node.js | Xcode   | Android Studio                  |
| -------------- | ------- | ------- | ------------------------------- |
| 5              | 16+     | 14.1+   | Flamingo 2022.2.1+ (Java 17)   |
| 6              | 18+     | 15.0+   | Hedgehog 2023.1.1+              |
| 7              | 20+     | 16.0+   | Ladybug 2024.2.1+ (Java 21)    |
| 8              | 22+     | 26.0+   | Otter 2025.2.1+                 |
| 9              | 24+     | 27.0+   | 2026.1.4+                       |

Check the installed tools before the first change:

```bash
node --version
xcodebuild -version
```

If a tool is older than the row of the target version, stop and tell the user which tool to update.

## Procedures

### Step 1: Detect Current Version

Read `@capacitor/core` version from `package.json` (`dependencies` or `devDependencies`). Determine the current major version.

Ask the user for the target version. Default to 9 if not specified.

### Step 2: Execute Upgrade

**Do not run `npx cap migrate`.** Apply each upgrade by hand with the steps in the corresponding reference file, so that every change is visible and uses the version of its step.

For each major version jump between the current and target version, apply the corresponding upgrade guide **sequentially**:

| Current → Target | Reference                            |
| ---------------- | ------------------------------------ |
| 4 → 5            | `references/upgrade-v4-to-v5.md`   |
| 5 → 6            | `references/upgrade-v5-to-v6.md`   |
| 6 → 7            | `references/upgrade-v6-to-v7.md`   |
| 7 → 8            | `references/upgrade-v7-to-v8.md`   |
| 8 → 8.5 (iOS)    | `references/upgrade-v8-to-v8-5.md` |
| 8 → 9            | `references/upgrade-v8-to-v9.md`   |

The row `8 → 8.5 (iOS)` is not a major version. Capacitor 8.5 moved iOS apps to the UIScene lifecycle. Read `references/upgrade-v8-to-v8-5.md` when both of these are true:

1. The app is on Capacitor 8. This is the case after the step 7 → 8, or when the app started on Capacitor 8.
2. The folder `ios/` exists.

Read it before the step 8 → 9. The step 8 → 9 starts from an app on the UIScene lifecycle.

The signal for the lifecycle is the key `UIApplicationSceneManifest` in `ios/App/App/Info.plist`. Do **not** use the file `ios/App/App/SceneDelegate.swift` as the signal. A project can have this file from a newer template and still be on the old lifecycle.

- If `ios/App/App/Info.plist` has no key `UIApplicationSceneManifest`, the app is on the old lifecycle. Apply the whole file.
- If the key exists, the app is on the UIScene lifecycle. When the target version is 8, apply only the check for `UISceneStoryboardFile` in Step 4 of the file, then Step 8. When the target version is 9, skip the file. The step 8 → 9 removes the scene configuration that holds this key.

Step 1 of the file lists all cases.

Xcode 27 does not build an iOS app without the UIScene lifecycle, and Capacitor 9 needs it. Skip this step only if the target version is 8 and the user asks to stay on the old lifecycle.

For multi-version jumps (e.g., 6 → 9), apply each upgrade in order:
1. Read and apply `references/upgrade-v6-to-v7.md`
2. Run `npx cap sync`, build, and verify on both platforms
3. Read and apply `references/upgrade-v7-to-v8.md`
4. Run `npx cap sync`, build, and verify on both platforms
5. Apply `references/upgrade-v8-to-v8-5.md` as the rule above says. Skip it if the folder `ios/` does not exist. The target version of this example is 9, so skip it too if `ios/App/App/Info.plist` already has the key `UIApplicationSceneManifest`.
6. If the file was applied, run `npx cap sync`, build, and verify on both platforms
7. Read and apply `references/upgrade-v8-to-v9.md`
8. Run `npx cap sync`, build, and verify on both platforms

A jump that ends on 8 (e.g., 5 → 8) follows the same pattern and ends with `references/upgrade-v8-to-v8-5.md`, applied as the rule above says.

Do **not** skip intermediate versions.

Each version step needs its own tool versions (see the Prerequisites table). A step can need an older or newer Node.js, Xcode or Android Studio than the next step. If the installed tools cannot build an intermediate version, apply the file changes of that step, run `npx cap sync`, and do the build check after the last step that the installed tools support. Tell the user which build checks were left out.

### Step 3: Upgrade the Other Plugins of the App

Do this step after the last version step of Step 2.

**Capawesome plugins, Premium SDKs, Capacitor Firebase plugins and Capacitor ML Kit plugins.** Run:

```bash
grep -nE '"@(capawesome|capawesome-team|capacitor-firebase|capacitor-mlkit)/' package.json
```

- The command prints nothing: go on.
- The command prints a line and the target version is 9: apply the `capawesome-capacitor-plugin-upgrades` skill now. It installs the version of each of these plugins for Capacitor 9 and applies their breaking changes. If that skill is not available, stop and tell the user to install the skill set with `npx skills add capawesome-team/skills`. Never guess its steps.
- The command prints a line and the target version is lower than 9: that skill does not cover the target version. Tell the user that the breaking changes of these plugins are in the `BREAKING.md` file of each plugin.

Three rules hold for the plugins of these four scopes:

1. **Do not raise them inside Step 2.** `capawesome-capacitor-plugin-upgrades` names the exact version of each plugin. The one exception: if an `npm install` of Step 2 stops with `ERESOLVE` because one of these plugins does not allow the new `@capacitor/core` version, add that plugin to the same command with its version from `references/plugin-versions.md` of `capawesome-capacitor-plugin-upgrades`. That skill still runs afterwards.
2. **A failed build can wait.** The build at the end of the step 8 → 9 can fail inside one of these plugins, because the installed plugin version is made for Capacitor 8. If the error names a file under `node_modules/@capawesome/`, `node_modules/@capawesome-team/`, `node_modules/@capacitor-firebase/` or `node_modules/@capacitor-mlkit/`, do not fix it there. Go on with this step and build again after it. Fix every other build error first.
3. **A clean hand over.** Tell the user which skill runs next before it starts.

**Ionic Framework.** If `package.json` names `@ionic/angular`, `@ionic/react`, `@ionic/vue` or `@ionic/core`, tell the user that the `ionic-app-upgrades` skill upgrades the Ionic Framework. A Capacitor upgrade does not need a new Ionic version. Run that skill only if the user wants it.

**Plugins of other vendors.** They have no upgrade skill. The reference file of each version step says how to find the plugin version for the new Capacitor version.

### Step 4: Final Verification

If `capawesome-capacitor-plugin-upgrades` ran in Step 3 and its own sync and builds passed, do not build again. Go to the run on a device at the end of this step.

After completing all upgrade steps, sync the project:

```bash
npx cap sync
```

Compile both platforms without a device. Run every command from the project root.

Android. The parentheses run the command in a subshell, so the shell stays in the project root:

```bash
(cd android && ./gradlew assembleDebug)
```

iOS, if the file `ios/App/CapApp-SPM/Package.swift` exists (Swift Package Manager):

```bash
xcodebuild -project ios/App/App.xcodeproj -scheme App -destination 'generic/platform=iOS Simulator' build
```

iOS, if the file `ios/App/Podfile` exists (CocoaPods):

```bash
xcodebuild -workspace ios/App/App.xcworkspace -scheme App -destination 'generic/platform=iOS Simulator' build
```

Then run the app on a device, an emulator or a simulator. List the targets first and pass one ID. Without `--target` the CLI asks for a device in the terminal when more than one is available.

```bash
npx cap run android --list
npx cap run android --target <android-target-id>
npx cap run ios --list
npx cap run ios --target <ios-target-id>
```

## Error Handling

* If Android build fails after upgrade, run **Tools > AGP Upgrade Assistant** in Android Studio. After the step 8 → 9, the assistant writes flags into `android/gradle.properties` that a Capacitor 9 app must not have. Remove them as described in Step 4d of `references/upgrade-v8-to-v9.md`.
* If iOS build fails, verify the deployment target matches the target version requirements in the reference file.
* If the iOS build fails with a duplicate entry point error after the step 8 → 9, `ios/App/App/AppDelegate.swift` still has `@main` or `@UIApplicationMain`. Remove the attribute as described in Step 7d of `references/upgrade-v8-to-v9.md`.
* If a feature works in a debug build but fails in an Android release build after the step 8 → 9, R8 removed code that is still in use. See Step 4g of `references/upgrade-v8-to-v9.md`.
* If Gradle property syntax warnings appear (v8+), search all `.gradle` files for property assignments without `=` and update them.
* If a multi-version upgrade fails mid-way, fix the current version step before proceeding to the next.
* If a `@capacitor/*` package was installed with the tag `latest` or without a version, the installed major version can be newer than the step covers. Read the installed version with `npm ls @capacitor/core`. Install the major version of the step instead, for example `npm i @capacitor/core@8`. Every install command in the reference files names the major version. Do not leave it out.
* If npm 12 is installed and a build fails or a feature is missing after `npm install`, npm may have blocked install scripts of dependencies. With Capacitor CLI 8.6.0 or later, run `npx cap doctor` to list the blocked packages. Approve each one with `npm install-scripts approve <package>`, then run `npm rebuild`.

## Related Skills

- **`capawesome-capacitor-plugin-upgrades`**: If the app uses a Capawesome plugin, a Premium SDK, a Capacitor Firebase plugin or a Capacitor ML Kit plugin, Step 3 runs this skill after the Capacitor upgrade. It installs the plugin versions for the new Capacitor version and applies their breaking changes.
- **`capacitor-app-development`** — For general Capacitor development topics, troubleshooting, and best practices after completing the upgrade.
- **`capacitor-plugin-upgrades`** — If the project is a Capacitor plugin, and not an app, use this skill instead.
- **`capacitor-plugins`** — For installing or reconfiguring plugins after the app upgrade.
- **`capacitor-app-spm-migration`**: If the iOS project still uses CocoaPods, use this skill to move it to Swift Package Manager. New projects use Swift Package Manager by default since Capacitor 8.
- **`ionic-app-upgrades`** — If the project uses the Ionic Framework UI library, the Ionic version may also need upgrading alongside Capacitor.
