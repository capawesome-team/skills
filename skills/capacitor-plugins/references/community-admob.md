# AdMob

Capacitor plugin for native Google AdMob ads (banner, interstitial, rewarded video, rewarded interstitial, app open).

**Package:** `@capacitor-community/admob`

**Platforms:** Android, iOS
**Documentation:** https://github.com/capacitor-community/admob (guides: https://docs.rdlabo.dev/projects/capacitor-admob)

## Installation

```bash
npm install @capacitor-community/admob
npx cap sync
```

Version 8 requires Capacitor 8.5 or later, iOS 15 or later and Android API 24 or later. In a Capacitor 7 project install `@capacitor-community/admob@7`.

The plugin ships the Google Mobile Ads SDK (25.4.x on Android, 13.11.0 on iOS). Do not add a second Mobile Ads dependency.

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

- `playServicesAdsVersion`: version of `com.google.android.gms:play-services-ads` (default: `25.4.+`)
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
- The recommended order is: `requestConsentInfo()` -> `showConsentForm()` (if required) -> check `canRequestAds` -> `initialize()` -> show ads.
- For tests use Google's demo ad units: banner `ca-app-pub-3940256099942544/6300978111` on Android and `ca-app-pub-3940256099942544/2934735716` on iOS.
- The banner sits above the WebView and can cover HTML.
- App open ads use `loadAppOpen()`, `showAppOpen()` and `isAppOpenLoaded()`.
- Supports Server-Side Verification (SSV) for rewarded ads via the `ssv` option on `RewardAdOptions`.
- `BannerAdSize` options: `ADAPTIVE_BANNER` (default), `BANNER`, `FULL_BANNER`, `LARGE_BANNER`, `MEDIUM_RECTANGLE`, `LEADERBOARD`, `SMART_BANNER`.
- iOS tracking authorization can be managed via `trackingAuthorizationStatus()` and `requestTrackingAuthorization()`.
- If CocoaPods cannot resolve `Google-Mobile-Ads-SDK`, run `pod repo update` in `ios/App`, then `npx cap sync ios` again.
