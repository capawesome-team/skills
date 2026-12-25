# Firebase Remote Config

Unofficial Capacitor plugin for Firebase Remote Config. Fetch, activate, and read configuration values.

**Package:** `@capacitor-firebase/remote-config`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/remote-config.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/remote-config@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/remote-config@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

Google Analytics is required for conditional targeting of app instances to user properties and audiences. If the app uses conditions, also install `@capacitor-firebase/analytics` (see [firebase-analytics.md](firebase-analytics.md)).

Optional. To change the version of `com.google.firebase:firebase-config`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set `firebaseConfigVersion` in `android/variables.gradle` (default: `23.0.1`).

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

#### Swift Package Manager

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/remote-config` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/remote-config`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

## Usage

```typescript
import { FirebaseRemoteConfig } from '@capacitor-firebase/remote-config';

await FirebaseRemoteConfig.fetchAndActivate();

const { value: isSale } = await FirebaseRemoteConfig.getBoolean({ key: 'is_sale' });
const { value: licenseKey } = await FirebaseRemoteConfig.getString({ key: 'license_key' });
const { value: maintenance } = await FirebaseRemoteConfig.getNumber({ key: 'upcoming_maintenance' });
```

## Notes

- Fetched values must be activated before the getters return them. Call `fetchAndActivate()`, or `fetchConfig()` followed by `activate()`.
- Default `minimumFetchIntervalInSeconds` is 43200 (12 hours). Set it lower during development with `setSettings({ fetchTimeoutInSeconds: 10, minimumFetchIntervalInSeconds: 0 })`.
- Pass both settings in one `setSettings()` call. A setting that the call leaves out goes back to its default: 60 seconds for `fetchTimeoutInSeconds` and 43200 seconds for `minimumFetchIntervalInSeconds`. With version 8, the Web kept the value of an earlier call.
- `setMinimumFetchInterval()` is removed in version 9. Use `setSettings()`, which works on Android, iOS and Web. With version 8 the method is deprecated and Web only.
- The `minimumFetchIntervalInSeconds` option of `fetchConfig()` is Android/iOS only. With version 9, a `fetchConfig()` call without this option uses the interval of `setSettings()` on every platform. With version 8, such a call always used 43200 seconds on Android and iOS.
- On Android, `setSettings()` keeps its values across app starts.
- `addConfigUpdateListener()` / `removeConfigUpdateListener()` are Android/iOS only.
- The getters also return a `source` field: `Static` (0), `Default` (1), or `Remote` (2). With version 9 the `source` property is no longer optional in the types.
- `setDefaults()` sets default values and `getAll()` returns all values. Both need version 8.3.0 or newer. `setCustomSignals()` sets signals for targeting and needs version 8.4.0 or newer.
