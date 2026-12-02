# Firebase SDK Setup

Required setup steps to add Firebase to a Capacitor project. Complete these **before** installing any `@capacitor-firebase/*` plugin.

**Prerequisite:** A Firebase project must already exist. If not, create one at [Firebase console](https://console.firebase.google.com/) (see [Create a Firebase project](https://firebase.google.com/docs/android/setup)).
**Documentation:** https://github.com/capawesome-team/capacitor-firebase/blob/main/docs/firebase-setup.md

Only the user can do the steps in the Firebase console. Ask the user to do them and to place the downloaded file at the path below. Apply all file changes directly.

Run the steps only for the platforms of the project (`android/`, `ios/`, Web).

## Plugin version

Version 8.x of the `@capacitor-firebase/*` plugins requires Capacitor 8. Read the `@capacitor/core` version in `package.json`. In a Capacitor 7 project, install version 7.x of the plugin, for example `npm install @capacitor-firebase/app@7`. Version 7.x is deprecated.

The plugins limit the version of the `firebase` package, the Firebase JavaScript SDK. Version 8.x of the plugins needs `firebase@12`. Version 7.x and 6.x need `firebase@11`. Never install `firebase` without a version. A newer major version stops the install with `ERESOLVE`.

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

1. Open the **root-level** Gradle file `android/build.gradle`. If it has no `com.google.gms:google-services` line, add the plugin as a buildscript dependency. Use version `4.4.4` for Capacitor 8 and `4.4.2` for Capacitor 7:

```diff
 buildscript {
     dependencies {
+        classpath 'com.google.gms:google-services:4.4.4'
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

Install the `firebase` package if `package.json` does not list it. Use `firebase@11` with version 7.x or 6.x of the plugins:

```bash
npm install firebase@12
```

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

## iOS with Swift Package Manager

A project uses Swift Package Manager (SPM) if `ios/App/CapApp-SPM/Package.swift` exists. It uses CocoaPods if `ios/App/Podfile` exists.

With SPM, every installed `@capacitor-firebase/*` plugin needs one `packageOptions` entry in `capacitor.config.json` (or `capacitor.config.ts`). The reference file of each plugin shows its entry. Merge the entries of all installed Firebase plugins into one `packageOptions` object:

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/app": {
            "symlink": true
          },
          "@capacitor-firebase/messaging": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer. Check the `@capacitor/cli` version in `package.json`. Run `npx cap sync ios` after the change.
