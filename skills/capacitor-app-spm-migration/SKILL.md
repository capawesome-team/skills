---
name: capacitor-app-spm-migration
description: "Guides the agent through migrating an existing Capacitor app project from CocoaPods to Swift Package Manager (SPM) for iOS dependency management. Covers prerequisite checks, inventorying installed Capacitor plugins, moving the existing `ios/` folder as a whole into a backup folder, re-scaffolding with `npx cap add ios --packagemanager SPM`, restoring every file of the app from the backup (Info.plist, AppDelegate.swift, Assets.xcassets, all .lproj folders, entitlements, GoogleService-Info.plist, .xcconfig files), reapplying the signing configuration and the Xcode project entries of the app, re-syncing plugins, verifying the build, and reverting the migration. Performs all migration steps manually and does not use the interactive `npx cap spm-migration-assistant` command. Do not use for Capacitor plugin projects, app projects already on SPM, app projects without an existing `ios/` folder, or non-Capacitor mobile frameworks."
license: MIT
compatibility: "Requires Node.js, npm and Xcode on macOS in the versions that the installed Capacitor major version needs (Capacitor 6: Node.js 18+ and Xcode 15+, Capacitor 9: Node.js 24+ and Xcode 27+). Git is used to check and commit the result."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-app-spm-migration
---

# Capacitor App: CocoaPods → SPM Migration

Migrate an existing Capacitor app project's iOS dependency management from CocoaPods to Swift Package Manager (SPM). The existing `ios/` folder is moved into a backup folder and scaffolded again. Then the files of the app are brought back from the backup. No file of the old project is deleted before the user says so, and the way back is exact (see "Revert the Migration").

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

Some plugins support Swift Package Manager only. Version 9 of the `@capacitor-firebase/*` plugins, the version for Capacitor 9, has no CocoaPods support, because Firebase no longer publishes its Apple SDKs to CocoaPods as of version 13. An app on CocoaPods must finish this migration before it can use them. Step 9 and `references/firebase-plugins.md` hold the settings these plugins need under SPM.

Other plugins support CocoaPods only. The ML Kit plugins (`@capacitor-mlkit/*`) are such plugins. An app that has one of them cannot move to Swift Package Manager today. Step 1 checks this before anything is changed.

## Procedures

### Step 1: Verify Project State

1. Verify the project is a Capacitor **app**, not a plugin. Confirm `package.json` lists `@capacitor/ios` in `dependencies` and the project root contains a `capacitor.config.*` file.
2. Verify the project currently uses CocoaPods. The file `ios/App/Podfile` must exist. If it does not exist and `ios/App/CapApp-SPM/Package.swift` exists, the project is already on SPM. Abort and inform the user.
3. Read `@capacitor/core` version from `package.json` (`dependencies` or `devDependencies`). Confirm the major version is **6 or higher**. If lower, abort and direct the user to the `capacitor-app-upgrades` skill first.
4. Check `package.json` for ML Kit plugins:

   ```bash
   grep -n '"@capacitor-mlkit/' package.json
   ```

   - The command prints a line: stop. The ML Kit plugins support only CocoaPods on iOS. One iOS project uses only one of the two, CocoaPods or SPM. Tell the user that an app with an ML Kit plugin cannot move to SPM today. Ask how to go on: stay on CocoaPods, or do without the ML Kit plugins on iOS. If `package.json` also lists a `@capacitor-firebase/*` plugin, tell the user that the ML Kit plugins and version 9 of the Firebase plugins cannot be in the same iOS project today. Then the ways to go on are: stay on version 8 of the Firebase plugins with Capacitor 8, do without the ML Kit plugins on iOS, or do without the Firebase plugins on iOS. Never start the move to SPM before the user has decided.
   - The command prints nothing: go on.

5. Verify the working tree is clean. Run `git status --porcelain`. If the output is not empty, instruct the user to commit or stash the changes before proceeding. Later steps read `git status` to tell the changes of the migration from other changes.
6. Check that the native iOS files match the installed Capacitor version. Step 6 copies old files over a new scaffold, and files from an older project shape do not fit a newer scaffold. Read the installed version with `npm ls @capacitor/ios`, then check:

   - **`@capacitor/ios` 9.0.0 or later:** The file `ios/App/App/App.swift` must exist. If it is missing, the iOS project still has the entry point of Capacitor 8. The new scaffold has its own entry point in `App.swift`, and two entry points do not compile. Abort and direct the user to the `capacitor-app-upgrades` skill (reference `upgrade-v8-to-v9.md`). Return here after the upgrade.
   - **`@capacitor/ios` 8.5.0 or later, below 9:** If `ios/App/App/Info.plist` has no key `UIApplicationSceneManifest`, the app is still on the old iOS lifecycle. The migration works, and the app stays on the old lifecycle. Tell the user that Xcode 27 needs the UIScene lifecycle, which the `capacitor-app-upgrades` skill adds (reference `upgrade-v8-to-v8-5.md`). It can be applied before or after this migration. The signal is always the key `UIApplicationSceneManifest` in `Info.plist`, never the file `SceneDelegate.swift`. The new scaffold of Step 5 can bring its own `SceneDelegate.swift`, while the `Info.plist` and the `AppDelegate.swift` that Step 6 restores are still the old ones.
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

Record each plugin's package name and installed version. This list is used in Step 9 to verify all plugins resolve under SPM after re-sync.

### Step 3: Move the Old `ios` Folder Away

The old `ios/` folder is not deleted and not copied. It is moved as a whole into the backup folder `.spm-migration-backup/`. So no file can get lost. This holds for a file that git ignores, and for a file that no list knows, for example a second `*.lproj` folder, a `PrivacyInfo.xcprivacy`, a sound, a font or an entitlements file with another name than `App.entitlements`.

1. Create the backup folder. Its own `.gitignore` makes git ignore everything in it. So no tracked file changes, and the folder never ends up in a commit:

   ```bash
   mkdir .spm-migration-backup
   echo '*' > .spm-migration-backup/.gitignore
   ```

   If `mkdir` fails with `File exists`, the backup of an earlier run is still there. Stop and ask the user. NEVER move a second `ios` folder into an existing backup. `mv` would put it inside the old one.

2. Move the folder:

   ```bash
   mv ios .spm-migration-backup/ios
   ```

3. Check the result:

   ```bash
   ls -A .spm-migration-backup/ios
   git status --porcelain .spm-migration-backup
   ```

   The first command lists the old folder, for example `.gitignore` and `App`. The second command must print nothing. Then git ignores the backup. A plain `git status` now shows every tracked file under `ios/` as deleted. That is expected.

From here on the old project is read from the backup. NEVER change a file in `.spm-migration-backup/ios/`. The way back needs the folder as it is.

### Step 4: Extract Signing & Bundle Configuration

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

Save the extracted values in memory for use in Step 7.

### Step 5: Re-scaffold iOS with SPM

Run:

```bash
npx cap add ios --packagemanager SPM
```

This creates a new `ios/` directory with the SPM-based scaffold. The new structure includes `ios/App/CapApp-SPM/Package.swift` instead of `ios/App/Podfile`.

Keep a copy of the new project file before Steps 7 and 8 change it:

```bash
cp ios/App/App.xcodeproj/project.pbxproj .spm-migration-backup/scaffold-project.pbxproj
```

### Step 6: Restore the Files of the App

The copy goes one way only: from `.spm-migration-backup/ios/` into the new `ios/` folder. The app folder is `ios/App/App/`. Where the old app folder and the scaffold both have a file, the file of the app replaces the file of the scaffold.

1. Remove the asset catalog of the scaffold, if the backup has one:

   ```bash
   if [ -d .spm-migration-backup/ios/App/App/Assets.xcassets ]; then rm -rf ios/App/App/Assets.xcassets; fi
   ```

   The asset catalog belongs to the app as a whole. Without this step the images of the scaffold stay next to the images of the app, and Xcode warns about an unassigned child.

2. Compare the old folder with the scaffold:

   ```bash
   diff -rq -x public -x capacitor.config.json -x config.xml .spm-migration-backup/ios ios
   ```

   `diff` ends with exit status 1 here, because the folders differ. That is expected. The three `-x` options leave out every entry with one of the names that `npx cap sync` generates in the app folder: `public`, `capacitor.config.json` and `config.xml`. In a line, the path of the app folder is followed by `:` or `/`. `ios/App/App.xcodeproj` is another folder. Every line is one of these kinds:

   | The line | Meaning | What happens |
   | -------- | ------- | ------------ |
   | `Only in .spm-migration-backup/ios/App/App`, followed by `:` or `/` | A file or folder of the app that the scaffold does not have | Item 3 brings it back. |
   | `Files .spm-migration-backup/ios/App/App/... differ` | Both have the file | Item 3 replaces the file of the scaffold with the file of the app. This holds for every file, for example `Info.plist`, `AppDelegate.swift` and `Base.lproj/LaunchScreen.storyboard`. |
   | `Only in ios` | A file of the scaffold that the old folder did not have | It stays. Never delete it. The new Xcode project lists it, and the build fails without it. |
   | `Files ... differ` for a file outside the app folder | Both have the file | The file of the scaffold stays. For `project.pbxproj`, Steps 7 and 8 bring the values of the app over. For `ios/.gitignore`, see item 6. Tell the user about any other file. |
   | `Only in .spm-migration-backup/ios` outside the app folder, with the name `Podfile`, `Podfile.lock`, `Pods`, `App.xcworkspace`, `build`, `output`, `DerivedData` or `xcuserdata`, or a line for the folder `capacitor-cordova-ios-plugins` or an entry in it | A file of CocoaPods, build output, user state of Xcode or a folder that `npx cap sync` generates | It stays in the backup. Never bring it back. |
   | Any other `Only in .spm-migration-backup/ios` line outside the app folder | An entry that the app added, for example `NotificationService` (the folder of a Notification Service Extension), `xcshareddata` in `App.xcodeproj` (shared schemes) or `fastlane` | Item 5 brings it back. |

3. Copy the old app folder over the scaffold:

   ```bash
   cp -R .spm-migration-backup/ios/App/App/. ios/App/App/
   ```

   Always copy a directory with `cp -R <source>/. <target>/`. The `/.` at the end of the source copies the content of the directory into the target, hidden files too. Never run `cp -R <source> <target>` for a directory. If the target already exists, macOS puts the directory inside it, for example `App/App`, and the app keeps the files of the scaffold. The three generated paths `public/`, `capacitor.config.json` and `config.xml` come along. That does no harm. `npx cap sync ios` writes them again in Step 9.

4. Check that every file of the app is back:

   ```bash
   diff -rq .spm-migration-backup/ios/App/App ios/App/App
   ```

   Every line must start with `Only in ios/App/App`. No output is fine too. A line that starts with `Files` or with `Only in .spm-migration-backup` names a file of the app that is missing or was not replaced. Repeat item 3.

5. Bring back every other entry that the app added. These are the lines of the last row of the table. A line `Only in <folder>: <name>` stands for the path `<folder>/<name>`. Copy it to the same path without `.spm-migration-backup/` at the start. A directory:

   ```bash
   mkdir -p ios/App/NotificationService
   cp -R .spm-migration-backup/ios/App/NotificationService/. ios/App/NotificationService/
   ```

   A single file is copied with `cp .spm-migration-backup/ios/App/<name> ios/App/<name>`. Put a path with a space in double quotes.

6. Keep the ignore rules of the app. The scaffold has a new `ios/.gitignore`. List the lines that only the old file has:

   ```bash
   grep -vxFf ios/.gitignore .spm-migration-backup/ios/.gitignore
   ```

   Add every printed line to the end of `ios/.gitignore`. Without these lines, a file that git ignored before the migration can end up in the commit of Step 11. If the command prints nothing, change nothing. Skip this item if the old folder has no `.gitignore`.

`ios/App/App.xcodeproj/project.pbxproj` and `ios/App/Podfile` are **not** restored. The new `project.pbxproj` is required for SPM integration. Steps 7 and 8 bring the values and the entries of the old one over.

A file of the scaffold that the old folder did not have stays, for example `ios/App/App/SceneDelegate.swift`. With Capacitor CLI 8.5 or later the scaffold has this file and registers it in the Xcode project. If the restored `Info.plist` has no key `UIApplicationSceneManifest`, the file is not used yet and the app stays on the old lifecycle. The reference `upgrade-v8-to-v8-5.md` of the `capacitor-app-upgrades` skill then adds the manifest and the hook in `AppDelegate.swift` and keeps this file.

**Capacitor 6, 7 and 8 only:** The SPM scaffold has a key `CAPACITOR_DEBUG` in `Info.plist` that the CocoaPods scaffold does not have. The restored `Info.plist` has lost it. Capacitor reads this key to make the web view inspectable in debug builds. Add it again to `ios/App/App/Info.plist`, inside the top-level `<dict>`:

```diff
 <dict>
+	<key>CAPACITOR_DEBUG</key>
+	<string>$(CAPACITOR_DEBUG)</string>
 	<key>CFBundleDevelopmentRegion</key>
```

Do not add this key in a Capacitor 9 project. Capacitor 9 does not use `CAPACITOR_DEBUG` and has no `ios/debug.xcconfig`.

### Step 7: Reapply Signing & Bundle Configuration

Edit the new `ios/App/App.xcodeproj/project.pbxproj` and reapply the values recorded in Step 4. Change only the two `XCBuildConfiguration` blocks of the `App` target. They are the two blocks that hold the line `INFOPLIST_FILE = App/Info.plist;`. The last line of a block names its configuration, `name = Debug;` or `name = Release;`.

Put the values recorded for `Debug` into the `Debug` block and the values recorded for `Release` into the `Release` block. Never write one recorded value into both blocks.

The scaffold does not have a line for every setting. This is the state of the Swift Package Manager templates of Capacitor CLI 8.6.3 and 9.1.0:

| Setting | In the two blocks of the `App` target | Action |
| ------- | ------------------------------------- | ------ |
| `PRODUCT_BUNDLE_IDENTIFIER` | Yes | Replace the value |
| `CODE_SIGN_STYLE` | Yes, as `Automatic` | Replace the value |
| `MARKETING_VERSION` | Yes, as `1.0` | Replace the value |
| `CURRENT_PROJECT_VERSION` | Yes, as `1` | Replace the value |
| `DEVELOPMENT_TEAM` | No | Add the line |
| `CODE_SIGN_ENTITLEMENTS` | No | Add the line. The file can have another name than `App.entitlements`, and `Debug` and `Release` can name two different files |
| `PROVISIONING_PROFILE_SPECIFIER` | No | Add the line (only if manual signing) |
| `CODE_SIGN_IDENTITY` | No. Only the two blocks of the project have it, as `"iPhone Developer"` | Add the line to the block of the target (only if manual signing). Leave the blocks of the project as they are |

Check each block before the change. If it has a line for the setting, replace the value. If it has none, add the line. Skip a setting that the old block of the same configuration did not have. Example for the `Debug` block:

```diff
 				ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon;
+				CODE_SIGN_ENTITLEMENTS = <RECORDED_DEBUG_CODE_SIGN_ENTITLEMENTS>;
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

Then check the result. Each of these commands must print the two lines of the `App` target, each with the value of its configuration. The last one prints nothing if the app has no entitlements file:

```bash
grep -n "PRODUCT_BUNDLE_IDENTIFIER" ios/App/App.xcodeproj/project.pbxproj
grep -n "DEVELOPMENT_TEAM" ios/App/App.xcodeproj/project.pbxproj
grep -n "CODE_SIGN_ENTITLEMENTS" ios/App/App.xcodeproj/project.pbxproj
```

If `IPHONEOS_DEPLOYMENT_TARGET` in the recorded values is **higher** than the scaffolded value, update it. If lower, keep the scaffolded value (the new scaffold targets a supported minimum).

#### Capabilities

No capability has to be added again in Xcode. Xcode keeps a capability in the entitlements file and in `Info.plist` (see [Adding capabilities to your app](https://developer.apple.com/documentation/xcode/adding-capabilities-to-your-app)). Step 6 brought both files back, and the `CODE_SIGN_ENTITLEMENTS` lines point to the entitlements file again. The migration changes nothing in the Apple Developer account.

Check each file that a `CODE_SIGN_ENTITLEMENTS` line names. The value is relative to `ios/App/`. For the value `App/App.entitlements`:

```bash
diff .spm-migration-backup/ios/App/App/App.entitlements ios/App/App/App.entitlements
```

The command must print nothing. Then the file is back with every key recorded in Step 4, for example `aps-environment` for Push Notifications.

### Step 8: Carry the Entries of the App Over to the Xcode Project

The new `project.pbxproj` knows only the files of the scaffold. A file of the app that Step 6 brought back, for example `GoogleService-Info.plist`, `PrivacyInfo.xcprivacy`, a second `*.lproj` folder or an own Swift file, is on disk, but it is not part of the built app until the project file has its entries. The old project file has these entries. They are copied over as a file change. This needs no click in Xcode.

Read `references/xcode-project.md` and apply it. It covers:

- The files and folders that the app added to the `App` group, with their entries in the build phases.
- Localized files in `*.lproj` folders and the list `knownRegions`.
- The Run Script build phases of the app. The old `project.pbxproj` is not restored, so the new project has only the phases of the scaffold.

One part of the old project is not carried over: additional targets. Count the targets of the old project:

```bash
grep -c "isa = PBXNativeTarget" .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
```

`1` means that the project has only the `App` target. A higher number means additional targets, for example a Notification Service Extension. `npx cap add ios` does not create them. Their files are back on disk (Step 6, item 5). Tell the user that each of these targets must be created again in Xcode and that its files must be added to it.

In Steps 1 to 11, only these parts need the user in Xcode: an additional target (this step), a Run Script phase that uses a path of CocoaPods (`references/xcode-project.md`), and a native dependency that belongs to no Capacitor plugin (Step 9). Everything else is a file change or a command.

### Step 9: Re-sync Plugins

Run:

```bash
npm install
npx cap sync ios
```

`npx cap sync ios` updates `ios/App/CapApp-SPM/Package.swift` to include every Capacitor plugin recorded in Step 2. Watch for warnings. Any plugin without SPM support is reported here.

Do not edit `ios/App/CapApp-SPM/Package.swift` by hand. The CLI rewrites it on every sync. In Capacitor 9 this file points at `node_modules/@capacitor/ios`, so `npm install` must run before `npx cap sync ios`, also in CI.

If a plugin is reported as **incompatible with SPM**, inform the user. The user must either:
- Wait for upstream SPM support from the plugin maintainer, or
- Fork the plugin and add SPM support using the `capacitor-plugin-spm-support` skill, or
- Remove the plugin from the project.

#### Give Hand-Written Pods a New Home

Read the old `.spm-migration-backup/ios/App/Podfile`. SPM does not use this file. But a `pod` line that the user added by hand names a native dependency that needs a new home under SPM. Find every `pod` line that is **not** inside the block `def capacitor_pods ... end`. The Capacitor CLI writes that block. Hand-written lines usually stand in the block `target 'App' do`, below the comment `# Add your Pods here`. Examples:

```ruby
target 'App' do
  capacitor_pods
  # Add your Pods here
  pod 'CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport', :path => '../../node_modules/@capacitor-firebase/analytics'
  pod 'CapacitorFirebaseAuthentication/Google', :path => '../../node_modules/@capacitor-firebase/authentication'
end
```

SPM has no subspecs, so a pod such as `CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport` has no direct counterpart. For a pod that belongs to a Capacitor plugin, read the README of the installed plugin version in `node_modules/<package>/README.md` and apply its Swift Package Manager setup. For a pod that belongs to no Capacitor plugin, tell the user. The user adds that dependency as a Swift package in Xcode.

A `post_install` block only changes the Pods project. SPM has no Pods project, so the block is not carried over. If the old `Podfile` has a `post_install` block that does more than call `assertDeploymentTarget(installer)`, tell the user what it did.

#### Firebase Plugins

Skip this part if Step 2 recorded no `@capacitor-firebase/*` plugin. Otherwise read `references/firebase-plugins.md` and apply it. It holds:

- The package traits and the `symlink` entries that replace the subspec pods, for version 9 and for version 8 of the plugins.
- The case of a Capacitor 9 project that still has version 8 of the plugins. These plugins are updated to version 9 first.
- The dSYM upload of `@capacitor-firebase/crashlytics`. It is a Run Script build phase of the old project and must be added again.

### Step 10: Verify the Build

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

### Step 11: Cleanup

Once the build is verified and the app runs correctly:

1. Verify no CocoaPods artifacts are in the new folder:

   ```bash
   find ios -name 'Podfile*' -o -name 'Pods' -o -name 'App.xcworkspace'
   ```

   If any results appear, delete them. The SPM workflow uses `App.xcodeproj` directly. There is no `App.xcworkspace`. Do **not** delete `ios/App/App.xcodeproj/project.xcworkspace`. It belongs to the Xcode project and holds the lock file of the Swift packages.

2. List everything that only the backup has. Do this before anything is staged:

   ```bash
   diff -rq -x public -x capacitor.config.json -x config.xml .spm-migration-backup/ios ios | grep "^Only in .spm-migration-backup"
   ```

   | Entry | Meaning |
   | ----- | ------- |
   | `Podfile`, `Podfile.lock`, `Pods`, `App.xcworkspace` | Expected. These entries belong to CocoaPods. |
   | `build`, `output`, `DerivedData`, `xcuserdata`, `capacitor-cordova-ios-plugins` or an entry in it | Expected. Build output, user state of Xcode and generated files. |
   | Any other entry | A file of the app that the migration did not bring back. Copy it from the backup as in Step 6, item 5. |

   The commit deletes the tracked files among these entries, and all of them are gone when the backup is deleted. Show the user the full list and say which entries are not expected. Wait for the user's yes. NEVER commit and NEVER delete the backup before the user has confirmed this list.

3. Stage the changes by name. Never run `git add -A` or `git add .` here. They also stage files that have nothing to do with the migration. First read what is new to git:

   ```bash
   git status --short ios
   ```

   A line that starts with `??` names a file that git did not track before. Files of the scaffold are expected here, for example `ios/App/CapApp-SPM/`. A file of the app in this list was ignored or untracked before the migration. Do not stage it without the user's yes, and check Step 6, item 6. Then stage the `ios` folder, and by name every other file that a step of this skill changed, for example the Capacitor configuration file, or `package.json` and `package-lock.json` after a plugin update in Step 9:

   ```bash
   git add ios
   git status --short
   ```

   Read the output. A line whose second character is a letter, or that starts with `??`, names a file that is not staged. Stage it by name only if this skill changed it.

4. Commit the migration:

   ```bash
   git commit -m "chore(ios): migrate from CocoaPods to Swift Package Manager"
   ```

5. Ask the user whether the backup can be deleted. The backup may go when the build of Step 10 has passed, the user has checked the features that need a person, and the user has confirmed the list of item 2. Until then it is the only exact way back, and it is the only copy of the old files that git ignores. The user can also keep it longer. Git ignores the folder. After the user's yes:

   ```bash
   rm -rf .spm-migration-backup
   ```

## Revert the Migration

Use this section when the user wants the old CocoaPods project back.

**The backup still exists.** Check it first:

```bash
ls .spm-migration-backup/ios/App/Podfile
```

If the command fails, go on with "The backup is deleted". NEVER run `rm -rf ios` while this check fails. If Step 11 has already committed the migration, undo that commit first, with the user's yes: `git revert --no-edit <commit>`. Then run:

```bash
rm -rf ios
mv .spm-migration-backup/ios ios
rm -rf .spm-migration-backup
git status --porcelain
```

The old folder is back as it was, with the files that git ignores, for example `ios/App/Pods/`. Nothing has to be installed or synced. `git status` must print no line for a path under `ios/`. Any other line names a file outside `ios/` that a step of this skill changed, for example the Capacitor configuration file or `package.json` (Step 9). Bring each one back with `git checkout HEAD -- <path>`. Run `npm install` if `package.json` was one of them.

**The backup is deleted.** Only git can bring files back, and only tracked ones. Before the commit of Step 11, run `git reset`, then `git checkout -- .` and `git clean -fd ios`. Step 1 verified a clean working tree, so these commands undo only the migration. After the commit, run `git revert --no-edit <commit>` with the user's yes. The files that git ignores are not back then, for example `ios/App/Pods/`. Run `npm install` if the migration had changed `package.json`, then `npx cap sync ios` to create these files again. For this project the command runs `pod install`, so it needs CocoaPods.

## Error Handling

- **`npx cap add ios --packagemanager SPM` fails with "ios platform already exists"**: An `ios/` folder exists. Run `ls .spm-migration-backup/ios/App/Podfile`. If the command lists the file, the old folder is safe in the backup and `ios/` is a scaffold of an earlier try. Run `rm -rf ios` and repeat Step 5. If the command fails, Step 3 has not run. NEVER delete `ios/` then. Run Step 3.
- **`npx cap sync ios` reports a plugin without SPM support**: That plugin cannot be used under SPM until it ships a `Package.swift`. Inform the user and pause the migration. Do not silently drop the plugin.
- **Build fails with "Module 'X' not found"**: The plugin's SPM package was not resolved. Run `npm install` and `npx cap sync ios`, then `xcodebuild -resolvePackageDependencies -project ios/App/App.xcodeproj -scheme App`. If it still fails, run **File → Packages → Reset Package Caches** in Xcode, then **File → Packages → Resolve Package Versions**.
- **Web view cannot be inspected in a debug build (Capacitor 6, 7 or 8)**: The key `CAPACITOR_DEBUG` is missing in `ios/App/App/Info.plist`. Add it as described in Step 6.
- **Build fails with a duplicate entry point error (Capacitor 9)**: The restored `AppDelegate.swift` still has `@main` or `@UIApplicationMain`, and the new scaffold has `@main` in `App.swift`. The iOS project was not fully upgraded to Capacitor 9. Revert the migration (see "Revert the Migration") and finish the upgrade first (Step 1, check 6).
- **Capacitor 9: the iOS build stops because of a `symlink` entry in `packageOptions`**: The option needs Capacitor CLI 9.1.0 or later. Version 9 of the `@capacitor-firebase/*` plugins needs the entry only for `@capacitor-firebase/app-check`, and for `@capacitor-firebase/app` when `@capacitor/app` is installed too. Remove the entry of every other Firebase plugin (`references/firebase-plugins.md`).
- **A Firebase feature is missing after the migration, for example Google sign-in or the IDFA setting of Analytics**: A subspec pod of the old `Podfile` was not replaced by its package trait. See `references/firebase-plugins.md`.
- **Crash reports of the iOS app in Firebase Crashlytics are no longer readable**: The Run Script build phase that uploads the dSYM files was part of the old Xcode project. Add it again, see `references/firebase-plugins.md`.
- **Build fails with code signing errors**: The values reapplied in Step 7 are missing or incorrect. Re-read `.spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj`. Confirm that the `Debug` block and the `Release` block of the `App` target each have the values of their own configuration. The scaffold has no `DEVELOPMENT_TEAM` line, so Step 7 must add it to both blocks.
- **Push notifications stop working after migration**: The entitlements file is not linked. Check the `CODE_SIGN_ENTITLEMENTS` lines and the entitlements file as described in Step 7.
- **A localized string, a sound, a font or the privacy manifest is missing in the built app**: The file is back on disk but not part of the Xcode project. Carry its entries over as described in Step 8.
- **Firebase initializes but no data appears**: `GoogleService-Info.plist` is back on disk, but the Xcode project has no entries for it. Carry them over as described in Step 8.
- **Xcode cannot open the project, or `plutil -lint ios/App/App.xcodeproj/project.pbxproj` reports an error**: A change of Step 7 or Step 8 damaged the project file. Run `cp .spm-migration-backup/scaffold-project.pbxproj ios/App/App.xcodeproj/project.pbxproj` and repeat Steps 7 and 8. Add or replace whole lines and whole blocks only.
- **Custom Notification Service Extension target is missing**: Targets other than `App` are not created by `npx cap add ios`. The user must create the target again in Xcode and add its source files (Step 8).
- **The user wants to revert**: See "Revert the Migration".

## Related Skills

- **`capacitor-plugin-spm-support`**: For adding SPM support to a Capacitor **plugin** (not an app). Use this if Step 9 reports a plugin without SPM support and the user controls that plugin's source.
- **`capacitor-plugins`**: For installing or reconfiguring Capacitor plugins after the migration.
- **`capacitor-app-upgrades`**: If the project is on Capacitor 5 or earlier, upgrade it to Capacitor 6+ first using this skill, then return here. Use it first too when Step 1 finds an iOS project that still has the entry point of Capacitor 8 in a Capacitor 9 app.
- **`capacitor-push-notifications`**: Set up push notifications with `@capacitor-firebase/messaging`. Its version 9 needs Swift Package Manager.
- **`capacitor-app-development`**: For general Capacitor app development topics, troubleshooting, and best practices after the migration.
