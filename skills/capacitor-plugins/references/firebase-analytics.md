# Firebase Analytics

Unofficial Capacitor plugin for Firebase Analytics. Tracks events, user properties, screens, and consent.

**Package:** `@capacitor-firebase/analytics`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/analytics/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/analytics@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/analytics@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-analytics`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set `firebaseAnalyticsVersion` in `android/variables.gradle` (default: `23.0.0`).

To disable Analytics data collection or Advertising ID collection, see [Configure Analytics data collection](https://firebase.google.com/docs/analytics/configure-data-collection?platform=android).

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

To disable Analytics data collection, see [Configure Analytics data collection](https://firebase.google.com/docs/analytics/configure-data-collection?platform=ios).

#### CocoaPods (version 8 and older)

Only with version 8 or older and only if `ios/App/Podfile` exists. Add the pod to `ios/App/Podfile` under `# Add your Pods here` (not in `def capacitor_pods`):

```diff
 target 'App' do
   capacitor_pods
   # Add your Pods here
+  pod 'CapacitorFirebaseAnalytics/Analytics', :path => '../../node_modules/@capacitor-firebase/analytics'
 end
```

To disable IDFA collection, use `CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport` instead of `CapacitorFirebaseAnalytics/Analytics`.

#### Swift Package Manager

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/analytics` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/analytics`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

To disable IDFA collection, enable the `AnalyticsWithoutAdIdSupport` package trait in `capacitor.config.json` (or `capacitor.config.ts`). In version 9 this trait replaces the pod `CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport`:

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

Package traits need the `swiftToolsVersion` of the example. In a Capacitor 8 project they also need Capacitor CLI 8.3.0 or newer and Xcode 16.3 or newer.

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

Consent mode with version 9. `setConsent()` takes one optional property per consent type, so one call sets several types:

```typescript
import { ConsentStatus, FirebaseAnalytics } from '@capacitor-firebase/analytics';

await FirebaseAnalytics.setConsent({
  adStorage: ConsentStatus.Denied,
  analyticsStorage: ConsentStatus.Granted,
});
```

Consent mode with version 8. `setConsent()` takes `type` and `status`, so each consent type needs its own call:

```typescript
import { ConsentStatus, ConsentType, FirebaseAnalytics } from '@capacitor-firebase/analytics';

await FirebaseAnalytics.setConsent({
  type: ConsentType.AnalyticsStorage,
  status: ConsentStatus.Granted,
});
```

## Notes

- `getAppInstanceId()`, `resetAnalyticsData()`, `setSessionTimeoutDuration()` are Android/iOS only.
- `isEnabled()` is Web only.
- The `screenClassOverride` option of `setCurrentScreen()` sets the class of the screen. If it is not set, the screen class on Android is the class of the activity. On iOS, it is the class of the view controller that shows the web view, which is `CAPBridgeViewController` unless the app uses a subclass. This is the same in a Capacitor 8 and a Capacitor 9 app. On the Web, no screen class is sent.
- `setEnabled()` takes effect on the next app run.
- The `initiateOnDeviceConversionMeasurementWith...()` methods and `logTransaction()` are iOS only.
- `setConsent()` with version 9: the properties are `adPersonalization`, `adStorage`, `adUserData`, `analyticsStorage`, `functionalityStorage`, `personalizationStorage` and `securityStorage`. The last three only exist on Web. On Android and iOS, setting them has no effect. A consent type that is not set keeps its status. By default, every consent type is granted. A call without any consent type rejects. That includes a call with the old options `type` and `status`. A status other than `ConsentStatus.Granted` or `ConsentStatus.Denied` rejects on all platforms. The `ConsentType` enum is removed.
- With version 9 on Web, call `setConsent()` after every page load. Set all consent types with one call at the start of the page. Until the first other call of the plugin, a `setConsent()` call replaces the call before it. So never use one call per consent type there. On Android and iOS the status is kept across app starts.
- `getAppInstanceId()` returns no ID if the analytics storage consent is set to denied.
