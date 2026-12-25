# App Update

Retrieve app update information and perform in-app updates on Android. Check for available updates on iOS.

**Package:** `@capawesome/capacitor-app-update`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/app-update.md

## Installation

```bash
npm install @capawesome/capacitor-app-update@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

No additional configuration is required.

## Usage

### Get app update info

```typescript
import { Capacitor } from '@capacitor/core';
import { AppUpdate } from '@capawesome/capacitor-app-update';

const result = await AppUpdate.getAppUpdateInfo();
if (Capacitor.getPlatform() === 'android') {
  console.log('Current version code:', result.currentVersionCode);
  console.log('Available version code:', result.availableVersionCode);
} else {
  console.log('Current version:', result.currentVersionName);
  console.log('Available version:', result.availableVersionName);
}
```

### Open the app store

```typescript
import { AppUpdate } from '@capawesome/capacitor-app-update';

await AppUpdate.openAppStore();

// With options:
await AppUpdate.openAppStore({
  androidPackageName: 'com.example.app',  // Android only
  appId: '123456789',                      // iOS only
});
```

### Perform an immediate update (Android only)

```typescript
import { AppUpdate, AppUpdateAvailability } from '@capawesome/capacitor-app-update';

const info = await AppUpdate.getAppUpdateInfo();
if (info.updateAvailability === AppUpdateAvailability.UPDATE_AVAILABLE && info.immediateUpdateAllowed) {
  await AppUpdate.performImmediateUpdate();
}
```

### Flexible update flow (Android only)

```typescript
import { AppUpdate, AppUpdateAvailability } from '@capawesome/capacitor-app-update';

const info = await AppUpdate.getAppUpdateInfo();
if (info.updateAvailability === AppUpdateAvailability.UPDATE_AVAILABLE && info.flexibleUpdateAllowed) {
  await AppUpdate.addListener('onFlexibleUpdateStateChange', (state) => {
    console.log('Install status:', state.installStatus);
    console.log('Bytes downloaded:', state.bytesDownloaded);
  });

  await AppUpdate.startFlexibleUpdate();

  // After download completes, restart to install:
  await AppUpdate.completeFlexibleUpdate();
}
```

## Notes

- On iOS, `getAppUpdateInfo()` accepts a `country` option (ISO 3166-1 alpha-2 code) to search a specific App Store region.
- `AppUpdateAvailability` values: `UNKNOWN` (0), `UPDATE_NOT_AVAILABLE` (1), `UPDATE_AVAILABLE` (2), `UPDATE_IN_PROGRESS` (3).
- In-app updates (immediate and flexible) are Android-only features using Google Play's in-app update API. On iOS, `performImmediateUpdate()`, `startFlexibleUpdate()` and `completeFlexibleUpdate()` reject with the error code `UNIMPLEMENTED`.
- On Android, `getAppUpdateInfo()` rejects with the error code `UNAVAILABLE` if Google Play Services is missing, disabled or too old.
- On iOS, `openAppStore()` rejects without a code if the App Store page could not be opened.
- On Web, all methods reject with the error code `UNIMPLEMENTED`.
- `availableVersionName` is iOS-only. `availableVersionCode` is Android-only.
- For testing on Android, use internal app sharing: https://developer.android.com/guide/playcore/in-app-updates/test
