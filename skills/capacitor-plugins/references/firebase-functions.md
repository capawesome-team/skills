# Firebase Functions

Unofficial Capacitor plugin for Firebase Cloud Functions. Call callable functions by name or URL.

**Package:** `@capacitor-firebase/functions`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/cloud-functions.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/functions@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/functions@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-functions`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set `firebaseFunctionsVersion` in `android/variables.gradle` (default: `22.1.0`).

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

#### Swift Package Manager

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/functions` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/functions`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

## Usage

```typescript
import { FirebaseFunctions } from '@capacitor-firebase/functions';

const { data } = await FirebaseFunctions.callByName({
  name: 'helloWorld',
  data: { key: 'value' },
});

const { data: data2 } = await FirebaseFunctions.callByUrl({
  url: 'https://us-central1-YOUR_PROJECT_ID.cloudfunctions.net/helloWorld',
  data: { key: 'value' },
});
```

## Notes

- The plugin uses the `firebase` package only on the Web. The bundler of the app still needs it at build time, so keep it in the install command.
- `callByName()` supports an optional `region` parameter. Use `callByUrl()` for a function on a custom domain.
- `data` accepts strings, numbers, booleans, arrays and objects.
- Null values with version 9: on Android, a `null` in the result of a function is returned, as on iOS and Web. With version 8 it was missing on Android. A function that returned `null` gave a result without `data`, and a key with the value `null` was missing in an object. Check code that treats a missing value and a `null` value in different ways.
- `useEmulator({ host, port })` connects to the Cloud Functions emulator. The default port is 5001. For Android Emulator use host `10.0.2.2`.
- For the emulator on Android, enable cleartext traffic in the Capacitor config: `{ "server": { "cleartext": true } }`. Do not ship this setting to production.
- For the emulator on Android in a Capacitor 9 project, the app needs the `ACCESS_LOCAL_NETWORK` permission on Android 17 or newer. See "Firebase Emulator on Android" in [Firebase SDK Setup](firebase-sdk-setup.md).
- For the emulator on iOS with version 9: the Firebase SDK does not send Auth, App Check and FCM tokens over HTTP to an emulator host other than `localhost`. If such a token exists, for example because a user is signed in, the call rejects with an `unauthenticated` error. This affects a real device that connects to the emulator on the computer. The simulator is not affected. Use the simulator or connect to the emulator over HTTPS.
