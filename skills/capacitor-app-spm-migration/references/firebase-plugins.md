# Firebase Plugins After the Move to Swift Package Manager

Step 7 of `SKILL.md` sends the agent here when `package.json` lists a `@capacitor-firebase/*` package. Read two major versions from `package.json`: the one of `@capacitor/core` and the one of the `@capacitor-firebase/*` plugins. Then pick the section:

| `@capacitor/core` | `@capacitor-firebase/*` | Section |
| ----------------- | ----------------------- | ------- |
| 9 | 9 | "Version 9" |
| 9 | 8 | "Version 8 in a Capacitor 9 Project", then "Version 9" |
| 8 | 8 | "Version 8" |
| 7 or 6 | 7 or 6 | No section of this file. Apply the Swift Package Manager setup in `node_modules/@capacitor-firebase/<plugin>/README.md` of each installed plugin. |

The settings go into the Capacitor configuration file (`capacitor.config.ts` or `capacitor.config.json`). Step 7 of `SKILL.md` runs `npx cap sync ios` after this file. Run it again after every later change to the configuration file.

If `@capacitor-firebase/crashlytics` is installed, also apply the section "Crashlytics: Change the dSYM Upload". It holds for every plugin version.

## Version 8 in a Capacitor 9 Project

Check this case first. It is the state of an app that was upgraded to Capacitor 9 while it still used CocoaPods. Version 9 of the plugins has no CocoaPods support, so the app stayed on version 8.

Version 8 of the plugins is the version for Capacitor 8. Never apply the section "Version 8" in a Capacitor 9 project. It adds one `symlink` entry for every Firebase plugin, and with Capacitor CLI 9.0.0 such an entry stops the iOS build.

Update all `@capacitor-firebase/*` plugins to version 9 now. The project uses Swift Package Manager at this point, so version 9 works. Put every `@capacitor-firebase/*` package of `package.json` into one command, because all of them need the same major version. If `package.json` lists the `firebase` package, add `firebase@13`:

```bash
npm install @capacitor-firebase/app@9 @capacitor-firebase/messaging@9 firebase@13
```

The rules for these versions are in the file `references/firebase-sdk-setup.md` of the `capacitor-plugins` skill, section "Plugin version".

Version 9 has breaking changes. The file `BREAKING.md` of each package lists them, for example https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/messaging/BREAKING.md. The `capacitor-app-upgrades` skill applies them: after this migration, run that skill from its Step 1 and tell it that this migration raised the Firebase plugins to version 9 without applying their breaking changes. If that skill is not available, read `BREAKING.md` for every updated plugin and tell the user which changes touch the app. Then go on with "Version 9".

## Version 9

Capacitor 9, Swift Package Manager only. The `pod` lines are the lines of the app that Step 2 of `SKILL.md` found in the old `Podfile`.

- `pod 'CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport'` becomes the package trait `AnalyticsWithoutAdIdSupport`. Package traits need `swiftToolsVersion` `'6.1'`. The pod `CapacitorFirebaseAnalytics/Analytics` needs no replacement.
- `pod 'CapacitorFirebaseAuthentication/Google'` and `pod 'CapacitorFirebaseAuthentication/Facebook'` become the package traits `Google` and `Facebook` of `@capacitor-firebase/authentication`. In version 9 these two SDKs are not included without the trait.
- `@capacitor-firebase/app-check` needs `symlink: true` under `packageOptions`. `@capacitor-firebase/app` needs it too when `@capacitor/app` is installed. The option needs Capacitor CLI 9.1.0 or later. Read the installed version from `version` in `node_modules/@capacitor/cli/package.json`.
- No other Firebase plugin gets a `symlink` entry. With Capacitor CLI 9.0.0 such an entry stops the iOS build.

Only if the project needs a `symlink` entry and the installed CLI version is lower than `9.1.0`: never add the entry with that CLI. Tell the user that the Capacitor packages of the project must be updated to 9.1.0 or newer, and ask before the update. After the user's yes, run:

```bash
npm install @capacitor/core@^9.1.0 @capacitor/ios@^9.1.0 @capacitor/android@^9.1.0
npm install -D @capacitor/cli@^9.1.0
```

Leave out `@capacitor/android` if the project has no `android/` directory. Then read the installed version again. It must be `9.1.0` or higher. A project that needs no `symlink` entry skips this update.

In `capacitor.config.ts`, with only the entries that the project needs. Leave out `swiftToolsVersion` and `packageTraits` when no trait is needed. If the `experimental.ios.spm` object already exists, add only the missing entries to it:

```diff
 const config: CapacitorConfig = {
+  experimental: {
+    ios: {
+      spm: {
+        swiftToolsVersion: '6.1',
+        packageTraits: {
+          '@capacitor-firebase/analytics': ['AnalyticsWithoutAdIdSupport'],
+        },
+        packageOptions: {
+          '@capacitor-firebase/app-check': {
+            symlink: true,
+          },
+        },
+      },
+    },
+  },
 };
```

## Version 8

Capacitor 8 only. The plugins ask for other settings under SPM, for example one `symlink` entry per Firebase plugin. Follow the file `references/firebase-sdk-setup.md` of the `capacitor-plugins` skill and the reference file of each plugin there.

## Crashlytics: Change the dSYM Upload

The dSYM upload of Crashlytics is a Run Script build phase of the app. The migration keeps this phase and the build settings of the app. But the script of the phase still calls the upload tool in the folder of CocoaPods. That folder is gone, so the phase fails and stops the build. With Swift Package Manager the tool is in the checkout of the Firebase package.

Find the phase:

```bash
grep -n "FirebaseCrashlytics/run" ios/App/App.xcodeproj/project.pbxproj
```

If the command prints nothing, the project has no such phase. Then the upload was never set up. The section "dSYM upload" in the file `references/firebase-crashlytics.md` of the `capacitor-plugins` skill sets it up.

Otherwise tell the user the name of the phase, the old path and the new path. Then change the phase in `ios/App/App.xcodeproj/project.pbxproj`:

1. In the `shellScript` line, replace only the path of the tool. Keep the rest of the line as it is:

   ```diff
   -			shellScript = "\"${PODS_ROOT}/FirebaseCrashlytics/run\"\n";
   +			shellScript = "\"${BUILD_DIR%/Build/*}/SourcePackages/checkouts/firebase-ios-sdk/Crashlytics/run\"\n";
   ```

2. Replace the lines of the `inputPaths` list of the same phase with the input files for Swift Package Manager. The old list can have other lines than this example:

   ```diff
    			inputPaths = (
   -				"${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${TARGET_NAME}",
   -				"$(SRCROOT)/$(BUILT_PRODUCTS_DIR)/$(INFOPLIST_PATH)",
   +				"${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}",
   +				"${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${PRODUCT_NAME}",
   +				"${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Info.plist",
   +				"$(TARGET_BUILD_DIR)/$(UNLOCALIZED_RESOURCES_FOLDER_PATH)/GoogleService-Info.plist",
   +				"$(TARGET_BUILD_DIR)/$(EXECUTABLE_PATH)",
    			);
   ```

   The section "dSYM upload" of `references/firebase-crashlytics.md` names one more input file for a project with `ENABLE_USER_SCRIPT_SANDBOXING=YES` and `ENABLE_DEBUG_DYLIB=YES`.

3. Run `plutil -lint ios/App/App.xcodeproj/project.pbxproj`. It must print `ios/App/App.xcodeproj/project.pbxproj: OK`.

The build setting **Debug Information Format** needs no change. The migration keeps the build settings of the app.
