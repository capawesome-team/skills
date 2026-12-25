# Firebase App Check

Unofficial Capacitor plugin for Firebase App Check. Protects backend resources from abuse.

**Package:** `@capacitor-firebase/app-check`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/app-check.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/app-check@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/app-check@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

The plugin uses the Play Integrity provider. The user must set it up in the Firebase console. See [Set up your Firebase project](https://firebase.google.com/docs/app-check/android/play-integrity-provider#project-setup).

Optional. To change the version of `com.google.firebase:firebase-appcheck-playintegrity` or `com.google.firebase:firebase-appcheck-debug`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set these variables in `android/variables.gradle`:

- `firebaseAppCheckPlayIntegrityVersion`: version of `com.google.firebase:firebase-appcheck-playintegrity` (default: `19.0.1`)
- `firebaseAppCheckDebugVersion`: version of `com.google.firebase:firebase-appcheck-debug` (default: `19.0.1`)

### iOS

The provider and the setup differ between version 9 and version 8. Apply only the section of the installed version.

#### Version 9: App Attest

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

The plugin uses the provider that `initialize()` selects. That is App Attest by default and the debug provider if `debugToken` is set. DeviceCheck is no longer used.

1. User: register the app with the App Attest provider in the Firebase console. See [Set up your Firebase project](https://firebase.google.com/docs/app-check/ios/app-attest-provider#project-setup).
2. The app needs the **App Attest** capability. Add its entitlement by the rule in [ios-entitlements.md](ios-entitlements.md). The value must be `production`:

```xml
<key>com.apple.developer.devicecheck.appattest-environment</key>
<string>production</string>
```

3. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Version 9 always needs it. Keep the `packageOptions` entries of other plugins. The `symlink` option needs Capacitor CLI 9.1.0 or newer. With CLI 9.0.0 the iOS build fails. See "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) for the check.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/app-check": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

4. Check whether the app configures Firebase in its own native code:

```bash
grep -rn "FirebaseApp.configure()" ios/App/App
```

If there is no match, skip this step. The plugins configure Firebase themselves. If there is a match, install the provider factory of the plugin right before that call. Otherwise `initialize()` rejects. For a call in `ios/App/App/AppDelegate.swift`:

```diff
 import FirebaseCore
+import FirebaseAppCheckPlugin

 func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
+    FirebaseAppCheckPlugin.installProviderFactory()
     FirebaseApp.configure()
     return true
 }
```

5. Check whether the app sets its own provider factory:

```bash
grep -rn "setAppCheckProviderFactory" ios/App/App
```

If there is a match, remove that call and the factory class it uses. The plugin sets its own provider factory. The class `CustomAppCheckProviderFactory` of the plugin is no longer public in version 9, so native code of the app must not name it.

#### Version 8: DeviceCheck

The plugin uses the default provider of the Firebase SDK. That is DeviceCheck on a device. The user must set it up in the Firebase console. See [Set up your Firebase project](https://firebase.google.com/docs/app-check/ios/devicecheck-provider#project-setup). The private key (`*.p8`) uploaded to Firebase must have `DeviceCheck` selected as a service.

The `debugToken` option of `initialize()` has no effect on iOS.

Only if `ios/App/CapApp-SPM/Package.swift` exists: add the `symlink` entry that step 3 of the version 9 section shows. `packageOptions` requires Capacitor CLI 8.4.0 or newer.

Optional. To use App Attest or the debug provider with version 8, set a provider factory before Firebase is configured. Edit `ios/App/App/AppDelegate.swift`:

```diff
+import FirebaseAppCheck
+import FirebaseCore
+
+class MyAppCheckProviderFactory: NSObject, AppCheckProviderFactory {
+    func createProvider(with app: FirebaseApp) -> AppCheckProvider? {
+        #if targetEnvironment(simulator)
+        return AppCheckDebugProvider(app: app)
+        #else
+        return AppAttestProvider(app: app)
+        #endif
+    }
+}

 func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
+    AppCheck.setAppCheckProviderFactory(MyAppCheckProviderFactory())
+    FirebaseApp.configure()
     return true
 }
```

For App Attest, see [Set up your Firebase project](https://firebase.google.com/docs/app-check/ios/app-attest-provider#project-setup).

### Web

The user must set up a provider in the Firebase console, for example reCAPTCHA v3. See [Set up your Firebase project](https://firebase.google.com/docs/app-check/web/recaptcha-provider#project-setup).

## Usage

```typescript
import { FirebaseAppCheck } from '@capacitor-firebase/app-check';
import { Capacitor } from '@capacitor/core';
import { ReCaptchaV3Provider } from 'firebase/app-check';

await FirebaseAppCheck.initialize({
  provider:
    Capacitor.getPlatform() === 'web'
      ? new ReCaptchaV3Provider('YOUR_RECAPTCHA_SITE_KEY')
      : undefined,
});

const { token } = await FirebaseAppCheck.getToken({ forceRefresh: false });

await FirebaseAppCheck.setTokenAutoRefreshEnabled({ enabled: true });

await FirebaseAppCheck.addListener('tokenChanged', (event) => {
  console.log('tokenChanged', event);
});
```

## Notes

- `initialize()` can only be called once per app.
- With version 9, call `initialize()` at app start, before any other Firebase call. Until then no App Check token is available on Android and iOS. On iOS, `getToken()` rejects with `App Check has not been initialized.` and the other Firebase products send their requests without a valid token.
- The `provider` option of `initialize()` is Web only. It accepts a `ReCaptchaV3Provider`, `ReCaptchaEnterpriseProvider` or `CustomProvider` instance. Import these classes from `firebase/app-check`, not from the plugin.
- With version 9, `provider` is required on the Web. Without it `initialize()` rejects with `provider must be provided.` With version 8 it is optional and the plugin uses reCAPTCHA v3 with the deprecated `siteKey` option. Version 9 has no `siteKey` option.
- For emulators, simulators and other unverified devices, pass `debugToken: true` to `initialize()`. On Web, `debugToken` also accepts a predefined token string. With version 9, an iOS simulator needs `debugToken`, because App Attest does not work on a simulator. Without it, `getToken()` rejects with the error code `UNAVAILABLE` on a simulator or a device without App Attest.
- For Android debug: run `adb logcat | grep DebugAppCheckProvider` to get the debug secret. Register it in the Firebase console under **App Check** > **Manage debug tokens**.
- For iOS debug with version 9: start the app from Xcode and let it request a token, for example with `getToken()`. Search the Xcode console for `App Check debug token`. Register the token in the Firebase console under **App Check** > **Manage debug tokens**.
- Do not use `debugToken` in production. The `debug` option is deprecated in version 8 and removed in version 9. Use `debugToken: true`. With `debug: true`, version 9 does not use the debug provider.
- `removeAllListeners()` is Web only.
