# Google Play Services

Check whether Google Play Services is available on the device, find out why it is not, and prompt the user to install, enable or update it.

**Package:** `@capawesome/capacitor-google-play-services`
**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/google-play-services.md

## Installation

```bash
npm install @capawesome/capacitor-google-play-services@0.2
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

No additional configuration is required.

## Usage

### Check the availability

```typescript
import { GooglePlayServices } from '@capawesome/capacitor-google-play-services';

const { isAvailable } = await GooglePlayServices.isAvailable();
```

### Detect devices without Google Play Services

```typescript
import { GooglePlayServices, Status } from '@capawesome/capacitor-google-play-services';

const { status } = await GooglePlayServices.getStatus();
if (status === Status.ServiceMissing) {
  // Device without Google Play Services (e.g. Huawei with HMS, Amazon Fire, AOSP builds)
} else if (status !== Status.Success) {
  // Installed but disabled, outdated, updating or invalid
}
```

### Make Google Play Services available

```typescript
import { ErrorCode, GooglePlayServices } from '@capawesome/capacitor-google-play-services';

try {
  await GooglePlayServices.makeAvailable();
} catch (error) {
  if (error.code === ErrorCode.Canceled) {
    console.log('The user dismissed the dialog.');
  }
}
```

### Get the version

```typescript
import { GooglePlayServices } from '@capawesome/capacitor-google-play-services';

const { version } = await GooglePlayServices.getVersion();
```

## Notes

- Android-only. On iOS and Web, `isAvailable()` resolves with `isAvailable: false` and all other methods reject with the `UNIMPLEMENTED` error code, so guard calls with `Capacitor.getPlatform() === 'android'` in cross-platform apps.
- `Capacitor.isPluginAvailable('GooglePlayServices')` returns `true` on iOS and Web. Never use it to find out whether the plugin works. Check the platform with `Capacitor.getPlatform()` instead.
- `Status` values: `SUCCESS`, `SERVICE_MISSING`, `SERVICE_DISABLED`, `SERVICE_VERSION_UPDATE_REQUIRED`, `SERVICE_UPDATING`, `SERVICE_INVALID`. `isAvailable()` resolves to `true` only for `SUCCESS`.
- `getVersion()` resolves to `0` if Google Play Services is not installed.
- `makeAvailable()` shows Google's system dialog and resolves once Google Play Services is usable. It cannot install Google Play Services on devices without the Google Play Store (e.g. Huawei with HMS), so check `getStatus()` first and only call it for `SERVICE_DISABLED`, `SERVICE_VERSION_UPDATE_REQUIRED` or `SERVICE_UPDATING`. Dismissing the dialog rejects with the `CANCELED` error code; unresolvable cases reject with Google's error message.
- The availability check runs in the bundled `play-services-base` client library, so it does not crash on devices without Google Play Services.
- `ErrorCode` values: `CANCELED`.
