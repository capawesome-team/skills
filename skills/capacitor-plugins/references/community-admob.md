# AdMob

Capacitor plugin for native Google AdMob ads (banner, interstitial, rewarded video, rewarded interstitial, app open).

**Package:** `@capacitor-community/admob`

**Platforms:** Android, iOS
**Documentation:** https://github.com/capacitor-community/admob (guides: https://docs.rdlabo.dev/projects/capacitor-admob)

## Installation

```bash
npm install @capacitor-community/admob@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. It needs iOS 16 or later and Android API 26 or later. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6. Version 8 needs Capacitor 8.5 or later, iOS 15 or later and Android API 24 or later.

The plugin ships the Google Mobile Ads SDK. Do not add a second Mobile Ads dependency. In version 9 it ships Google Mobile Ads Next-Gen 1.2.1 on Android and Google Mobile Ads 13.13.0 on iOS. In version 8 it ships Google Mobile Ads 25.4.x on Android and 13.11.0 on iOS.

## Configuration

### Android

Add the AdMob Application ID to `android/app/src/main/AndroidManifest.xml` under `<manifest><application>`:

```xml
<meta-data
  android:name="com.google.android.gms.ads.APPLICATION_ID"
  android:value="@string/admob_app_id"/>
```

Add to `android/app/src/main/res/values/strings.xml`:

```xml
<string name="admob_app_id">[APP_ID]</string>
```

Replace `[APP_ID]` with the AdMob **application** ID, not an ad unit ID.

#### Variables

Optional. Override these in `android/variables.gradle` only when a specific version is needed:

- In version 9, `mobileAdsNextGenVersion`: version of `com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk` (default: `1.2.1`)
- In version 8, `playServicesAdsVersion`: version of `com.google.android.gms:play-services-ads` (default: `25.4.+`)
- `userMessagingPlatformVersion`: version of `com.google.android.ump:user-messaging-platform` (default: `4.0.0`)
- `androidxCoreKTXVersion`: version of `androidx.core:core-ktx` (default: `1.15.0`)

### iOS

Add the following to `ios/App/App/Info.plist` inside the outermost `<dict>`:

```xml
<key>GADIsAdManagerApp</key>
<true/>
<key>GADApplicationIdentifier</key>
<string>[APP_ID]</string>
<key>SKAdNetworkItems</key>
<array>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>cstr6suwn9.skadnetwork</string>
  </dict>
</array>
<key>NSUserTrackingUsageDescription</key>
<string>This identifier will be used to deliver personalized ads to you.</string>
```

Replace `[APP_ID]` with the AdMob application ID. Describe the real tracking use in `NSUserTrackingUsageDescription`. The `SKAdNetworkItems` snippet has only Google's own identifier. Add the other IDs from Google's [iOS setup guide](https://developers.google.com/admob/ios/quick-start#update_your_infoplist).

Only in a CocoaPods project, which has the file `ios/App/Podfile`. A project with Swift Package Manager needs no step. Add the local pod of the WebView Native UI Engine to the app target in `ios/App/Podfile`, outside the `def capacitor_pods` block:

```diff
 target 'App' do
   capacitor_pods
+  pod 'WebViewNativeUIEngine', :path => '../../node_modules/@webview-native-ui/engine'
 end
```

In version 8, first install the engine as a direct dependency with `npm install '@webview-native-ui/engine@^1.0.10'`. In version 9, the engine comes with the plugin. Then run `npx cap sync ios`.

## Usage

### Consent and Initialize

Request consent first. Initialize the SDK only when ads may be requested.

```typescript
import { AdMob, AdmobConsentStatus } from '@capacitor-community/admob';

let consentInfo = await AdMob.requestConsentInfo();
if (consentInfo.isConsentFormAvailable && consentInfo.status === AdmobConsentStatus.REQUIRED) {
  consentInfo = await AdMob.showConsentForm();
}
if (consentInfo.canRequestAds) {
  await AdMob.initialize();
}
```

### Banner Ad

```typescript
import { AdMob, BannerAdOptions, BannerAdSize, BannerAdPosition } from '@capacitor-community/admob';

const options: BannerAdOptions = {
  adId: 'YOUR_AD_UNIT_ID',
  adSize: BannerAdSize.ADAPTIVE_BANNER,
  position: BannerAdPosition.BOTTOM_CENTER,
};
await AdMob.showBanner(options);

// Hide, resume, or remove
await AdMob.hideBanner();
await AdMob.resumeBanner();
await AdMob.removeBanner();
```

### Interstitial Ad

```typescript
import { AdMob, AdOptions } from '@capacitor-community/admob';

const options: AdOptions = { adId: 'YOUR_AD_UNIT_ID' };
await AdMob.prepareInterstitial(options);
await AdMob.showInterstitial();
```

### Rewarded Video Ad

```typescript
import { AdMob, RewardAdOptions, RewardAdPluginEvents } from '@capacitor-community/admob';

AdMob.addListener(RewardAdPluginEvents.Rewarded, (reward) => {
  console.log('User earned reward:', reward.type, reward.amount);
});

const options: RewardAdOptions = { adId: 'YOUR_AD_UNIT_ID' };
await AdMob.prepareRewardVideoAd(options);
await AdMob.showRewardVideoAd();
```

## Notes

- Always call `AdMob.initialize()` before showing ads.
- In version 9 on Android, remove a `com.google.android.gms:play-services-ads` dependency of the app, and check that the mediation adapters of the app support the Next-Gen SDK. The mute and volume methods of the plugin resolve without an effect on Android.
- The recommended order is: `requestConsentInfo()` -> `showConsentForm()` (if required) -> check `canRequestAds` -> `initialize()` -> show ads.
- For tests use Google's demo ad units: banner `ca-app-pub-3940256099942544/6300978111` on Android and `ca-app-pub-3940256099942544/2934735716` on iOS.
- The banner sits above the WebView and can cover HTML.
- App open ads use `loadAppOpen()`, `showAppOpen()` and `isAppOpenLoaded()`.
- Supports Server-Side Verification (SSV) for rewarded ads via the `ssv` option on `RewardAdOptions`.
- `BannerAdSize` options: `ADAPTIVE_BANNER` (default), `BANNER`, `FULL_BANNER`, `LARGE_BANNER`, `MEDIUM_RECTANGLE`, `LEADERBOARD`, `SMART_BANNER`.
- iOS tracking authorization can be managed via `trackingAuthorizationStatus()` and `requestTrackingAuthorization()`.
- If CocoaPods cannot resolve `Google-Mobile-Ads-SDK`, run `pod repo update` in `ios/App`, then `npx cap sync ios` again.
