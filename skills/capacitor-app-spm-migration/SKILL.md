---
name: capacitor-app-spm-migration
description: "Guides the agent through migrating an existing Capacitor app project from CocoaPods to Swift Package Manager (SPM) for iOS dependency management. Covers prerequisite checks, inventorying installed Capacitor plugins, backing up every file of the app under `ios/App/App/` (Info.plist, AppDelegate.swift, Assets.xcassets, all .lproj folders, entitlements, GoogleService-Info.plist, .xcconfig files) and the signing configuration, deleting the existing `ios/` folder, re-scaffolding with `npx cap add ios --packagemanager SPM`, restoring preserved files, re-syncing plugins, and verifying the build. Performs all migration steps manually and does not use the interactive `npx cap spm-migration-assistant` command. Do not use for Capacitor plugin projects, app projects already on SPM, app projects without an existing `ios/` folder, or non-Capacitor mobile frameworks."
license: MIT
compatibility: "Requires Node.js, npm and Xcode on macOS in the versions that the installed Capacitor major version needs (Capacitor 6: Node.js 18+ and Xcode 15+, Capacitor 9: Node.js 24+ and Xcode 27+). Git is used to keep the migration reversible."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-app-spm-migration
---

# Capacitor App: CocoaPods → SPM Migration

Migrate an existing Capacitor app project's iOS dependency management from CocoaPods to Swift Package Manager (SPM). The migration is destructive — the existing `ios/` folder is deleted and re-scaffolded, then user-authored files are restored from a temporary backup.

## Prerequisites

Capacitor 6 or later is required. Node.js and Xcode must match the installed Capacitor major version:

| Capacitor | Node.js | Xcode |
| --------- | ------- | ----- |
| 6         | 18+     | 15+   |
| 7         | 20+     | 16+   |
| 8         | 22+     | 26+   |
| 9         | 24+     | 27+   |

CocoaPods does not need to be installed. No step of this skill runs `pod`.

The project must be a Capacitor **app** (not a plugin) and must currently use CocoaPods (`ios/App/Podfile` exists).

Since Capacitor 8, `npx cap add ios` creates a Swift Package Manager project by default. In Capacitor 6 and 7 the option `--packagemanager SPM` is required. This skill always passes the option.

Some plugins support Swift Package Manager only. Version 9 of the `@capacitor-firebase/*` plugins, the version for Capacitor 9, has no CocoaPods support, because Firebase no longer publishes its Apple SDKs to CocoaPods as of version 13. An app on CocoaPods must finish this migration before it can use them. Step 12 and `references/firebase-plugins.md` hold the settings these plugins need under SPM.

## Procedures

### Step 1: Verify Project State

1. Verify the project is a Capacitor **app**, not a plugin. Confirm `package.json` lists `@capacitor/ios` in `dependencies` and the project root contains a `capacitor.config.*` file.
2. Verify the project currently uses CocoaPods. The file `ios/App/Podfile` must exist. If it does not exist and `ios/App/CapApp-SPM/Package.swift` exists, the project is already on SPM — abort and inform the user.
3. Read `@capacitor/core` version from `package.json` (`dependencies` or `devDependencies`). Confirm the major version is **6 or higher**. If lower, abort and direct the user to the `capacitor-app-upgrades` skill first.
4. Verify the working tree is clean. Run `git status --porcelain` — if the output is non-empty, instruct the user to commit or stash changes before proceeding. The migration is destructive and must be reversible via `git checkout`.
5. Check that the native iOS files match the installed Capacitor version. Step 8 copies old files over a new scaffold, and files from an older project shape do not fit a newer scaffold. Read the installed version with `npm ls @capacitor/ios`, then check:

   - **`@capacitor/ios` 9.0.0 or later:** The file `ios/App/App/App.swift` must exist. If it is missing, the iOS project still has the entry point of Capacitor 8. The new scaffold has its own entry point in `App.swift`, and two entry points do not compile. Abort and direct the user to the `capacitor-app-upgrades` skill (reference `upgrade-v8-to-v9.md`). Return here after the upgrade.
   - **`@capacitor/ios` 8.5.0 or later, below 9:** If `ios/App/App/Info.plist` has no key `UIApplicationSceneManifest`, the app is still on the old iOS lifecycle. The migration works, and the app stays on the old lifecycle. Tell the user that Xcode 27 needs the UIScene lifecycle, which the `capacitor-app-upgrades` skill adds (reference `upgrade-v8-to-v8-5.md`). It can be applied before or after this migration. The signal is always the key `UIApplicationSceneManifest` in `Info.plist`, never the file `SceneDelegate.swift`. The new scaffold of Step 7 can bring its own `SceneDelegate.swift`, while the `Info.plist` and the `AppDelegate.swift` that Step 8 restores are still the old ones.
   - **Below 8.5.0:** No check.

### Step 2: Inventory Installed Capacitor Plugins

Read `package.json` and record every installed Capacitor plugin under `dependencies`. Match these prefixes:

- `@capacitor/*` (official plugins)
- `@capawesome/*` and `@capawesome-team/*`
- `@capacitor-community/*`
- `@capacitor-firebase/*`
- `@capacitor-mlkit/*`
- `@revenuecat/*`
- Any other package with `"capacitor"` in its `package.json` `keywords` array

Record each plugin's package name and installed version. This list is used in Step 12 to verify all plugins resolve under SPM after re-sync.

### Step 3: Identify Files to Preserve

Step 6 deletes the whole `ios/` folder. Every file of the app must be in the backup before that. NEVER work from a fixed list of file names. An app can hold files that no list knows, for example more `*.lproj` folders with localized strings, a `PrivacyInfo.xcprivacy`, sound and font files, or an entitlements file with another name than `App.entitlements`.

Step 4 backs up these four groups:

| Group | Paths (relative to project root) | Restored in Step 8 |
| ----- | -------------------------------- | ------------------ |
| The app folder | The whole folder `ios/App/App/`, without the three generated paths below | Yes |
| Other files of the app | Every entry of `ios/App/` that the app added, see below | Yes |
| The old Xcode project | `ios/App/App.xcodeproj/project.pbxproj` | No. Steps 5, 9 and 10 read it |
| The old Podfile | `ios/App/Podfile` | No. Step 12 reads it |

**The app folder.** `npx cap sync` generates three paths in it: `ios/App/App/public/`, `ios/App/App/capacitor.config.json` and `ios/App/App/config.xml`. They are not backed up. Every other file in the folder belongs to the app. Files that most apps have:

| Path | Purpose |
| ---- | ------- |
| `ios/App/App/Info.plist` | App permissions, URL schemes, bundle config, custom keys |
| `ios/App/App/AppDelegate.swift`, `SceneDelegate.swift` | Custom app and scene lifecycle code |
| `ios/App/App/App.swift`, `CapacitorView.swift` | SwiftUI entry point and the view of Capacitor (Capacitor 9) |
| `ios/App/App/Assets.xcassets/` | App icon, splash assets, color sets |
| `ios/App/App/Base.lproj/` and other `*.lproj` folders | LaunchScreen storyboard, localized strings. Up to Capacitor 8 also the Main storyboard |
| `ios/App/App/*.entitlements` | Push, App Groups, Associated Domains, Keychain Sharing |
| `ios/App/App/GoogleService-Info.plist` | Firebase configuration (if Firebase plugins are installed) |
| `ios/App/App/PrivacyInfo.xcprivacy` | Privacy manifest of the app |
| `ios/App/App/*.xcconfig`, other `.swift` files, sounds, fonts | Build configuration overrides, own native code and resources |

**Other files of the app.** List the folder above the app folder:

```bash
ls -A ios/App
```

A CocoaPods project of Capacitor has the entries `App`, `App.xcodeproj`, `App.xcworkspace`, `Podfile`, `Podfile.lock`, `Pods`, `build` and `output`. Every other entry was added by the app, for example the folder of a Notification Service Extension (`ios/App/NotificationService/`). Record each one.

Read `ios/App/Podfile` too. The file is not restored, because SPM does not use it. But a `pod` line that the user added by hand names a native dependency that needs a new home under SPM. Record every `pod` line that is **not** inside the block `def capacitor_pods ... end`. The Capacitor CLI writes that block. Hand-written lines usually stand in the block `target 'App' do`, below the comment `# Add your Pods here`. Examples:

```ruby
target 'App' do
  capacitor_pods
  # Add your Pods here
  pod 'CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport', :path => '../../node_modules/@capacitor-firebase/analytics'
  pod 'CapacitorFirebaseAuthentication/Google', :path => '../../node_modules/@capacitor-firebase/authentication'
end
```

Also record a `post_install` block that does more than call `assertDeploymentTarget(installer)`. Step 12 uses this list.

### Step 4: Back Up Preserved Files

1. Create the backup directory:

   ```bash
   mkdir -p .spm-migration-backup
   ```

2. Add `.spm-migration-backup/` to `.gitignore` to prevent accidental commits:

   ```diff
    # iOS files
   +.spm-migration-backup/
   ```

3. Copy the whole app folder into the backup:

   ```bash
   mkdir -p .spm-migration-backup/ios/App/App
   cp -R ios/App/App/. .spm-migration-backup/ios/App/App/
   ```

   Always copy a directory with `cp -R <source>/. <target>/`. The `/.` at the end of the source copies the content of the directory into the target, hidden files too. Never run `cp -R <source> <target>` for a directory. If the target already exists, macOS puts the directory inside it, for example `App/App`.

4. Remove the three generated paths from the backup:

   ```bash
   rm -rf .spm-migration-backup/ios/App/App/public .spm-migration-backup/ios/App/App/capacitor.config.json .spm-migration-backup/ios/App/App/config.xml
   ```

5. Check that the backup holds every other file of the app folder:

   ```bash
   diff -rq ios/App/App .spm-migration-backup/ios/App/App
   ```

   `diff` prints one line per difference and ends with exit status 1 when it prints a line. Only three lines are allowed: `Only in ios/App/App: capacitor.config.json`, `Only in ios/App/App: config.xml` and `Only in ios/App/App: public`. Any other line means that the backup is not complete. Stop and repeat item 3.

6. Copy every other entry of `ios/App/` that Step 3 recorded, with the same relative path. A directory:

   ```bash
   mkdir -p .spm-migration-backup/ios/App/NotificationService
   cp -R ios/App/NotificationService/. .spm-migration-backup/ios/App/NotificationService/
   ```

   A single file is copied with `cp ios/App/<name> .spm-migration-backup/ios/App/<name>`.

7. Always copy the full `ios/App/App.xcodeproj/project.pbxproj` to `.spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj`, even though the file itself will not be restored. Step 5 reads it to extract signing values, and Step 10 reads the build phases from it.

8. Always copy `ios/App/Podfile` to `.spm-migration-backup/ios/App/Podfile`. It is not restored either. Step 12 reads the hand-written `pod` lines from it.

### Step 5: Extract Signing & Bundle Configuration

Read `.spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj`. The `App` target has one `XCBuildConfiguration` block per build configuration, usually `Debug` and `Release`. The list with the comment `Build configuration list for PBXNativeTarget "App"` names the IDs of these blocks. The last line of a block names its configuration, for example `name = Debug;`.

Record the values of the following build settings **per configuration**: one set of values for `Debug` and one set for `Release`. The two sets can differ, for example in the bundle identifier, the provisioning profile or the entitlements file. Never merge them into one set.

- `PRODUCT_BUNDLE_IDENTIFIER`
- `DEVELOPMENT_TEAM`
- `CODE_SIGN_STYLE` (e.g., `Automatic` or `Manual`)
- `PROVISIONING_PROFILE_SPECIFIER` (only if `CODE_SIGN_STYLE = Manual`)
- `CODE_SIGN_IDENTITY` (only if `CODE_SIGN_STYLE = Manual`)
- `CODE_SIGN_ENTITLEMENTS` (the path of the entitlements file, relative to `ios/App/`)
- `MARKETING_VERSION`
- `CURRENT_PROJECT_VERSION`
- `IPHONEOS_DEPLOYMENT_TARGET`
- `SWIFT_VERSION`

A setting can also stand in a form with a condition, for example `"CODE_SIGN_IDENTITY[sdk=iphoneos*]"`. Record such a line as it is written. If the old project has more build configurations than `Debug` and `Release`, tell the user. The new project has only these two.

Also record the list of capabilities. Read every entitlements file that `CODE_SIGN_ENTITLEMENTS` names, inside `.spm-migration-backup/ios/App/`. Note all top-level keys (e.g., `aps-environment`, `com.apple.security.application-groups`, `com.apple.developer.associated-domains`).

Save the extracted values in memory for use in Steps 9 and 10.

### Step 6: Delete the `ios/` Folder

Confirm with the user that the working tree is committed (re-run `git status --porcelain` if necessary, only ` M .gitignore` from Step 4 may show). Confirm that the check in Step 4 printed no other line than the three allowed ones, and that `.spm-migration-backup/` holds every other entry recorded in Step 3. Then run:

```bash
rm -rf ios
```

### Step 7: Re-scaffold iOS with SPM

Run:

```bash
npx cap add ios --packagemanager SPM
```

This creates a new `ios/` directory with the SPM-based scaffold. The new structure includes `ios/App/CapApp-SPM/Package.swift` instead of `ios/App/Podfile`.

### Step 8: Restore Preserved Files

The copy goes one way only: from `.spm-migration-backup/` into the new `ios/` folder. Where the backup and the scaffold both have a file, the file of the app replaces the file of the scaffold.

1. Remove the asset catalog of the scaffold, if the backup has one:

   ```bash
   if [ -d .spm-migration-backup/ios/App/App/Assets.xcassets ]; then rm -rf ios/App/App/Assets.xcassets; fi
   ```

   The asset catalog belongs to the app as a whole. Without this step the images of the scaffold stay next to the images of the app, and Xcode warns about an unassigned child.

2. Compare the backup with the scaffold and keep the result. Step 10 needs it:

   ```bash
   diff -rq .spm-migration-backup/ios/App/App ios/App/App > .spm-migration-backup/compare.txt
   cat .spm-migration-backup/compare.txt
   ```

   `diff` ends with exit status 1 here, because the folders differ. That is expected. Every line is one of three kinds:

   | The line starts with | Meaning | What happens |
   | -------------------- | ------- | ------------ |
   | `Only in .spm-migration-backup` | A file or folder of the app that the scaffold does not have | Item 3 brings it back. It is new to the Xcode project, so Step 10 adds it. The one exception is `Assets.xcassets`, which the new project already knows. |
   | `Files` | Both have the file | Item 3 replaces the file of the scaffold with the file of the app. This holds for every file, for example `Info.plist`, `AppDelegate.swift` and `Base.lproj/LaunchScreen.storyboard`. |
   | `Only in ios/App/App` | A file of the scaffold that the app did not have, or one of the three generated paths | It stays. Never delete it. The new Xcode project lists it, and the build fails without it. |

3. Copy the backup over the scaffold:

   ```bash
   cp -R .spm-migration-backup/ios/App/App/. ios/App/App/
   ```

   Keep the `/.` at the end of the source, as in Step 4. Without it macOS creates `ios/App/App/App`, and the app keeps the files of the scaffold.

4. Check that every file of the app is back:

   ```bash
   diff -rq .spm-migration-backup/ios/App/App ios/App/App
   ```

   Every line must now start with `Only in ios/App/App`. A line that starts with `Files` or with `Only in .spm-migration-backup` names a file of the app that is missing or was not replaced. Repeat item 3.

5. Copy every other entry of `ios/App/` that Step 4 backed up to its old path. A single file with `cp`, a directory like this:

   ```bash
   mkdir -p ios/App/NotificationService
   cp -R .spm-migration-backup/ios/App/NotificationService/. ios/App/NotificationService/
   ```

`ios/App/App.xcodeproj/project.pbxproj` and `ios/App/Podfile` are **not** restored. The new `project.pbxproj` is required for SPM integration. Step 9 reapplies the signing values of the old one.

A file of the scaffold that has no backup stays, for example `ios/App/App/SceneDelegate.swift`. With Capacitor CLI 8.5 or later the scaffold has this file and registers it in the Xcode project. If the restored `Info.plist` has no key `UIApplicationSceneManifest`, the file is not used yet and the app stays on the old lifecycle. The reference `upgrade-v8-to-v8-5.md` of the `capacitor-app-upgrades` skill then adds the manifest and the hook in `AppDelegate.swift` and keeps this file.

**Capacitor 6, 7 and 8 only:** The SPM scaffold has a key `CAPACITOR_DEBUG` in `Info.plist` that the CocoaPods scaffold does not have. The restored `Info.plist` has lost it. Capacitor reads this key to make the web view inspectable in debug builds. Add it again to `ios/App/App/Info.plist`, inside the top-level `<dict>`:

```diff
 <dict>
+	<key>CAPACITOR_DEBUG</key>
+	<string>$(CAPACITOR_DEBUG)</string>
 	<key>CFBundleDevelopmentRegion</key>
```

Do not add this key in a Capacitor 9 project. Capacitor 9 does not use `CAPACITOR_DEBUG` and has no `ios/debug.xcconfig`.

### Step 9: Reapply Signing & Bundle Configuration

Edit the new `ios/App/App.xcodeproj/project.pbxproj` and reapply the values recorded in Step 5. Change only the two `XCBuildConfiguration` blocks of the `App` target. They are the two blocks that hold the line `INFOPLIST_FILE = App/Info.plist;`. The last line of a block names its configuration, `name = Debug;` or `name = Release;`.

Put the values recorded for `Debug` into the `Debug` block and the values recorded for `Release` into the `Release` block. Never write one recorded value into both blocks.

The scaffold does not have a line for every setting. This is the state of the Swift Package Manager templates of Capacitor CLI 8.6.3 and 9.1.0:

| Setting | In the two blocks of the `App` target | Action |
| ------- | ------------------------------------- | ------ |
| `PRODUCT_BUNDLE_IDENTIFIER` | Yes | Replace the value |
| `CODE_SIGN_STYLE` | Yes, as `Automatic` | Replace the value |
| `MARKETING_VERSION` | Yes, as `1.0` | Replace the value |
| `CURRENT_PROJECT_VERSION` | Yes, as `1` | Replace the value |
| `DEVELOPMENT_TEAM` | No | Add the line |
| `PROVISIONING_PROFILE_SPECIFIER` | No | Add the line (only if manual signing) |
| `CODE_SIGN_IDENTITY` | No. Only the two blocks of the project have it, as `"iPhone Developer"` | Add the line to the block of the target (only if manual signing). Leave the blocks of the project as they are |

Check each block before the change. If it has a line for the setting, replace the value. If it has none, add the line. Skip a setting that the old block of the same configuration did not have. Example for the `Debug` block:

```diff
 				ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 1;
+				CURRENT_PROJECT_VERSION = <RECORDED_DEBUG_CURRENT_PROJECT_VERSION>;
+				DEVELOPMENT_TEAM = <RECORDED_DEBUG_DEVELOPMENT_TEAM>;
 				INFOPLIST_FILE = App/Info.plist;
```

```diff
-				PRODUCT_BUNDLE_IDENTIFIER = com.example.app;
+				PRODUCT_BUNDLE_IDENTIFIER = <RECORDED_DEBUG_BUNDLE_ID>;
```

Then check the result. Each of these commands must print the two lines of the `App` target, each with the value of its configuration:

```bash
grep -n "PRODUCT_BUNDLE_IDENTIFIER" ios/App/App.xcodeproj/project.pbxproj
grep -n "DEVELOPMENT_TEAM" ios/App/App.xcodeproj/project.pbxproj
```

If `IPHONEOS_DEPLOYMENT_TARGET` in the recorded values is **higher** than the scaffolded value, update it. If lower, keep the scaffolded value (the new scaffold targets a supported minimum).

### Step 10: Add Restored Custom Files to the Xcode Project

The new `project.pbxproj` only references files that the scaffold created. Files restored in Step 8 that did **not** exist in the scaffold (e.g., an entitlements file, `GoogleService-Info.plist`, `PrivacyInfo.xcprivacy`, a second `*.lproj` folder, custom Swift files) are present on disk but invisible to Xcode until they are added to the project's `PBXBuildFile`, `PBXFileReference`, and `PBXGroup` entries.

List these files. They are the lines of Step 8 that start with `Only in .spm-migration-backup`. Leave out the line for `Assets.xcassets`:

```bash
grep "^Only in .spm-migration-backup" .spm-migration-backup/compare.txt
```

A line names a folder and one entry in it. If the entry is a folder itself, for example `de.lproj`, all files in it are meant. Give the user the full list and instruct the user to perform the following one-time action in Xcode. The SPM scaffold has no `App.xcworkspace`, so the user opens `App.xcodeproj` directly:

1. Open the project: `npx cap open ios` (or `open ios/App/App.xcodeproj`).
2. In the Xcode Project Navigator, right-click the `App` group and choose **Add Files to "App"…**.
3. Select each file and folder of the list.
4. Ensure **Copy items if needed** is **unchecked** and the `App` target is **checked**.

For an entitlements file, also set the `CODE_SIGN_ENTITLEMENTS` build setting in `ios/App/App.xcodeproj/project.pbxproj`. Use the value that Step 5 recorded for each configuration. The file can have another name than `App.entitlements`, and `Debug` and `Release` can name two different files. The scaffold has no such line. Add one directly above the line `INFOPLIST_FILE = App/Info.plist;` in each of the two blocks of the `App` target. Skip a block whose configuration had no value. Example for the `Debug` block:

```diff
+				CODE_SIGN_ENTITLEMENTS = <RECORDED_DEBUG_CODE_SIGN_ENTITLEMENTS>;
 				INFOPLIST_FILE = App/Info.plist;
```

If the project had additional Xcode targets (e.g., a Notification Service Extension under `ios/App/NotificationService/`), the user must recreate those targets in Xcode. SPM scaffolding does not regenerate non-`App` targets. Inform the user explicitly.

#### Add Custom Build Phases Again

The old `project.pbxproj` is not restored, so every build phase that was added to the old project is gone. The new project has only the phases of the scaffold. List the Run Script phases of the old project and their scripts:

```bash
grep -B1 "isa = PBXShellScriptBuildPhase" .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
grep -n "shellScript = " .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
```

The first command prints the name of each phase between `/*` and `*/`. A phase whose name starts with `[CP]` belongs to CocoaPods. Never add it again. Every other phase is a build phase of the app, for example the dSYM upload of Firebase Crashlytics. Tell the user the name and the script of each one. The user must add these phases again in Xcode (target `App`, tab **Build Phases**). A script that uses a path of CocoaPods, such as `${PODS_ROOT}`, no longer works and needs the path of the Swift package. For Crashlytics, see "Firebase Plugins" in Step 12.

### Step 11: Reconfigure Capabilities

For each capability key recorded from the entitlements files in Step 5, verify the corresponding capability is enabled in Xcode:

1. Open `ios/App/App.xcodeproj` via `npx cap open ios`.
2. Select the `App` target → **Signing & Capabilities** tab.
3. For each entitlement key, add the matching capability via the **+ Capability** button:
   - `aps-environment` → **Push Notifications**
   - `com.apple.security.application-groups` → **App Groups**
   - `com.apple.developer.associated-domains` → **Associated Domains**
   - `keychain-access-groups` → **Keychain Sharing**
   - `com.apple.developer.in-app-payments` → **Apple Pay**
   - `com.apple.developer.icloud-services` → **iCloud**

This is the only step that requires Xcode interaction. Inform the user explicitly that this step must be done manually.

### Step 12: Re-sync Plugins

Run:

```bash
npm install
npx cap sync ios
```

`npx cap sync ios` updates `ios/App/CapApp-SPM/Package.swift` to include every Capacitor plugin recorded in Step 2. Watch for warnings — any plugin without SPM support will be reported here.

Do not edit `ios/App/CapApp-SPM/Package.swift` by hand. The CLI rewrites it on every sync. In Capacitor 9 this file points at `node_modules/@capacitor/ios`, so `npm install` must run before `npx cap sync ios`, also in CI.

If a plugin is reported as **incompatible with SPM**, inform the user. The user must either:
- Wait for upstream SPM support from the plugin maintainer, or
- Fork the plugin and add SPM support using the `capacitor-plugin-spm-support` skill, or
- Remove the plugin from the project.

#### Give Hand-Written Pods a New Home

Go through the `pod` lines recorded in Step 3. The copy of the old file is `.spm-migration-backup/ios/App/Podfile`. SPM has no subspecs, so a pod such as `CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport` has no direct counterpart. For a pod that belongs to a Capacitor plugin, read the README of the installed plugin version in `node_modules/<package>/README.md` and apply its Swift Package Manager setup. For a pod that belongs to no Capacitor plugin, tell the user. The user adds that dependency as a Swift package in Xcode.

A `post_install` block only changes the Pods project. SPM has no Pods project, so the block is not carried over. If Step 3 recorded a block that did more than the template, tell the user what it did.

#### Firebase Plugins

Skip this part if Step 2 recorded no `@capacitor-firebase/*` plugin. Otherwise read `references/firebase-plugins.md` and apply it. It holds:

- The package traits and the `symlink` entries that replace the subspec pods, for version 9 and for version 8 of the plugins.
- The case of a Capacitor 9 project that still has version 8 of the plugins. These plugins are updated to version 9 first.
- The dSYM upload of `@capacitor-firebase/crashlytics`. It is a Run Script build phase of the old project and must be added again (Step 10).

### Step 13: Verify the Build

1. Resolve the SPM packages from the command line:

   ```bash
   xcodebuild -resolvePackageDependencies -project ios/App/App.xcodeproj -scheme App
   ```

2. Build for a simulator from the command line to confirm everything compiles:

   ```bash
   xcodebuild -project ios/App/App.xcodeproj -scheme App -destination 'generic/platform=iOS Simulator' build
   ```

3. Run the app on a simulator or a device. List the targets first and pass one ID. Without `--target` the CLI asks for a device in the terminal when more than one is available.

   ```bash
   npx cap run ios --list
   npx cap run ios --target <ios-target-id>
   ```

4. Verify the app launches and that previously working features (push notifications, deep links, Firebase, etc.) still function. Ask the user to check the features that need a person.

### Step 14: Cleanup

Once the build is verified and the app runs correctly:

1. Verify no CocoaPods artifacts remain:

   ```bash
   find ios -name 'Podfile*' -o -name 'Pods' -o -name 'App.xcworkspace'
   ```

   If any results appear, delete them. The SPM workflow uses `App.xcodeproj` directly. There is no `App.xcworkspace`. Do **not** delete `ios/App/App.xcodeproj/project.xcworkspace`. It belongs to the Xcode project and holds the lock file of the Swift packages.

2. List every tracked file that the migration deleted. Do this before anything is staged and while the backup still exists:

   ```bash
   git ls-files --deleted
   ```

   | Deleted file | Meaning |
   | ------------ | ------- |
   | `ios/App/Podfile`, `ios/App/Podfile.lock`, a file in `ios/App/App.xcworkspace/` or `ios/App/Pods/` | Expected. These files belong to CocoaPods. |
   | Any other file | A file of the app that the migration did not restore. To bring it back, copy it from `.spm-migration-backup/` or run `git checkout HEAD -- <path>`. |

   Show the user the full list and say which files are not expected. Wait for the user's yes. NEVER commit a deleted file that the user did not confirm.

3. Delete the backup directory. Then remove the `.spm-migration-backup/` entry from `.gitignore`:

   ```bash
   rm -rf .spm-migration-backup
   ```

4. Stage the changes by name. Never run `git add -A` or `git add .` here. They also stage files that have nothing to do with the migration. Stage the `ios` folder, and by name every other file that a step of this skill changed, for example the Capacitor configuration file, or `package.json` and `package-lock.json` after a plugin update in Step 12:

   ```bash
   git add ios
   git status --short
   ```

   Read the output. A line whose second character is a letter, or that starts with `??`, names a file that is not staged. Stage it by name only if this skill changed it.

5. Commit the migration:

   ```bash
   git commit -m "chore(ios): migrate from CocoaPods to Swift Package Manager"
   ```

## Error Handling

- **`npx cap add ios --packagemanager SPM` fails with "ios platform already exists"** — Step 6 was not completed. Re-run `rm -rf ios` and retry.
- **`npx cap sync ios` reports a plugin without SPM support** — that plugin cannot be used under SPM until it ships a `Package.swift`. Inform the user and pause the migration; do not silently drop the plugin.
- **Build fails with "Module 'X' not found"** — the plugin's SPM package was not resolved. Run `npm install` and `npx cap sync ios`, then `xcodebuild -resolvePackageDependencies -project ios/App/App.xcodeproj -scheme App`. If it still fails, run **File → Packages → Reset Package Caches** in Xcode, then **File → Packages → Resolve Package Versions**.
- **Web view cannot be inspected in a debug build (Capacitor 6, 7 or 8)**: The key `CAPACITOR_DEBUG` is missing in `ios/App/App/Info.plist`. Add it as described in Step 8.
- **Build fails with a duplicate entry point error (Capacitor 9)**: The restored `AppDelegate.swift` still has `@main` or `@UIApplicationMain`, and the new scaffold has `@main` in `App.swift`. The iOS project was not fully upgraded to Capacitor 9. Revert the migration and finish the upgrade first (Step 1, check 5).
- **Capacitor 9: the iOS build stops because of a `symlink` entry in `packageOptions`**: The option needs Capacitor CLI 9.1.0 or later. Version 9 of the `@capacitor-firebase/*` plugins needs the entry only for `@capacitor-firebase/app-check`, and for `@capacitor-firebase/app` when `@capacitor/app` is installed too. Remove the entry of every other Firebase plugin (`references/firebase-plugins.md`).
- **A Firebase feature is missing after the migration, for example Google sign-in or the IDFA setting of Analytics**: A subspec pod of the old `Podfile` was not replaced by its package trait. See `references/firebase-plugins.md`.
- **Crash reports of the iOS app in Firebase Crashlytics are no longer readable**: The Run Script build phase that uploads the dSYM files was part of the old Xcode project. Add it again, see `references/firebase-plugins.md`.
- **Build fails with code signing errors**: The values reapplied in Step 9 are missing or incorrect. Re-read `.spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj`. Confirm that the `Debug` block and the `Release` block of the `App` target each have the values of their own configuration. The scaffold has no `DEVELOPMENT_TEAM` line, so Step 9 must add it to both blocks.
- **Push notifications stop working after migration**: The Push Notifications capability was not re-added in Step 11, or the entitlements file is not linked via `CODE_SIGN_ENTITLEMENTS` (Step 10).
- **A localized string, a sound, a font or the privacy manifest is missing in the built app**: The file is back on disk but not part of the Xcode project. Add it as described in Step 10.
- **Firebase initializes but no data appears** — `GoogleService-Info.plist` was restored to disk but not added to the Xcode project's target membership in Step 10.
- **Custom Notification Service Extension target is missing** — non-`App` targets are not regenerated by `npx cap add ios`. Recreate the target manually in Xcode and re-add its source files.
- **The user reports they want to revert**: Step 1 verified a clean working tree, so the entire migration can be undone. Run `git reset` and then `git checkout -- .` to bring the tracked files back. If the backup still exists, run `cp -R .spm-migration-backup/ios/App/App/. ios/App/App/`, because the backup also holds files of the app that git ignores. Finish with `git clean -fd ios .spm-migration-backup` and `npx cap sync ios`.

## Related Skills

- **`capacitor-plugin-spm-support`** — For adding SPM support to a Capacitor **plugin** (not an app). Use this if Step 12 reports a plugin without SPM support and the user controls that plugin's source.
- **`capacitor-plugins`** — For installing or reconfiguring Capacitor plugins after the migration.
- **`capacitor-app-upgrades`**: If the project is on Capacitor 5 or earlier, upgrade it to Capacitor 6+ first using this skill, then return here. Use it first too when Step 1 finds an iOS project that still has the entry point of Capacitor 8 in a Capacitor 9 app.
- **`capacitor-push-notifications`**: Set up push notifications with `@capacitor-firebase/messaging`. Its version 9 needs Swift Package Manager.
- **`capacitor-app-development`** — For general Capacitor app development topics, troubleshooting, and best practices after the migration.
