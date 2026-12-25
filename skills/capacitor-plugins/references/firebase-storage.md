# Firebase Storage

Unofficial Capacitor plugin for Firebase Cloud Storage. Upload, download, delete, list files, manage metadata.

**Package:** `@capacitor-firebase/storage`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/cloud-storage.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/storage@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/storage@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-storage`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set `firebaseStorageVersion` in `android/variables.gradle` (default: `22.0.1`).

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

#### Swift Package Manager

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/storage` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/storage`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

## Usage

```typescript
import { FirebaseStorage } from '@capacitor-firebase/storage';

await FirebaseStorage.uploadFile(
  { path: 'images/mountains.png', uri: 'file:///path/to/mountains.png' },
  (event, error) => {
    if (error) { console.error(error); }
    else if (event?.completed) { console.log('Upload complete'); }
  },
);

await FirebaseStorage.downloadFile(
  { path: 'images/mountains.png', uri: 'file:///path/to/mountains.png' },
  (event, error) => {
    if (error) { console.error(error); }
    else if (event?.completed) { console.log('Download complete'); }
  },
);

const { downloadUrl } = await FirebaseStorage.getDownloadUrl({
  path: 'images/mountains.png',
});

await FirebaseStorage.deleteFile({ path: 'images/mountains.png' });

const { items } = await FirebaseStorage.listFiles({ path: 'images' });
```

## Notes

- The plugin uses the `firebase` package only on the Web. The bundler of the app still needs it at build time, so keep it in the install command.
- `uploadFile()` and `downloadFile()` use a callback for progress: `progress` (0-1), `bytesTransferred`, `totalBytes`, `completed`. `bytesTransferred` and `totalBytes` are Android/Web only.
- On Android and iOS, pass the file as `uri`. On Web, pass a `Blob` as `blob` to `uploadFile()`.
- `downloadFile()` requires plugin version 8.2.0 or newer. On Android and iOS it writes to `uri`. On Web the file is in `event.blob`.
- `getMetadata()` and `updateMetadata()` read and change file metadata. `listFiles()` supports `maxResults` and `pageToken`.
- `getMetadata()` with version 9 returns `generation` and `metadataGeneration` as strings on every platform. With version 8, iOS returned numbers.
- `listFiles()` with version 9 returns the `path` of each file without a leading slash on every platform, for example `images/mountains.png`. With version 8, Android returned `/images/mountains.png`.
- For emulator on Android, enable cleartext traffic: `{ "server": { "cleartext": true } }`. Do not ship this setting to production.
- `useEmulator()` default port is 9199. For Android Emulator use host `10.0.2.2`.
- For the emulator on Android in a Capacitor 9 project, the app needs the `ACCESS_LOCAL_NETWORK` permission on Android 17 or newer. See "Firebase Emulator on Android" in [Firebase SDK Setup](firebase-sdk-setup.md).
- For the emulator on iOS with version 9: the Firebase SDK does not send Auth and App Check tokens over HTTP to an emulator host other than `localhost`. If such a token exists, for example because a user is signed in, the call rejects with an `unauthenticated` error. This affects a real device that connects to the emulator on the computer. The simulator is not affected. Use the simulator or connect to the emulator over HTTPS.
