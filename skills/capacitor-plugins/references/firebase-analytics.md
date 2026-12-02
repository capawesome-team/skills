# Firebase Analytics

Unofficial Capacitor plugin for Firebase Analytics. Tracks events, user properties, screens, and consent.

**Package:** `@capacitor-firebase/analytics`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/analytics/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/analytics firebase@12
npx cap sync
```

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-analytics`, set `firebaseAnalyticsVersion` in `android/variables.gradle` (default: `23.0.0`).

To disable Analytics data collection or Advertising ID collection, see [Configure Analytics data collection](https://firebase.google.com/docs/analytics/configure-data-collection?platform=android).

### iOS

To disable Analytics data collection, see [Configure Analytics data collection](https://firebase.google.com/docs/analytics/configure-data-collection?platform=ios).

#### CocoaPods

Only if `ios/App/Podfile` exists. Add the pod to `ios/App/Podfile` under `# Add your Pods here` (not in `def capacitor_pods`):

```diff
 target 'App' do
   capacitor_pods
   # Add your Pods here
+  pod 'CapacitorFirebaseAnalytics/Analytics', :path => '../../node_modules/@capacitor-firebase/analytics'
 end
```

To disable IDFA collection, use `CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport` instead of `CapacitorFirebaseAnalytics/Analytics`.

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/analytics": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

To disable IDFA collection, enable the `AnalyticsWithoutAdIdSupport` package trait in the same `spm` object:

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "swiftToolsVersion": "6.1",
        "packageTraits": {
          "@capacitor-firebase/analytics": ["AnalyticsWithoutAdIdSupport"]
        }
      }
    }
  }
}
```

SPM trait support requires Capacitor CLI 8.3.0+ and Xcode 16.3+ (Swift 6.1+).

## Usage

```typescript
import { FirebaseAnalytics } from '@capacitor-firebase/analytics';

await FirebaseAnalytics.logEvent({
  name: 'sign_up',
  params: { method: 'password' },
});

await FirebaseAnalytics.setUserId({ userId: '123' });

await FirebaseAnalytics.setUserProperty({ key: 'language', value: 'en' });

await FirebaseAnalytics.setCurrentScreen({
  screenName: 'Login',
  screenClassOverride: 'LoginPage',
});

await FirebaseAnalytics.setEnabled({ enabled: true });
```

## Notes

- `getAppInstanceId()`, `resetAnalyticsData()`, `setSessionTimeoutDuration()` are Android/iOS only.
- `isEnabled()` is Web only.
- The `screenClassOverride` option of `setCurrentScreen()` is Android/iOS only.
- `setEnabled()` takes effect on the next app run.
- The `initiateOnDeviceConversionMeasurementWith...()` methods are iOS only. `logTransaction()` is iOS 15.0+ only.
- Consent mode supported via `setConsent()`. `getAppInstanceId()` returns no ID if the analytics storage consent is set to denied.
