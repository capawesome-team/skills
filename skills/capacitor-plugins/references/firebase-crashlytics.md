# Firebase Crashlytics

Unofficial Capacitor plugin for Firebase Crashlytics. Reports crashes and non-fatal exceptions.

**Package:** `@capacitor-firebase/crashlytics`

**Platforms:** Android, iOS. Web only with version 9, and there only `recordException()` and `log()`.
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/crashlytics.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/crashlytics@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/crashlytics@8`. In a Capacitor 7 or 6 project, use `@7` or `@6`. Version 8 and older do not use the `firebase` package, so leave it out there.

## Configuration

### Android

Add the Crashlytics Gradle plugin to the root-level Gradle file `android/build.gradle`. Use version `3.0.8` with version 9 of the plugin and `2.9.9` with version 8:

```diff
 buildscript {
     dependencies {
+        classpath 'com.google.firebase:firebase-crashlytics-gradle:3.0.8'
     }
 }
```

Apply the plugin in the app-level Gradle file `android/app/build.gradle`:

```diff
 apply plugin: 'com.android.application'
+apply plugin: 'com.google.firebase.crashlytics'
```

Optional. To change the version of `com.google.firebase:firebase-crashlytics`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set `firebaseCrashlyticsVersion` in `android/variables.gradle` (default: `20.0.3`).

Version 9 uses `firebase-crashlytics` 21.1.1. On Android 17 or newer, the Crashlytics SDK can upload a heap dump after the app ran out of memory or was ended by the memory limiter. It only does this if the settings that the SDK fetches from the Crashlytics server turn heap dump collection on. A heap dump is a copy of the memory of the app and can contain user data. The SDK does not upload it on a metered network, and not while data collection is turned off with `setEnabled()`. Tell the user about this if the app must not send such data.

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

#### Swift Package Manager

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/crashlytics` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/crashlytics`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

#### dSYM upload

Crashlytics needs the dSYM files of the app to show readable crash reports. These steps add an upload on every build. They change the Xcode project, so ask the user to do them in Xcode:

1. Select the main build target. In **Build Settings**, set **Debug Information Format** to `DWARF with dSYM File` for all build types.
2. In **Build Phases**, add a **New Run Script Phase**. It must be the **last** build phase.
3. Put the script for the dependency manager of the project into the script field.

   Swift Package Manager (`ios/App/CapApp-SPM/Package.swift` exists). Version 9 always uses this script:

   ```
   "${BUILD_DIR%/Build/*}/SourcePackages/checkouts/firebase-ios-sdk/Crashlytics/run"
   ```

   CocoaPods (`ios/App/Podfile` exists, version 8 and older):

   ```
   "${PODS_ROOT}/FirebaseCrashlytics/run"
   ```

4. Add the **Input Files** for the dependency manager of the project.

   Swift Package Manager:

   ```
   ${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}
   ${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${PRODUCT_NAME}
   ${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Info.plist
   $(TARGET_BUILD_DIR)/$(UNLOCALIZED_RESOURCES_FOLDER_PATH)/GoogleService-Info.plist
   $(TARGET_BUILD_DIR)/$(EXECUTABLE_PATH)
   ```

   With Swift Package Manager, if the build settings have `ENABLE_USER_SCRIPT_SANDBOXING=YES` and `ENABLE_DEBUG_DYLIB=YES`, also add:

   ```
   ${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${PRODUCT_NAME}.debug.dylib
   ```

   CocoaPods (version 8 and older):

   ```
   ${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${TARGET_NAME}
   $(SRCROOT)/$(BUILT_PRODUCTS_DIR)/$(INFOPLIST_PATH)
   ```

An app that moves from CocoaPods to SPM must replace the script and its input files with the SPM form.

### Web (version 9 only)

The Web support is experimental. It uses Firebase Crashlytics for Web, which is in public preview and can change in any release. Only `recordException()` and `log()` work on the Web.

The user must enable Crashlytics for the web app in the Firebase console. See [Get started with Firebase Crashlytics for Web](https://firebase.google.com/docs/crashlytics/web/get-started). The Firebase project must be on the Blaze plan.

The plugin uses the Crashlytics instance of the default Firebase app. Create it at app start on the Web, right after Firebase is initialized. Change the code that calls `initializeApp()` (see "Web" in [Firebase SDK Setup](firebase-sdk-setup.md)):

```diff
 import { Capacitor } from '@capacitor/core';
 import { initializeApp } from 'firebase/app';
+import { getCrashlytics } from 'firebase/crashlytics';

 if (Capacitor.getPlatform() === 'web') {
-  initializeApp({
+  const app = initializeApp({
     apiKey: 'YOUR_API_KEY',
     // The other values of the Firebase configuration
   });
+  getCrashlytics(app);
 }
```

From this moment on, Firebase also reports uncaught errors and unhandled promise rejections of the app on its own. Do not pass options to `getCrashlytics()`. Firebase allows only one set of options per app, and the plugin calls `getCrashlytics()` without options.

## Usage

```typescript
import { FirebaseCrashlytics } from '@capacitor-firebase/crashlytics';

await FirebaseCrashlytics.recordException({ message: 'This is a non-fatal message.' });
await FirebaseCrashlytics.setCustomKey({ key: 'page', value: 'home', type: 'string' });
await FirebaseCrashlytics.setUserId({ userId: '123' });
await FirebaseCrashlytics.log({ message: 'User clicked checkout' });
await FirebaseCrashlytics.crash({ message: 'Test' });
```

## Notes

- With version 8, all methods are Android/iOS only. Guard calls with `Capacitor.isNativePlatform()` in an app that also runs on the Web.
- With version 9, `recordException()` and `log()` also work on the Web and send data to Firebase Crashlytics. All other methods are Android/iOS only. Guard those with `Capacitor.isNativePlatform()`. If the app must not report on the Web, guard `recordException()` and `log()` too.
- With version 9 on the Web, `recordException()` and `log()` reject with the Firebase error code `app/no-app` if the app does not initialize Firebase.
- `recordException()` supports a `stacktrace` parameter (array of `StackFrame` from `stacktrace-js`).
- `setCustomKey()` with version 9 checks the `value` on Android and iOS. A `value` that is missing or `null` rejects with `value must be provided.` A `value` that does not match the `type` rejects with `value is invalid.` With version 8 some of these calls resolved and the value was not stored.
- `setEnabled()` takes effect on the next app run. `isEnabled()` is iOS only.
- `crash()` forces a crash. Use it only to test the setup.
- Version 9 has `firebase` as a peer dependency, because of the Web support. Version 8 and older do not require `firebase`.
