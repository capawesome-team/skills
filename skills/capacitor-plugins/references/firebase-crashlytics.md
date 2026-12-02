# Firebase Crashlytics

Unofficial Capacitor plugin for Firebase Crashlytics. Reports crashes and non-fatal exceptions.

**Package:** `@capacitor-firebase/crashlytics`

**Platforms:** Android, iOS (no Web)
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/crashlytics/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/crashlytics
npx cap sync
```

## Configuration

### Android

Add the Crashlytics Gradle plugin to the root-level Gradle file `android/build.gradle`:

```diff
 buildscript {
     dependencies {
+        classpath 'com.google.firebase:firebase-crashlytics-gradle:2.9.9'
     }
 }
```

Apply the plugin in the app-level Gradle file `android/app/build.gradle`:

```diff
 apply plugin: 'com.android.application'
+apply plugin: 'com.google.firebase.crashlytics'
```

Optional. To change the version of `com.google.firebase:firebase-crashlytics`, set `firebaseCrashlyticsVersion` in `android/variables.gradle` (default: `20.0.3`).

### iOS

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/crashlytics": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

#### dSYM upload

Crashlytics needs the dSYM files of the app to show readable crash reports. These steps add an upload on every build. They change the Xcode project, so ask the user to do them in Xcode:

1. Select the main build target. In **Build Settings**, set **Debug Information Format** to `DWARF with dSYM File` for all build types.
2. In **Build Phases**, add a **New Run Script Phase**. It must be the **last** build phase.
3. Put the script for the dependency manager of the project into the script field.

   CocoaPods (`ios/App/Podfile` exists):

   ```
   "${PODS_ROOT}/FirebaseCrashlytics/run"
   ```

   Swift Package Manager (`ios/App/CapApp-SPM/Package.swift` exists):

   ```
   "${BUILD_DIR%/Build/*}/SourcePackages/checkouts/firebase-ios-sdk/Crashlytics/run"
   ```

4. Add the **Input Files** for the dependency manager of the project.

   CocoaPods:

   ```
   ${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${TARGET_NAME}
   $(SRCROOT)/$(BUILT_PRODUCTS_DIR)/$(INFOPLIST_PATH)
   ```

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

- All methods are Android/iOS only. Guard calls with `Capacitor.isNativePlatform()` in an app that also runs on the Web.
- `recordException()` supports a `stacktrace` parameter (array of `StackFrame` from `stacktrace-js`).
- `setEnabled()` takes effect on the next app run. `isEnabled()` is iOS only.
- `crash()` forces a crash. Use it only to test the setup.
- Does NOT require `firebase` as a peer dependency.
