# Stripe Identity

Stripe Identity SDK bindings for Capacitor applications. Enables identity verification flows.

**Package:** `@capacitor-community/stripe-identity`

**Platforms:** Android, iOS, Web
**Documentation:** https://docs.rdlabo.dev/projects/capacitor-stripe-identity

## Installation

```bash
npm install @capacitor-community/stripe-identity@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. It needs iOS 16.0 or later and Android `minSdkVersion` 26 or higher. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6. Version 8 needs iOS 15.0 or later and Android `minSdkVersion` 24 or higher.

## Configuration

### iOS

Add camera usage description to `ios/App/App/Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required for identity verification.</string>
```

The app must have a primary App Icon in the iOS asset catalog. The plugin reads it from `CFBundleIcons` in `Info.plist` and uses it as the logo of the sheet. Without it, `create()` rejects and the `FailedToLoad` event fires.

### Android

Change the base application theme to a MaterialComponents theme in `android/app/src/main/res/values/styles.xml`:

```diff
- <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
+ <style name="AppTheme" parent="Theme.MaterialComponents.DayNight">
```

Any Material Components parent theme works. The sheet uses the `ic_launcher` mipmap of the app as its icon.

## Usage

```typescript
import { StripeIdentity, IdentityVerificationSheetEventsEnum } from '@capacitor-community/stripe-identity';

// Listen for verification result
const listener = await StripeIdentity.addListener(
  IdentityVerificationSheetEventsEnum.VerificationResult,
  (result) => {
    console.log(result);
    listener.remove();
  },
);

// Initialize (required only for Web)
await StripeIdentity.initialize({ publishableKey: 'pk_test_xxx' });

// Create verification sheet
await StripeIdentity.create({
  ephemeralKeySecret: 'ek_xxx',
  verificationId: 'vs_xxx',
  clientSecret: 'cs_xxx', // required only for Web
});

// Present verification sheet
await StripeIdentity.present();
```

## Notes

- `initialize()` is only needed on the Web platform. Call it with a publishable key before `create()` and `present()`. Native platforms resolve it without using the key.
- `clientSecret` in `create()` is only required for the Web platform.
- Verification result includes `result` (Completed, Canceled, or Failed) and an optional `error` object with `code` and `message`.
- Events: `IdentityVerificationSheetEventsEnum.Loaded`, `FailedToLoad`, and `VerificationResult`.
