# Firebase SDK Setup

Required setup steps to add Firebase to a Capacitor project. Complete these **before** installing any `@capacitor-firebase/*` plugin.

**Prerequisite:** A Firebase project must already exist. If not, create one at [Firebase console](https://console.firebase.google.com/) (see [Create a Firebase project](https://firebase.google.com/docs/android/setup)).
**Documentation:** https://github.com/capawesome-team/capacitor-firebase/blob/main/docs/firebase-setup.md

Only the user can do the steps in the Firebase console. Ask the user to do them and to place the downloaded file at the path below. Apply all file changes directly.

Run the steps only for the platforms of the project (`android/`, `ios/`, Web).

## Plugin version

The major version of the `@capacitor-firebase/*` plugins must match the Capacitor major version of the project. Read the version of `@capacitor/core` in `package.json`. Its first number is the Capacitor major version.

| Capacitor | Plugin version | `firebase` package | Status |
| --- | --- | --- | --- |
| 9 | `@9` | `firebase@13` | Active support |
| 8 | `@8` | `firebase@12` | Deprecated |
| 7 | `@7` | `firebase@11` | Deprecated |
| 6 | `@6` | `firebase@11` | Deprecated |

A Capacitor 9 project runs, for example, `npm install @capacitor-firebase/app@9 firebase@13`. A Capacitor 8 project runs `npm install @capacitor-firebase/app@8 firebase@12`.

- Never install a plugin or the `firebase` package without a version. npm then installs the newest version. In a project with an older Capacitor version this stops the install with `ERESOLVE`.
- All `@capacitor-firebase/*` plugins of a project need the same major version. If `package.json` already lists one with another major version than the table names, tell the user and stop. All of them must move to the same version first. The file `BREAKING.md` of each package lists the changes, for example https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/app/BREAKING.md.
- The `firebase` package is the Firebase JavaScript SDK. `firebase@13` needs Node.js 24.12 or newer. Check with `node --version`.
- Version 9 needs a `minSdkVersion` of 26 or higher on Android and an iOS deployment target of 16.0 or higher. These are the minimum values of Capacitor 9 too. Version 8 needs 24 and 15.0.

The reference file of each plugin marks the steps, methods and options that differ between version 9 and version 8. There, "version 9" means the plugin in a Capacitor 9 project and "version 8" the plugin in a Capacitor 8 project. The file `BREAKING.md` of each package has the full list of changes.

## iOS dependency manager

Version 9 of the plugins supports Swift Package Manager (SPM) only. Firebase does not publish version 13 of its Apple SDKs to CocoaPods. Check the iOS project before installing version 9:

- `ios/App/CapApp-SPM/Package.swift` exists: the project uses SPM. Go on.
- `ios/App/Podfile` exists: the project uses CocoaPods. Do not install version 9 yet. The iOS project must move to SPM first. First check `package.json` for ML Kit plugins:

  ```bash
  grep -n '"@capacitor-mlkit/' package.json
  ```

  - The command prints a line: the project uses a Capacitor ML Kit plugin. Tell the user what the move to SPM means for it. CocoaPods is the supported way to use the ML Kit plugins on iOS. Their support for SPM is experimental. With SPM they load ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugins. Its binaries are rebuilt and changed by a third party and may stop working at any time. Version 9 of the Firebase plugins and version 9 of the ML Kit plugins build and run together on SPM without an extra step for the combination. This was tested only with `@capacitor-mlkit/barcode-scanning` and Firebase iOS SDK 13.3.0. All of this holds for version 9 of the ML Kit plugins that have iOS code. Version 8 or older of the ML Kit plugins does not support SPM, and the `capacitor-app-spm-migration` skill stops for it. The reference file of each ML Kit plugin has its SPM steps, for example [mlkit-translation.md](mlkit-translation.md).
  - The command prints nothing: there is nothing more to check.

  Then stop and tell the user that the iOS project must move to SPM first. The `capacitor-app-spm-migration` skill does that. Go on after the migration.

Version 8 supports CocoaPods and SPM.

## Android

Skip steps 1 and 2 if `android/app/google-services.json` exists.

### 1. Register the app with Firebase (user)

1. Go to the [Firebase console](https://console.firebase.google.com/).
2. In the project overview page, click the **Android** icon (or **Add app** if an app already exists).
3. Enter the app's package name (the `appId` value from `capacitor.config.json` or `capacitor.config.ts`) in the **Android package name** field.
4. (Optional) Enter **App nickname** and **Debug signing certificate SHA-1**.
5. Click **Register app**.

### 2. Add the Firebase configuration file (user)

1. Click **Download google-services.json**.
2. Move the file to `android/app/google-services.json`.

### 3. Add the Google services Gradle plugin

1. Open the **root-level** Gradle file `android/build.gradle`. If it has no `com.google.gms:google-services` line, add the plugin as a buildscript dependency. Use version `4.5.0` for Capacitor 9, `4.4.4` for Capacitor 8 and `4.4.2` for Capacitor 7:

```diff
 buildscript {
     dependencies {
+        classpath 'com.google.gms:google-services:4.5.0'
     }
 }
```

2. Open the **app-level** Gradle file `android/app/build.gradle`. If it has no `com.google.gms.google-services` line, apply the plugin:

```diff
 apply plugin: 'com.android.application'
+apply plugin: 'com.google.gms.google-services'
```

## iOS

Skip steps 1 and 2 if `ios/App/App/GoogleService-Info.plist` exists.

### 1. Register the app with Firebase (user)

1. Go to the [Firebase console](https://console.firebase.google.com/).
2. In the project overview page, click the **iOS+** icon (or **Add app** if an app already exists).
3. Enter the app's bundle ID (the `appId` value from `capacitor.config.json` or `capacitor.config.ts`) in the **bundle ID** field.
4. (Optional) Enter **App nickname** and **App Store ID**.
5. Click **Register app**.

### 2. Add the Firebase configuration file (user)

1. Click **Download GoogleService-Info.plist**.
2. Move the file to `ios/App/App/GoogleService-Info.plist`.

### 3. Register the file in the Xcode project

The file must be part of the Xcode project. A file that only lies in the folder is not bundled with the app.

1. Check whether the project knows the file:

```bash
grep -c "GoogleService-Info.plist" ios/App/App.xcodeproj/project.pbxproj
```

2. If the result is `0`, ask the user to do this in Xcode: drag `ios/App/App/GoogleService-Info.plist` into the Xcode file explorer under `App/App`. If prompted, select to add the config file to all targets.

## Web

### 1. Register the app with Firebase (user)

1. Go to the [Firebase console](https://console.firebase.google.com/).
2. In the project overview page, click the **Web** icon (or **Add app** if an app already exists).
3. Enter an **App nickname**.
4. Click **Register app**.
5. Copy the `firebaseConfig` object that the console shows.

### 2. Initialize the Firebase JavaScript SDK

Install the `firebase` package if `package.json` does not list it. This is the command for version 9 of the plugins. Use `firebase@12` with version 8 and `firebase@11` with version 7 or 6:

```bash
npm install firebase@13
```

If `package.json` lists `firebase` with another major version than the plugin version needs, tell the user before changing it. The app may use the Firebase JavaScript SDK in its own code.

Initialize Firebase once at app start, with the `firebaseConfig` object from the console. Run this on the Web only. Android and iOS read their configuration files.

```typescript
import { Capacitor } from '@capacitor/core';
import { initializeApp } from 'firebase/app';

if (Capacitor.getPlatform() === 'web') {
  initializeApp({
    apiKey: 'YOUR_API_KEY',
    authDomain: 'YOUR_AUTH_DOMAIN',
    projectId: 'YOUR_PROJECT_ID',
    storageBucket: 'YOUR_STORAGE_BUCKET',
    messagingSenderId: 'YOUR_SENDER_ID',
    appId: 'YOUR_APP_ID',
  });
}
```

The plugins use the `firebase` package only on the Web. On Android and iOS they use the native Firebase SDKs. The bundler of the app still looks for the package when it builds the app, so keep it installed. An app that only runs on Android and iOS can leave it out if the bundler is told to skip it. See https://github.com/capawesome-team/capacitor-firebase/blob/main/docs/firebase-js-sdk.md.

## Version of an Android library

Only if the app needs another version of a native Android library than the plugin states, for example to solve a conflict with another library. The reference file of each plugin names the library.

### Version 9

The plugin states the version itself. It no longer reads a variable such as `firebaseMessagingVersion` from `android/variables.gradle`. Set the version in `android/app/build.gradle`. Replace the library and `<version>`:

```diff
 dependencies {
+    constraints {
+        implementation('com.google.firebase:firebase-messaging') {
+            version {
+                strictly '<version>'
+            }
+        }
+    }
 }
```

If `android/variables.gradle` still sets such a variable, the plugin ignores it. Remove the line only if no other plugin reads the variable. Check with the name of the variable:

```bash
grep -rn "firebaseMessagingVersion" node_modules --include=build.gradle
```

If the command prints a line, keep the variable.

This holds for the Firebase, Google Play services, Google Identity and Facebook libraries. The plugins still read the variables of the AndroidX libraries, for example `androidxCredentialsVersion` and `androidxCredentialsPlayServicesAuthVersion` in `@capacitor-firebase/authentication`.

### Version 8

Set the variable that the reference file of the plugin names in `android/variables.gradle`.

## Firebase Emulator on Android

Only if the app calls `useEmulator()` of a plugin (Authentication, Firestore, Functions or Storage) in a Capacitor 9 project.

On a device or an emulator device with Android 17 (API level 37) or newer, the app needs the `ACCESS_LOCAL_NETWORK` permission to reach the Firebase Emulator. This also applies to the address `10.0.2.2` of an Android emulator device. Without the permission the calls to the Firebase Emulator time out.

Add the permission to the manifest of the debug builds. Create `android/app/src/debug/AndroidManifest.xml` with this content, or add the `uses-permission` line if the file exists:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.ACCESS_LOCAL_NETWORK" />
</manifest>
```

Then grant the permission on the device. Replace `<application-id>` with the `applicationId` of `android/app/build.gradle`:

```bash
adb shell pm grant <application-id> android.permission.ACCESS_LOCAL_NETWORK
```

See [Accessing Devices on the Local Network](https://capacitorjs.com/docs/android/configuration#accessing-devices-on-the-local-network) for other ways to grant it.

## Swift Package Manager options

Some plugins need a `symlink` entry under `experimental.ios.spm.packageOptions` in `capacitor.config.json` (or `capacitor.config.ts`). The entry avoids a SwiftPM package identity collision. Which plugins need it depends on the plugin version.

### Version 9 (Capacitor 9)

Only two plugins need the entry:

- `@capacitor-firebase/app-check`: always.
- `@capacitor-firebase/app`: only if `package.json` also lists `@capacitor/app`.

Remove the entry of every other `@capacitor-firebase/*` plugin. These plugins do not need it, and with Capacitor CLI 9.0.0 the entry stops the iOS build.

Only if the project needs one of these two entries: the `symlink` option needs Capacitor CLI 9.1.0 or newer. With CLI 9.0.0 the iOS build fails. Read `version` in `node_modules/@capacitor/cli/package.json`. If it is lower than `9.1.0`, tell the user that the Capacitor packages of the project must be updated to 9.1.0 or newer, and ask before the update. After the user's yes, run:

```bash
npm install @capacitor/core@^9.1.0 @capacitor/ios@^9.1.0 @capacitor/android@^9.1.0
npm install -D @capacitor/cli@^9.1.0
```

Leave out `@capacitor/android` if the project has no `android/` directory. A project that needs neither of the two entries skips this update.

### Version 8 (Capacitor 8)

Only with SPM, so only if `ios/App/CapApp-SPM/Package.swift` exists. Every installed `@capacitor-firebase/*` plugin needs one entry. `packageOptions` requires Capacitor CLI 8.4.0 or newer. Check the `@capacitor/cli` version in `package.json`.

In a Capacitor 7 or 6 project the option does not exist. Skip this section there.

### The entry

The entry has the same form for every plugin: the package name is the key and `"symlink": true` is the value. With version 8, add one such entry for each installed `@capacitor-firebase/*` plugin, for example with the key `@capacitor-firebase/firestore`.

Merge all entries into one `packageOptions` object. Keep the entries of other plugins. This example has the two entries of version 9:

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/app": {
            "symlink": true
          },
          "@capacitor-firebase/app-check": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

Run `npx cap sync ios` after the change.
