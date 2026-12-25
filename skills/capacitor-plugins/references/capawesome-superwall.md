# Superwall

Unofficial Capacitor plugin for the Superwall SDK for remotely-configured paywalls, feature gating, and subscription management.

**Package:** `@capawesome/capacitor-superwall`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/superwall.md

## Installation

```bash
npm install @capawesome/capacitor-superwall@0.2
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Variables

Optionally define in `android/variables.gradle`:

- `$androidxCoreVersion` version of `androidx.core:core` (default: `1.19.1`)

#### Manifest

Add required activities inside the `application` tag in `android/app/src/main/AndroidManifest.xml`:

```xml
<activity
  android:name="com.superwall.sdk.paywall.view.SuperwallPaywallActivity"
  android:theme="@style/Theme.MaterialComponents.DayNight.NoActionBar"
  android:configChanges="orientation|screenSize|keyboardHidden">
</activity>
<activity android:name="com.superwall.sdk.debug.DebugViewActivity" />
<activity android:name="com.superwall.sdk.debug.localizations.SWLocalizationActivity" />
<activity android:name="com.superwall.sdk.debug.SWConsoleActivity" />
```

Set your app's theme in the `android:theme` attribute of `SuperwallPaywallActivity`.

### iOS

This plugin supports Swift Package Manager only. It does not support CocoaPods. If `ios/App/Podfile` exists, the project must move to Swift Package Manager first. Use the skill `capacitor-app-spm-migration` for that, then install this plugin.

## Usage

### Configure the SDK

```typescript
import { Superwall } from '@capawesome/capacitor-superwall';

await Superwall.configure({
  apiKey: 'pk_your_api_key_here',
  options: {
    paywalls: { shouldPreload: true, automaticallyDismiss: true },
    logging: { level: 'WARN', scopes: ['ALL'] },
  },
});
```

### Show a paywall

```typescript
import { Superwall } from '@capawesome/capacitor-superwall';

const result = await Superwall.register({
  placement: 'premium_feature',
  params: { user_level: 5, source: 'settings' },
});
console.log('Result:', result.result); // 'PURCHASED', 'CANCELLED', or 'RESTORED'
```

### Identify users and set attributes

```typescript
import { Superwall } from '@capawesome/capacitor-superwall';

await Superwall.identify({ userId: 'user_123' });

await Superwall.setUserAttributes({
  attributes: { username: 'john_doe', subscription_tier: 'free' },
});

const { status } = await Superwall.getSubscriptionStatus();
console.log('Status:', status); // 'ACTIVE', 'INACTIVE', or 'UNKNOWN'
```

### Listen for events

```typescript
import { Superwall } from '@capawesome/capacitor-superwall';

await Superwall.addListener('superwallEvent', (event) => {
  console.log('Event:', event.type, event.data);
});

await Superwall.addListener('subscriptionStatusDidChange', (event) => {
  console.log('Status changed:', event.status);
});

await Superwall.addListener('paywallPresented', (event) => {
  console.log('Paywall shown:', event.paywallInfo.placement);
});
```

## Notes

- `configure()` must be called once before all other methods.
- `register()` is the primary method for feature gating and paywall presentation.
- `getPresentationResult()` checks if a paywall would be shown without presenting it.
- `reset()` clears identity and paywall assignments (use on logout).
- Other methods: `handleDeepLink({ url })` for campaign deep links, `dismiss()`, `restorePurchases()`, `getUserId()`, `getIsLoggedIn()`.
- User attribute keys starting with `$` are reserved for Superwall use.
- Events: `superwallEvent`, `subscriptionStatusDidChange`, `paywallPresented`, `paywallWillDismiss`, `paywallDismissed`, `customPaywallAction`.
- On Android, the Superwall SDK uses version `9.1.0` of the Google Play Billing Library. If another library in the app uses an older version of the Google Play Billing Library, Gradle picks version `9.1.0` for it as well.
- On Android, the Superwall SDK collects the public IP address of the device for apps that use the Superwall MMP or set an AppsFlyer ID. Take this into account in the data safety form of the app.
- This plugin is not affiliated with or endorsed by Superwall / Nest 22, Inc.
