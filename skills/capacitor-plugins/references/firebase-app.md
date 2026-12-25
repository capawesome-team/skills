# Firebase App

Unofficial Capacitor plugin for Firebase App. Provides access to the Firebase app name and configuration options, and can initialize another Firebase app.

**Package:** `@capacitor-firebase/app`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/app.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/app@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/app@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-common`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set `firebaseCommonVersion` in `android/variables.gradle` (default: `22.0.1`).

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

#### Swift Package Manager

The plugin can need a `symlink` entry in `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. When to add it:

- **Version 9:** only if `package.json` also lists `@capacitor/app`. The option needs Capacitor CLI 9.1.0 or newer. With CLI 9.0.0 the iOS build fails. See "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) for the check.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. `packageOptions` requires Capacitor CLI 8.4.0 or newer.

Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/app": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

## Usage

```typescript
import { FirebaseApp } from '@capacitor-firebase/app';

const { name } = await FirebaseApp.getName();
const options = await FirebaseApp.getOptions();
```

Initialize another Firebase app, for example for a second Firebase project. This needs version 8.7.0 or newer:

```typescript
import { FirebaseApp } from '@capacitor-firebase/app';

const { apps } = await FirebaseApp.getApps();
if (!apps.some((app) => app.name === 'secondary')) {
  await FirebaseApp.initializeApp({
    name: 'secondary',
    options: {
      apiKey: 'YOUR_API_KEY',
      applicationId: 'YOUR_APP_ID',
      gcmSenderId: 'YOUR_SENDER_ID',
      projectId: 'YOUR_PROJECT_ID',
    },
  });
}
```

## Notes

- `getName()` and `getOptions()` return the name and the configuration of the default Firebase app.
- Without a default app, `getName()` and `getOptions()` reject on every platform with version 9. On iOS the message is `The default app has not been initialized.` With version 8, iOS returned an empty name and empty strings.
- With version 9, `getOptions()` returns an empty string for a value that the configuration does not hold, on every platform. With version 8, the key was missing on Android.
- `initializeApp()` rejects if an app with the same name exists. Check `getApps()` first. On Android and iOS the app exists until the native app is restarted. On Web it exists until the page is reloaded.
- Android, iOS and Web each have their own app ID and API key. Pass the values of the platform the app runs on to `initializeApp()`.
- Pass the name as `appName` to the methods of a plugin that supports it, such as Authentication and Firestore, to use this app in place of the default app.
