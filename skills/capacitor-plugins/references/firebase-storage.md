# Firebase Storage

Unofficial Capacitor plugin for Firebase Cloud Storage. Upload, download, delete, list files, manage metadata.

**Package:** `@capacitor-firebase/storage`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/cloud-storage/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/storage
npx cap sync
```

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-storage`, set `firebaseStorageVersion` in `android/variables.gradle` (default: `22.0.1`).

### iOS

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/storage": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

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

- The `firebase` package is only needed on the Web. If the project targets the Web and `package.json` does not list it, run `npm install firebase@12`.
- `uploadFile()` and `downloadFile()` use a callback for progress: `progress` (0-1), `bytesTransferred`, `totalBytes`, `completed`. `bytesTransferred` and `totalBytes` are Android/Web only.
- On Android and iOS, pass the file as `uri`. On Web, pass a `Blob` as `blob` to `uploadFile()`.
- `downloadFile()` requires plugin version 8.2.0 or newer. On Android and iOS it writes to `uri`. On Web the file is in `event.blob`.
- `getMetadata()` and `updateMetadata()` read and change file metadata. `listFiles()` supports `maxResults` and `pageToken`.
- For emulator on Android, enable cleartext traffic: `{ "server": { "cleartext": true } }`. Do not ship this setting to production.
- `useEmulator()` default port is 9199. For Android Emulator use host `10.0.2.2`.
