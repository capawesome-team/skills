# Firebase Remote Config

Unofficial Capacitor plugin for Firebase Remote Config. Fetch, activate, and read configuration values.

**Package:** `@capacitor-firebase/remote-config`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/remote-config/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/remote-config firebase@12
npx cap sync
```

## Configuration

### Android

Google Analytics is required for conditional targeting of app instances to user properties and audiences. If the app uses conditions, also install `@capacitor-firebase/analytics` (see [firebase-analytics.md](firebase-analytics.md)).

Optional. To change the version of `com.google.firebase:firebase-config`, set `firebaseConfigVersion` in `android/variables.gradle` (default: `23.0.1`).

### iOS

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/remote-config": {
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
import { FirebaseRemoteConfig } from '@capacitor-firebase/remote-config';

await FirebaseRemoteConfig.fetchAndActivate();

const { value: isSale } = await FirebaseRemoteConfig.getBoolean({ key: 'is_sale' });
const { value: licenseKey } = await FirebaseRemoteConfig.getString({ key: 'license_key' });
const { value: maintenance } = await FirebaseRemoteConfig.getNumber({ key: 'upcoming_maintenance' });
```

## Notes

- Fetched values must be activated before the getters return them. Call `fetchAndActivate()`, or `fetchConfig()` followed by `activate()`.
- Default `minimumFetchIntervalInSeconds` is 43200 (12 hours). Set it lower during development with `setSettings({ fetchTimeoutInSeconds: 10, minimumFetchIntervalInSeconds: 0 })`.
- `setMinimumFetchInterval()` is Web only. The `minimumFetchIntervalInSeconds` option of `fetchConfig()` is Android/iOS only.
- `addConfigUpdateListener()` / `removeConfigUpdateListener()` are Android/iOS only.
- The getters also return a `source` field: `Static` (0), `Default` (1), or `Remote` (2).
- `setDefaults()` sets default values. `getAll()` returns all values (since 8.3.0). `setCustomSignals()` sets signals for targeting.
