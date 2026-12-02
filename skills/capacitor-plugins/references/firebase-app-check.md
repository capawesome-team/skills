# Firebase App Check

Unofficial Capacitor plugin for Firebase App Check. Protects backend resources from abuse.

**Package:** `@capacitor-firebase/app-check`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/app-check/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/app-check firebase@12
npx cap sync
```

## Configuration

### Android

The plugin uses the Play Integrity provider. The user must set it up in the Firebase console. See [Set up your Firebase project](https://firebase.google.com/docs/app-check/android/play-integrity-provider#project-setup).

Optional Gradle variables in `android/variables.gradle`:

- `firebaseAppCheckPlayIntegrityVersion`: version of `com.google.firebase:firebase-appcheck-playintegrity` (default: `19.0.1`)
- `firebaseAppCheckDebugVersion`: version of `com.google.firebase:firebase-appcheck-debug` (default: `19.0.1`)

### iOS

The plugin uses the default provider of the Firebase SDK. That is DeviceCheck on a device. The user must set it up in the Firebase console. See [Set up your Firebase project](https://firebase.google.com/docs/app-check/ios/devicecheck-provider#project-setup). The private key (`*.p8`) uploaded to Firebase must have `DeviceCheck` selected as a service.

The `debugToken` option of `initialize()` has no effect on iOS.

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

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

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

#### App Attest or the debug provider (optional)

To use App Attest or the debug provider, set a provider factory before Firebase is configured. Edit `ios/App/App/AppDelegate.swift`:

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

The plugin uses reCAPTCHA v3 by default. The user must set it up in the Firebase console. See [Set up your Firebase project](https://firebase.google.com/docs/app-check/web/recaptcha-provider#project-setup).

## Usage

```typescript
import { FirebaseAppCheck, ReCaptchaV3Provider } from '@capacitor-firebase/app-check';
import { Capacitor } from '@capacitor/core';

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
- The `provider` option of `initialize()` is Web only. It accepts a `ReCaptchaV3Provider`, `ReCaptchaEnterpriseProvider` or `CustomProvider` instance.
- For emulators and other unverified devices, pass `debugToken: true` to `initialize()`. On Web, `debugToken` also accepts a predefined token string.
- For Android debug: run `adb logcat | grep DebugAppCheckProvider` to get the debug secret. Register it in the Firebase console under **App Check** > **Manage debug tokens**.
- Do not use `debugToken` in production. The `debug` option is deprecated. Use `debugToken`.
- `removeAllListeners()` is Web only.
