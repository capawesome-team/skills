# Upgrade 8 → 9: Capacitor Firebase plugins

This file lists the breaking changes of the Capacitor Firebase plugins (`@capacitor-firebase/*`) between their version for Capacitor 8 and their version for Capacitor 9. Part 4 of the procedure in `upgrade-v8-to-v9-plugins.md` uses this file. Read only the blocks of the plugins that the `package.json` of the app lists. Run every search command from the project root.

All eleven plugins move to version 9 together. On the Web they need `firebase@13`. On iOS they support Swift Package Manager only.

**Firebase together with ML Kit on iOS:** An app that uses a Capacitor Firebase plugin in version 9 together with a Capacitor ML Kit plugin (`@capacitor-mlkit/*`) must use Swift Package Manager on iOS. ML Kit then loads from an experimental, unofficial community package. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

## Contents

- [`@capacitor-firebase/analytics`](#capacitor-firebaseanalytics)
- [`@capacitor-firebase/app`](#capacitor-firebaseapp)
- [`@capacitor-firebase/app-check`](#capacitor-firebaseapp-check)
- [`@capacitor-firebase/authentication`](#capacitor-firebaseauthentication)
- [`@capacitor-firebase/crashlytics`](#capacitor-firebasecrashlytics)
- [`@capacitor-firebase/firestore`](#capacitor-firebasefirestore)
- [`@capacitor-firebase/functions`](#capacitor-firebasefunctions)
- [`@capacitor-firebase/messaging`](#capacitor-firebasemessaging)
- [`@capacitor-firebase/performance`](#capacitor-firebaseperformance)
- [`@capacitor-firebase/remote-config`](#capacitor-firebaseremote-config)
- [`@capacitor-firebase/storage`](#capacitor-firebasestorage)

## `@capacitor-firebase/analytics`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

If your `Podfile` has the `CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport` pod, enable the `AnalyticsWithoutAdIdSupport` package trait instead, see [Disable IDFA collection](https://github.com/capawesome-team/capacitor-firebase/tree/main/packages/analytics#disable-idfa-collection). The `CapacitorFirebaseAnalytics/Analytics` pod needs no replacement.

The project uses Swift Package Manager at this point, so the `Podfile` is gone. Read its last version from git with the two commands under "The old `Podfile`" in Part 4 of `upgrade-v8-to-v9-plugins.md`. If git never had the file, ask the user which of the two pods the app used. If the Capacitor configuration already has the `AnalyticsWithoutAdIdSupport` trait for this plugin, there is nothing to do.

To enable the trait, add the following to `capacitor.config.json` (or `capacitor.config.ts`):

```diff
 {
   "experimental": {
     "ios": {
       "spm": {
+        "swiftToolsVersion": "6.1",
+        "packageTraits": {
+          "@capacitor-firebase/analytics": ["AnalyticsWithoutAdIdSupport"]
+        }
       }
     }
   }
 }
```

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/analytics` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/analytics": {
-     "symlink": true
-   }
  }
```

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### Screen class on iOS

In a Capacitor 9 app, the Firebase SDK records a new screen class for the screen of the app on iOS. Before, it was `CAPBridgeViewController`. Now it is the name of the SwiftUI hosting controller of the app, which starts with `_TtGC7SwiftUI19UIHostingController`. This comes from the new entry point of Capacitor 9. You see it in `screen_view` events, unless you set the `screenClassOverride` option of `setCurrentScreen(...)`.

Nothing to change in the code. Tell the user about the new screen class.

### `setConsent`

This affects every app that calls `setConsent(...)`. The method now takes one optional property for each consent type, so that one call sets several consent types. This is how the Firebase SDKs work. The `type` and `status` options and the `ConsentType` enum have been removed.

```bash
grep -rnE "FirebaseAnalytics\.setConsent\(|ConsentType" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- await FirebaseAnalytics.setConsent({
-   type: ConsentType.AdStorage,
-   status: ConsentStatus.Granted,
- });
- await FirebaseAnalytics.setConsent({
-   type: ConsentType.AnalyticsStorage,
-   status: ConsentStatus.Denied,
- });
+ await FirebaseAnalytics.setConsent({
+   adStorage: ConsentStatus.Granted,
+   analyticsStorage: ConsentStatus.Denied,
+ });
```

Each member of the removed enum becomes one property:

| Removed `ConsentType` member | Property of `setConsent(...)` |
| --- | --- |
| `ConsentType.AdPersonalization` | `adPersonalization` |
| `ConsentType.AdStorage` | `adStorage` |
| `ConsentType.AdUserData` | `adUserData` |
| `ConsentType.AnalyticsStorage` | `analyticsStorage` |
| `ConsentType.FunctionalityStorage` | `functionalityStorage` |
| `ConsentType.PersonalizationStorage` | `personalizationStorage` |

Remove the import of `ConsentType` as well. The new property `securityStorage` has no old member.

A consent type that is not set keeps its status, as before. A call without any consent type is rejected. This includes a call with the old options, so an old call is never ignored without notice.

A consent status other than `ConsentStatus.Granted` or `ConsentStatus.Denied` is rejected on all platforms. Before, Web treated such a value as denied.

The consent types `functionalityStorage`, `personalizationStorage` and `securityStorage` only exist on Web. On Android and iOS, setting them has no effect. Before, a call with `ConsentType.FunctionalityStorage` or `ConsentType.PersonalizationStorage` was rejected on Android and iOS.

On Web, set all consent types with one call at the start of the page. Until the first other call of this plugin, a `setConsent` call replaces the call before it. This was already so, but one call per consent type could then only set the last one.

### Android Gradle variables

The plugin no longer reads `firebaseAnalyticsVersion` (`com.google.firebase:firebase-analytics`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/app`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `symlink` package option

An app that uses this plugin together with the `@capacitor/app` plugin needs the `symlink` package option on iOS. The option needs version 9.1.0 or later of the Capacitor CLI (`@capacitor/cli`). With version 9.0.0, the iOS build fails, see [ionic-team/capacitor#8769](https://github.com/ionic-team/capacitor/issues/8769).

```bash
grep -n '"@capacitor/app"' package.json
grep -n -B1 "symlink" capacitor.config.*
npx cap --version
```

If `package.json` does not list `@capacitor/app`, skip this entry. Otherwise the Capacitor configuration (`capacitor.config.json` or `capacitor.config.ts`) must have this option. Add it if it is missing:

```diff
 {
   "experimental": {
     "ios": {
       "spm": {
+        "packageOptions": {
+          "@capacitor-firebase/app": {
+            "symlink": true
+          }
+        }
       }
     }
   }
 }
```

If the Capacitor CLI is older than 9.1.0, tell the user that the Capacitor packages of the project must be 9.1.0 or newer, and ask before the update. After the user's yes, raise `@capacitor/core`, `@capacitor/cli`, `@capacitor/android` and `@capacitor/ios` together to `@^9.1.0`.

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### No default app on iOS

On iOS, `getName` and `getOptions` now reject when there is no default app. The error message is `The default app has not been initialized.` Before, `getName` returned an empty name and `getOptions` returned empty strings. Android and Web have always rejected in this case.

```typescript
// Without a default app
const result = await FirebaseApp.getName();
// Before on iOS: { name: '' }
// Now on all platforms: the call rejects
```

The search finds the calls. Check code that tests for an empty name or for empty option values to find out whether a default app exists:

```bash
grep -rnE "FirebaseApp\.(getName|getOptions)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Missing option values on Android

On Android, `getOptions` now returns an empty string for a value that the configuration does not hold. Before, the key was missing in the result. iOS and Web have always returned an empty string.

```typescript
const result = await FirebaseApp.getOptions();
// Before on Android, without a database URL: no `databaseUrl` key
// Now on all platforms: { databaseUrl: '', ... }
```

The search finds the calls. Check code that tests for a missing value, for example `result.databaseUrl === undefined`, `'databaseUrl' in result` or a fallback such as `result.databaseUrl ?? 'none'`. An empty string does not trigger `??`:

```bash
grep -rnE "FirebaseApp\.getOptions\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Android Gradle variables

The plugin no longer reads `firebaseCommonVersion` (`com.google.firebase:firebase-common`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/app-check`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `symlink` package option

This plugin needs the `symlink` package option on iOS. The option needs version 9.1.0 or later of the Capacitor CLI (`@capacitor/cli`). With version 9.0.0, the iOS build fails, see [ionic-team/capacitor#8769](https://github.com/ionic-team/capacitor/issues/8769).

```bash
grep -n -B1 "symlink" capacitor.config.*
npx cap --version
```

The Capacitor configuration (`capacitor.config.json` or `capacitor.config.ts`) must have this option. Add it if it is missing:

```diff
 {
   "experimental": {
     "ios": {
       "spm": {
+        "packageOptions": {
+          "@capacitor-firebase/app-check": {
+            "symlink": true
+          }
+        }
       }
     }
   }
 }
```

If the Capacitor CLI is older than 9.1.0, tell the user that the Capacitor packages of the project must be 9.1.0 or newer, and ask before the update. After the user's yes, raise `@capacitor/core`, `@capacitor/cli`, `@capacitor/android` and `@capacitor/ios` together to `@^9.1.0`.

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### App Check provider on iOS

On iOS, the plugin now uses the provider that `initialize(...)` selects: App Attest by default and the debug provider if `debugToken` is set. Before, `initialize(...)` had no effect on the provider and DeviceCheck was used on a device.

What you need to do:

- **Set up App Attest.** Register your app with the App Attest provider in the Firebase console and add the App Attest capability to your app (see [Installation](https://github.com/capawesome-team/capacitor-firebase/tree/main/packages/app-check#ios)). DeviceCheck is no longer used. Both steps need the Firebase console and Xcode. Ask the user to do them. The App Attest environment in the `.entitlements` file of the app must be `production`. Check it after the user has added the capability: `grep -rn -A1 "appattest-environment" ios/App --include="*.entitlements"`.
- **Call `initialize(...)` at app start, before any other Firebase call.** Until then, no App Check token is available, as on Android. `getToken(...)` rejects with `App Check has not been initialized.` and the other Firebase products send their requests without a valid App Check token.
- **Set `debugToken` on a simulator.** Without it, App Attest is used, which is not supported on a simulator (see [Testing](https://github.com/capawesome-team/capacitor-firebase/tree/main/packages/app-check#testing)). On a simulator or a device without App Attest, `getToken(...)` then rejects with the error code `UNAVAILABLE`.
- **Remove your own provider factory.** If your app calls `AppCheck.setAppCheckProviderFactory(...)` in its native code, remove this call. The plugin now sets its own provider factory.
- **Install the provider factory if you configure Firebase yourself.** If your app calls `FirebaseApp.configure()` in its native code, call `FirebaseAppCheckPlugin.installProviderFactory()` right before it (see [Installation](https://github.com/capawesome-team/capacitor-firebase/tree/main/packages/app-check#ios)). Otherwise, `initialize(...)` rejects.

The `CustomAppCheckProviderFactory` class is no longer public.

The first search finds the `initialize(...)` calls in the web code. The second search finds the native code of the last two points:

```bash
grep -rnE "FirebaseAppCheck\.initialize\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```bash
grep -rnE "setAppCheckProviderFactory|CustomAppCheckProviderFactory|FirebaseApp\.configure\(\)" ios/App/App
```

Remove each `AppCheck.setAppCheckProviderFactory(...)` call. For a `FirebaseApp.configure()` call in `ios/App/App/AppDelegate.swift`:

```diff
 import FirebaseCore
+import FirebaseAppCheckPlugin

 func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
+    FirebaseAppCheckPlugin.installProviderFactory()
     FirebaseApp.configure()
     return true
 }
```

### `debug` option

The deprecated `debug` option of the `initialize(...)` method has been removed. Replace `debug: true` with `debugToken: true`. Otherwise, the plugin no longer uses the debug provider, and App Check fails on emulators and simulators.

`debug` is a common word. So the search finds the `initialize(...)` calls. Check the options of each call:

```bash
grep -rnE "FirebaseAppCheck\.initialize\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- await FirebaseAppCheck.initialize({ debug: true });
+ await FirebaseAppCheck.initialize({ debugToken: true });
```

### `siteKey` option

The deprecated `siteKey` option of the `initialize(...)` method has been removed. It was only available on the Web. Replace `siteKey: '<key>'` with `provider: new ReCaptchaV3Provider('<key>')` and import `ReCaptchaV3Provider` from `firebase/app-check`. On the Web, `initialize(...)` now rejects with `provider must be provided.` if the `provider` option is not set.

```bash
grep -rnE "siteKey|FirebaseAppCheck\.initialize\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
+ import { ReCaptchaV3Provider } from 'firebase/app-check';

- await FirebaseAppCheck.initialize({ siteKey: '<key>' });
+ await FirebaseAppCheck.initialize({ provider: new ReCaptchaV3Provider('<key>') });
```

An `initialize(...)` call that runs on the Web and has neither `siteKey` nor `provider` now rejects. Tell the user about such a call.

### Android Gradle variables

The plugin no longer reads `firebaseAppCheckPlayIntegrityVersion` (`com.google.firebase:firebase-appcheck-playintegrity`) and `firebaseAppCheckDebugVersion` (`com.google.firebase:firebase-appcheck-debug`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/authentication`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

For each of the pods `CapacitorFirebaseAuthentication/Google` and `CapacitorFirebaseAuthentication/Facebook` in your `Podfile`, enable the package trait with the same name (`Google`, `Facebook`), see [Google and Facebook SDK with Swift Package Manager](#google-and-facebook-sdk-with-swift-package-manager). That entry finds the needed traits from the web code, so it also works when `ios/App/Podfile` no longer exists.

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/authentication` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/authentication": {
-     "symlink": true
-   }
  }
```

### Android Dependencies

- On Android, the `androidxCredentialsVersion` variable has been updated to `1.6.0`.
- On Android, the `androidxCredentialsPlayServicesAuthVersion` variable has been updated to `1.6.0`.

If you followed the Google setup guide of an earlier version, your `variables.gradle` file sets `androidxCredentialsVersion = '1.3.0'`. Remove this line, so that both Credential Manager libraries use the same version.

```bash
grep -nE "androidxCredentialsVersion|androidxCredentialsPlayServicesAuthVersion" android/variables.gradle
```

```diff
 ext {
-    androidxCredentialsVersion = '1.3.0'
 }
```

For a hit with another value, tell the user which version the app sets.

Version `22.0.0` of `play-services-auth` no longer contains the legacy Google Sign-In API. If another library in your app still uses this API, set version `21.6.0` of `com.google.android.gms:play-services-auth` in `android/app/build.gradle` with a constraint, as "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md` shows.

Version `1.6.0` of the `androidx.credentials:credentials` library adds the `USE_BIOMETRIC` and `USE_FINGERPRINT` permissions to the manifest of your app. This affects apps that set the `rgcfaIncludeGoogle` variable. Android grants both permissions without a prompt.

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. The Google Sign-In SDK has been updated to version `10.1.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

This paragraph affects apps that enable the `Facebook` package trait. The Facebook SDK is now limited to version `18.0.x`, and Swift Package Manager resolves version `18.0.3`. Versions `18.1.0` to `19.0.1` of the Facebook SDK can stop an app from starting on iOS versions before iOS 26 after an App Store update, see the [changelog](https://github.com/facebook/facebook-ios-sdk/blob/main/CHANGELOG.md) of the Facebook SDK. Check these two cases:

- If your app already uses version `18.1.0` or `18.1.1` of the Facebook SDK, it goes back to version `18.0.3` and loses the changes and fixes of these versions, for example Limited Login Refresh.
- If your app or another package needs a newer version of the Facebook SDK, the packages cannot be resolved.

### `linkWithPhoneNumber` without a signed in user

On Android and iOS, `linkWithPhoneNumber` now rejects with `No user is signed in.` if no user is signed in on the native layer. No verification code is sent in this case.

Before, the call resolved and the code was sent. The error only came later, from `confirmVerificationCode` or the `phoneVerificationFailed` listener.

If your app uses the `skipNativeAuth` configuration option, no user is signed in on the native layer. Start the verification with `signInWithPhoneNumber` instead.

```bash
grep -rnE "linkWithPhoneNumber\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Provider link methods without a signed in user

A provider link method such as `linkWithGoogle` or `linkWithGithub` now rejects with `No user is signed in.` before the provider flow opens if no user is signed in on the native layer. This applies to all provider link methods on iOS and to `linkWithFacebook`, `linkWithGoogle` and `linkWithPlayGames` on Android. The other provider link methods on Android already did this, and so did the Web.

Before, the sign-in page or sheet of the provider opened first, and the call only rejected with this error after the user had finished the flow.

A link call that starts while a sign-in is still running is now rejected as well. Wait until the sign-in has finished before you call a link method.

```bash
grep -rnE "FirebaseAuthentication\.linkWith[A-Za-z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `confirmVerificationCode` with more than one verification

On Android and iOS, `confirmVerificationCode` now does what the call that started the verification asked for. A code from `signInWithPhoneNumber` signs in with the `skipNativeAuth` option of that call, and a code from `linkWithPhoneNumber` links. The plugin finds the verification by its `verificationId`.

Before, it followed the last `signInWithPhoneNumber` or `linkWithPhoneNumber` call, also if that call started another verification or failed.

On Android, a second call for the same phone number within the `timeout` of the first call starts no new verification, unless `resendCode` is set. The code then follows the first call.

```bash
grep -rnE "confirmVerificationCode\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `confirmVerificationCode` and the `skipNativeAuth` configuration option

On Android and iOS, `confirmVerificationCode` now follows the `skipNativeAuth` configuration option for a `verificationId` that the plugin does not know. This is the case after an app restart, because the plugin does not keep a verification across a restart. So the code signs in, also if the verification was started with `linkWithPhoneNumber`, and the `skipNativeAuth` option of the call before the restart is not kept.

Before, the confirm followed the last `signInWithPhoneNumber` or `linkWithPhoneNumber` call since the restart. Without such a call, the user was signed in on the native layer, also with `skipNativeAuth` set to `true`.

```bash
grep -rnE "confirmVerificationCode\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `skipNativeAuth` with web page providers and Game Center on iOS

On iOS, `signInWithGithub`, `signInWithMicrosoft`, `signInWithOpenIdConnect`, `signInWithTwitter`, `signInWithYahoo` and `signInWithGameCenter` no longer follow the `skipNativeAuth` option. They now always sign the user in on the native layer, as the web page providers already do on Android.

Before, such a call with `skipNativeAuth` resolved without a user. The `credential` of the result held no tokens, so your app could not use it to sign in with the Firebase JavaScript SDK.

Now, such a call signs the user in on the native layer and returns the `user`. This also triggers the `authStateChange` and `idTokenChange` listeners. Call `signOut()` to sign this user out again. If you pass `skipNativeAuth: false` to one of these methods, you can remove it.

The option still works with `signInWithApple`, `signInWithFacebook`, `signInWithGoogle` and `signInWithPhoneNumber`.

This entry only matters if the app uses `skipNativeAuth` and one of these methods. The first search covers the web code and the second the Capacitor configuration:

```bash
grep -rnE "skipNativeAuth|FirebaseAuthentication\.signInWith(Github|Microsoft|OpenIdConnect|Twitter|Yahoo|GameCenter)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```bash
grep -n "skipNativeAuth" capacitor.config.*
```

### `skipNativeAuth` option of the call with anonymous and email sign-in on iOS

On iOS, `signInAnonymously`, `signInWithEmailAndPassword` and `signInWithEmailLink` now follow the `skipNativeAuth` option of the call, as on Android. If the call does not set the option, the configuration value is used.

Before, these methods only read the configuration value on iOS.

These methods cannot be used with `skipNativeAuth` and reject if the option is on. So two cases change on iOS:

- A call with `skipNativeAuth: true` now rejects, also if the configuration option is off. Before, it signed the user in on the native layer.
- A call with `skipNativeAuth: false` now signs the user in on the native layer, also if the configuration option is on. Before, it rejected.

The search finds the calls. Only a call that passes `skipNativeAuth` is affected:

```bash
grep -rnE "FirebaseAuthentication\.(signInAnonymously|signInWithEmailAndPassword|signInWithEmailLink)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `useCredentialManager` option

This affects apps that pass the `useCredentialManager` option to `signInWithGoogle(...)` or `linkWithGoogle(...)`.

The `useCredentialManager` option has been removed. With the value `false`, it selected the legacy Google Sign-In API, and Google removed this API from version `22.0.0` of the `play-services-auth` library. The plugin now always uses the Credential Manager API to sign in with Google on Android. Remove the option from your calls:

```bash
grep -rnE "useCredentialManager" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- await FirebaseAuthentication.signInWithGoogle({ useCredentialManager: false });
+ await FirebaseAuthentication.signInWithGoogle();
```

For apps that set the option to `false`, the sign-in changes in these points:

- The user sees the sign-in sheet of Credential Manager instead of the account dialog of the legacy API.
- The result only contains an `accessToken` and a `serverAuthCode` if you pass the `scopes` option. They are issued for the scopes that you pass. The legacy API always returned both.
- With the `scopes` option, the user confirms the access on a second screen after the sign-in sheet. If the user closes that screen, the call is rejected.
- If no credential is available, the call is rejected with the error code `CREDENTIAL_NOT_AVAILABLE`.

### Play Games sign-in on Android

This affects apps that call `signInWithPlayGames(...)` or `linkWithPlayGames(...)`.

```bash
grep -rnE "signInWithPlayGames|linkWithPlayGames" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

The plugin now uses the Play Games Services v2 SDK to sign in with Play Games. Before, it used the legacy Google Sign-In API, and Google removed this API from version `22.0.0` of the `play-services-auth` library.

Update your app as follows:

1. Set the `rgcfaIncludePlayGames` variable to `true` in `android/variables.gradle`. Without it, the Play Games SDK is not part of your app, and the app crashes when it uses Play Games sign-in. The `rgcfaIncludeGoogle` variable is no longer needed for Play Games.

   ```diff
    ext {
   +    rgcfaIncludePlayGames = true
    }
   ```

2. Add your Play Games Services project ID to `android/app/src/main/res/values/strings.xml`. Ask the user for the ID. It is under the name of the game on the **Configuration** page of Play Games Services in the Play Console.

   ```diff
    <resources>
   +    <string name="game_services_project_id" translatable="false">0000000000</string>
    </resources>
   ```

3. Add the following entry inside the `application` tag of `android/app/src/main/AndroidManifest.xml`:

   ```diff
    <application>
   +    <meta-data android:name="com.google.android.gms.games.APP_ID" android:value="@string/game_services_project_id" />
    </application>
   ```

The steps come from [Set up authentication using Play Games Sign-In](https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-play-games.md).

The behavior changes in these points:

- The Play Games Services v2 SDK signs the player in when your app starts, before your app calls the plugin. A player without a Play Games profile is asked to create one at that moment. The setup guide shows how to turn this prompt off.
- If the sign-in does not complete, the call is rejected with the error code `SIGN_IN_CANCELED`. The SDK gives no reason. So this is also the result if the sign-in fails, for example without a network connection or with a wrong setup.
- The `credential` of the result no longer contains an `idToken`. The `serverAuthCode` is still returned.
- The `scopes` option is ignored. The `serverAuthCode` is only issued for the default scopes of Play Games. Before, the plugin always requested the email address and an ID token. If your backend exchanges the `serverAuthCode`, it no longer gets them.
- `signOut()` no longer signs the player out of Play Games. The Play Games Services v2 SDK has no sign-out. The player manages the account in the system settings.
- If Android ends your app while the sign-in is open, the sign-in is no longer finished after the restart, and the user starts it again. Before, the result could still arrive after the restart, through the `appRestoredResult` listener of the `@capacitor/app` plugin.

### Error code for the password reset limit on iOS

On iOS, `sendPasswordResetEmail` now rejects with the error code `auth/too-many-requests` when the limit for password reset emails is reached, as on Android and Web.

Before, the error code was `auth/internal-error`.

```bash
grep -rnE "FirebaseAuthentication\.sendPasswordResetEmail\(|auth/internal-error" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Error code for the password policy

On Android and iOS, a call that sets a password, for example `createUserWithEmailAndPassword` or `updatePassword`, now rejects with the error code `auth/password-does-not-meet-requirements` if the password does not meet the password policy of your Firebase project. The Web has always returned this code. Before, neither Android nor iOS returned it. On Android, the error message changed as well.

```bash
grep -rnE "FirebaseAuthentication\.(createUserWithEmailAndPassword|updatePassword)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `authDomain` configuration option

The `authDomain` configuration option is now applied on Android and iOS. Before, the option was ignored and the default domain of the Firebase project was used.

```bash
grep -n "authDomain" capacitor.config.*
```

If your Capacitor configuration contains `authDomain`, the sign-in pages of the web based providers (for example GitHub, Microsoft, Twitter, Yahoo and OpenID Connect) now open on that domain. Check the value before you upgrade:

- It must be the host name without a scheme, for example `auth.example.com`.
- It must be an authorized domain of your Firebase project and be set up as a custom auth domain.

Remove the option if you want to keep the default domain. Ask the user which of the two the app needs.

### Canceled sign-in and link flows

If the user cancels a sign-in or link flow, the call now rejects with the new error code `SIGN_IN_CANCELED` (`ErrorCode.SignInCanceled`) and the message `The user canceled the sign-in flow.` on every platform. Before, the error code and the message depended on the platform and the provider:

| Platform | Provider                                                 | Error code before           |
| -------- | -------------------------------------------------------- | --------------------------- |
| Android  | Apple, GitHub, Microsoft, Twitter, Yahoo, OpenID Connect | `auth/web-context-canceled` |
| Android  | Facebook, Google, Play Games                             | none                        |
| iOS      | GitHub, Microsoft, Twitter, Yahoo, OpenID Connect        | `auth/popup-closed-by-user` |
| iOS      | Apple, Facebook, Game Center, Google                     | none                        |
| Web      | Every provider in popup mode                             | `auth/popup-closed-by-user` |

The search finds the checks for the old error codes. Change only a check that handles an error of this plugin:

```bash
grep -rnE "auth/web-context-canceled|auth/popup-closed-by-user|auth/user-cancelled" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
+ import { ErrorCode } from '@capacitor-firebase/authentication';

  try {
    await FirebaseAuthentication.signInWithGithub();
  } catch (error) {
-   if (error.code === 'auth/web-context-canceled' || error.code === 'auth/popup-closed-by-user') {
+   if (error.code === ErrorCode.SignInCanceled) {
      // The user canceled the sign-in flow.
    }
  }
```

Check code that compares the error code or the error message of a canceled flow.

The following changes belong to it:

- On Android and iOS, the `phoneVerificationFailed` listener reports a closed reCAPTCHA page with the new code and message. Before, the code was `auth/web-context-canceled` on Android and `auth/popup-closed-by-user` on iOS.
- On Android, `getPendingAuthResult` rejects with the new code and message if the pending flow was canceled.
- On Web, the error of a canceled flow is no longer a `FirebaseError`.
- On iOS, a Facebook sign-in that returns no token is no longer reported as canceled. It rejects with the message `Facebook did not return a token.`
- On Android, a Google consent screen that could not be opened is no longer reported as canceled. It rejects with the message `The consent screen could not be opened.`
- On Android and Web, a flow that the user cancels on the page of the provider rejects with the new code and message as well. Before, the code was `auth/user-cancelled`.

### Google and Facebook SDK with Swift Package Manager

On iOS with Swift Package Manager, the GoogleSignIn and Facebook SDKs are no longer included by default. Before, both were included unless you listed other package traits. Android has always worked this way.

The search finds the calls that need a trait. `signInWithGoogle` and `linkWithGoogle` need the `Google` trait. `signInWithFacebook` and `linkWithFacebook` need the `Facebook` trait:

```bash
grep -rnE "signInWithGoogle|linkWithGoogle|signInWithFacebook|linkWithFacebook" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If your app uses one of these methods, enable the package trait of the provider in your `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "swiftToolsVersion": "6.1",
        "packageTraits": {
          "@capacitor-firebase/authentication": ["Google", "Facebook"]
        }
      }
    }
  }
}
```

The example includes both SDKs. List only the traits that you need. Package traits require the `swiftToolsVersion` from the example. The change needs `npx cap sync`, which the skill runs at the end.

Without the trait, the method rejects with an error that says the SDK is not included in this build. If your `AppDelegate.swift` imports the Facebook SDK, as described in the setup guide, the build fails instead until you enable the `Facebook` trait.

The `Lite` package trait was removed, because no SDK is included by default. Remove `Lite` from your configuration, otherwise the build fails:

```bash
grep -nE "[\"']Lite[\"']" capacitor.config.*
```

```diff
- "@capacitor-firebase/authentication": ["Lite"]
```

If no trait is left for the plugin, remove the whole line of the plugin from `packageTraits`.

### Facebook URL handler on iOS

This affects apps that use Facebook sign-in on iOS. A Capacitor 9 app is a SwiftUI app and receives its URLs in `App.swift`. Move the call that passes the URL to the Facebook SDK from your `AppDelegate.swift` or `SceneDelegate.swift` into the `onOpenURL` modifier in your `App.swift`, as described in [Set up authentication using Facebook Sign-In](https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-facebook.md).

```bash
grep -rnE "ApplicationDelegate\.shared\.application|import FBSDKCoreKit" ios/App/App
```

Keep the call with `didFinishLaunchingWithOptions` in `ios/App/App/AppDelegate.swift`. Remove the call with `open: url` from `AppDelegate.swift` or `SceneDelegate.swift`:

```diff
 func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
-    if ApplicationDelegate.shared.application(
-       app,
-       open: url,
-       sourceApplication: options[UIApplication.OpenURLOptionsKey.sourceApplication] as? String,
-       annotation: options[UIApplication.OpenURLOptionsKey.annotation]
-    ) {
-       return true
-    } else {
        return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
-    }
 }
```

Then add the import and the call to `ios/App/App/App.swift`:

```diff
+import FBSDKCoreKit

 .onOpenURL { url in
+    if ApplicationDelegate.shared.application(
+       UIApplication.shared,
+       open: url,
+       sourceApplication: nil,
+       annotation: nil
+    ) {
+       return
+    }
     SceneDelegateProxy.shared.handle(openURL: url)
 }
```

### Android Gradle variables

The plugin no longer reads these variables. See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

- `firebaseAuthVersion` (`com.google.firebase:firebase-auth`)
- `playServicesAuthVersion` (`com.google.android.gms:play-services-auth`)
- `playServicesGamesV2Version` (`com.google.android.gms:play-services-games-v2`)
- `facebookLoginVersion` (`com.facebook.android:facebook-login`)
- `librariesIdentityGoogleidVersion` (`com.google.android.libraries.identity.googleid:googleid`)

## `@capacitor-firebase/crashlytics`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

The run script for the dSYM upload is different with Swift Package Manager. Replace the script and its input files in your Xcode project, see [dSYM Upload](https://github.com/capawesome-team/capacitor-firebase/tree/main/packages/crashlytics#dsym-upload).

The run script is a build phase in `ios/App/App.xcodeproj/project.pbxproj`. The script is the value of `shellScript` and the input files are the entries of `inputPaths` of that build phase:

```bash
grep -n "Crashlytics/run" ios/App/App.xcodeproj/project.pbxproj
```

A hit with `SourcePackages/checkouts/firebase-ios-sdk/Crashlytics/run` is already the new script. Then check only the input files. A hit with `${PODS_ROOT}/FirebaseCrashlytics/run` is the old script. Replace the script and keep the escaping of the file:

```diff
- "${PODS_ROOT}/FirebaseCrashlytics/run"
+ "${BUILD_DIR%/Build/*}/SourcePackages/checkouts/firebase-ios-sdk/Crashlytics/run"
```

Replace the input files of the same build phase. In `project.pbxproj` they are the entries of the `inputPaths` list of that phase. Each entry is in double quotes and ends with a comma. Keep this form:

```diff
 inputPaths = (
-	"${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${TARGET_NAME}",
-	"$(SRCROOT)/$(BUILT_PRODUCTS_DIR)/$(INFOPLIST_PATH)",
+	"${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}",
+	"${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${PRODUCT_NAME}",
+	"${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Info.plist",
+	"$(TARGET_BUILD_DIR)/$(UNLOCALIZED_RESOURCES_FOLDER_PATH)/GoogleService-Info.plist",
+	"$(TARGET_BUILD_DIR)/$(EXECUTABLE_PATH)",
 );
```

If the build settings of the project have `ENABLE_USER_SCRIPT_SANDBOXING=YES` and `ENABLE_DEBUG_DYLIB=YES`, also add the input file `${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${PRODUCT_NAME}.debug.dylib`.

No hit means that the project has no run script for the dSYM upload. This can be the case after the iOS project was created again for Swift Package Manager. Then tell the user to add the run script as the linked section describes.

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/crashlytics` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/crashlytics": {
-     "symlink": true
-   }
  }
```

### Peer Dependencies

The plugin now has the `firebase` peer dependency in version `^13.4.0`, because `recordException(...)` and `log(...)` are now available on the Web. Install the `firebase` package next to the plugin. Without it, the build of your app fails. If your app only runs on Android and iOS, you can [tell your bundler to skip the package](https://github.com/capawesome-team/capacitor-firebase/blob/main/docs/firebase-js-sdk.md#apps-that-only-run-on-android-and-ios) instead. This version of `firebase` needs Node.js 24.12 or later.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If `package.json` does not list `firebase`, also run `npm install firebase@13`, unless the app only runs on Android and iOS and the user picks the bundler option of the link above. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### Heap dump uploads on Android

This affects apps that run on Android 17 or newer and have not turned automatic data collection off.

The plugin now uses version `21.1.1` of the `firebase-crashlytics` library. From version `21.1.0` on, the Crashlytics SDK can upload a heap dump after your app ran out of memory or was ended by the memory limiter. It only does this if the settings that the SDK fetches from the Crashlytics server turn heap dump collection on. A heap dump is a copy of the memory of your app and can contain user data. The SDK does not upload it on a metered network, and not while data collection is turned off with `setEnabled(...)`.

See the [release notes](https://firebase.google.com/support/release-notes/android) for the changes of the SDK. To stay on a version without heap dump uploads, set version `21.0.1` of `com.google.firebase:firebase-crashlytics` in `android/app/build.gradle` with a constraint, as "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md` shows. That version does not have the crash fixes of version `21.1.1`.

Nothing to change by default. Tell the user about this entry and ask whether the app must stay on version `21.0.1`.

### Values of custom keys

On Android and iOS, `setCustomKey` now checks the `value` in the same way:

- A `value` that is missing or `null` is rejected with `value must be provided.`
- A `value` that does not match the `type` is rejected with `value is invalid.`

Before, some of these calls resolved and the value was not stored.

```typescript
await FirebaseCrashlytics.setCustomKey({ key: 'count', type: 'int', value: 'ten' });
// Before: resolves on iOS, but the value is not stored
// Now: rejects with "value is invalid."

await FirebaseCrashlytics.setCustomKey({ key: 'count', type: 'string', value: 10 });
// Before: resolves, but the value is not stored
// Now: rejects with "value is invalid."
```

On iOS, the check is now as strict as on Android. These values were stored before and are now rejected with `value is invalid.`:

- a boolean for the `type` `long`, `int`, `float` or `double`
- the numbers `0` and `1` for the `type` `boolean`
- a whole number outside the 32 bit range for the `type` `int`

On Android, a `value` of `null` is now always rejected with `value must be provided.`, as on iOS.

The search finds the calls. Check that the `value` of each call always matches its `type` and is never `null`:

```bash
grep -rnE "setCustomKey\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `recordException` and `log` on the Web

On the Web, `recordException(...)` and `log(...)` no longer reject with `Not implemented on web.`. They now send data to Firebase Crashlytics. With the first call, Firebase also starts to report uncaught errors and unhandled promise rejections of your app on its own. See [Web](https://github.com/capawesome-team/capacitor-firebase/tree/main/packages/crashlytics#web) for the setup. If your app does not initialize Firebase on the Web, the two methods still reject, but now with the Firebase error code `app/no-app`.

```bash
grep -rnE "FirebaseCrashlytics\.(recordException|log)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Ask the user whether the app may report on the Web. If your app must not report on the Web, do not call the two methods there:

```typescript
import { Capacitor } from '@capacitor/core';
import { FirebaseCrashlytics } from '@capacitor-firebase/crashlytics';

const log = async (message: string) => {
  if (Capacitor.getPlatform() === 'web') {
    return;
  }
  await FirebaseCrashlytics.log({ message });
};
```

### Android Gradle variables

The plugin no longer reads `firebaseCrashlyticsVersion` (`com.google.firebase:firebase-crashlytics`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/firestore`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/firestore` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/firestore": {
-     "symlink": true
-   }
  }
```

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

If your app imports from `firebase/firestore` and the type check fails with `Cannot find namespace 'Temporal'`, set `skipLibCheck` to `true` in your `tsconfig.json`. With TypeScript 6.0 or later, you can add `esnext.temporal` to `lib` instead.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### Null values on Android

On Android, a field with the value `null` is now part of the data when a document is read. Before, such a field was missing. iOS and Web have always returned it. This applies to `getDocument`, `getCollection`, `getCollectionGroup` and the snapshot listeners, and also to fields in nested maps.

```typescript
// Document in Firestore: { name: 'Alice', nickname: null }
const { snapshot } = await FirebaseFirestore.getDocument({ reference: 'users/1' });
// Before on Android: { name: 'Alice' }
// Now on all platforms: { name: 'Alice', nickname: null }
```

The same applies to a server timestamp that the server has not confirmed yet. A snapshot listener event for such a pending write now contains the field with the value `null`. Before, the field was missing in that event.

The search finds the reads. Check code that treats a missing field and a `null` field differently, for example `data.nickname === undefined`, `'nickname' in data` or `{ ...defaults, ...data }`:

```bash
grep -rnE "FirebaseFirestore\.(getDocument|getCollection|getCollectionGroup|addDocumentSnapshotListener|addCollectionSnapshotListener|addCollectionGroupSnapshotListener)[<(]" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Whole numbers on iOS

On iOS, a whole number such as `5` is now stored as an integer. Before, it was stored as a double. Android and Web have always stored an integer. The same applies to the values of filters and to the items of `arrayUnion` and `arrayRemove`.

Documents that were written on iOS before this version keep their doubles until they are written again. Firestore treats an integer and a double of the same value as equal in most places, but not in all:

- `==`, `!=`, `<`, `<=`, `>`, `>=`, `not-in`, `orderBy`, `arrayUnion` and `arrayRemove` treat `5` and `5.0` as the same value.
- `in`, `array-contains` and `array-contains-any` only return documents whose stored number type equals the type of the filter value. After the update, such a query no longer returns documents that hold the number as a double. Before the update, the same query on iOS did not return documents that were written on Android or Web.

If your app uses one of these three operators on a number field, write the affected documents again with this version, so that the field holds an integer.

Security rules that check the number type are affected as well: `is int` is now true and `is float` is now false for a whole number that is written on iOS.

The search finds the three operators in the web code. Tell the user about each hit on a number field. Do not rewrite documents without the user:

```bash
grep -rnE "['\"](in|array-contains|array-contains-any)['\"]" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `FieldValue.increment` on Android

This affects apps that call `FieldValue.increment(...)` with a whole number on Android.

```bash
grep -rnE "FieldValue\.increment\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

On Android, the operand is now sent as an integer if it is a whole number, as on iOS and Web. Before, it was always sent as a double, and Firestore turns an integer field into a double when it is incremented with a double. So `FieldValue.increment(1)` stored `6.0` on a field with the value `5`, and `1.0` on a field that did not exist yet. Now it stores `6` and `1`.

A field that was incremented on Android before this version holds a double, and it stays a double when it is incremented again, also with this version. To make it an integer again, set the field to a whole number once. The notes of [Whole numbers on iOS](#whole-numbers-on-ios) apply to these fields in the same way: the `in`, `array-contains` and `array-contains-any` operators and security rules such as `is int` tell an integer from a double.

### Cache size of `enablePersistence`

This affects apps that pass `cacheSizeBytes` to `enablePersistence(...)`.

```bash
grep -rnE "cacheSizeBytes" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

On Android, a value under 2 GiB was ignored and the default cache size of 100 MB was used. The value is now applied, as on iOS and Web. If your app passes less than 100 MB, the cache on Android is now limited to that size.

On all platforms, a value under `1048576` (1 MB) is now rejected with the message `cacheSizeBytes must be -1 or at least 1048576.`, unless it is `-1` (no limit). The Firebase SDKs do not accept such a value. Before, Android ignored it, the app crashed on iOS and Web accepted it.

### Query limits above `2147483647`

This affects apps that pass a `limit` above `2147483647` to a query, for example `Number.MAX_SAFE_INTEGER` to get all documents.

```bash
grep -rnE "['\"](limit|limitToLast)['\"]" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Firestore accepts no limit above `2147483647`. On Android and Web, the plugin now treats a larger value as `2147483647`, as on iOS. Before, the result differed:

- On Android, the value was cut to its lower 32 bits. So `4294967297` returned one document, and `Number.MAX_SAFE_INTEGER` was rejected.
- On Web, the server refused the query. `getCollection` then waited for 10 seconds and returned only the documents from the cache.

```typescript
await FirebaseFirestore.getCollection({
  reference: 'users',
  queryConstraints: [{ type: 'limit', limit: Number.MAX_SAFE_INTEGER }],
});
// Before on Android: rejects with "Invalid Query. Query limit (-1) is invalid. Limit must be positive."
// Now on all platforms: returns all documents
```

On Android, a `limit` below `-2147483648` was cut in the same way and could return documents. It is now rejected like every other negative limit.

The search finds the query constraints with a limit. It also finds other `'limit'` strings, such as a URL parameter. Skip a hit that is no query constraint. The `limit` value can be on a line below the hit, so read the whole object. Tell the user about each hit whose value is, or can be, above `2147483647` or below `-2147483648`. Do not change such a value without the user.

### Query limits with a fraction

This affects apps that pass a `limit` with a fraction to a query, for example `2.5`.

Firestore accepts only a whole number as a limit. A value with a fraction is now rejected on all platforms with the message `limit is invalid.`. Before, the result differed:

- On Android, the fraction was cut off. So `2.5` returned two documents.
- On iOS, the query was rejected with the message `limit must be provided.`.
- On Web, the server refused a query with `2.5`. `getCollection` then waited for 10 seconds and returned only the documents from the cache.

On iOS, a `limit` that is no number at all, for example a string, is now rejected with `limit is invalid.` as well. Before, the message was `limit must be provided.`.

Use the hits of the search in [Query limits above `2147483647`](#query-limits-above-2147483647). A `limit` that is a whole number in the code needs no change. If the `limit` value of a hit is computed and can have a fraction, for example the result of a division, wrap it in `Math.floor(...)`. This gives the result that Android gave before:

```diff
- { type: 'limit', limit: pageSize / 2 }
+ { type: 'limit', limit: Math.floor(pageSize / 2) }
```

A `limit` of `Infinity` is no whole number and is rejected on all platforms as well. Tell the user about such a hit.

### Android Gradle variables

The plugin no longer reads `firebaseFirestoreVersion` (`com.google.firebase:firebase-firestore`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/functions`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/functions` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/functions": {
-     "symlink": true
-   }
  }
```

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### Emulator over HTTP on iOS

On iOS, the Firebase SDK no longer sends Auth, App Check and FCM tokens over HTTP to an emulator host other than `localhost`. If such a token exists, for example because a user is signed in, the call now rejects with an `unauthenticated` error. This affects a real device that connects to the emulator on your computer. The simulator is not affected. Use the simulator or connect to the emulator over HTTPS.

This entry only matters if the app connects to the emulator:

```bash
grep -rnE "FirebaseFunctions\.useEmulator\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Null values on Android

On Android, a `null` in the result of a function is now returned. Before, it was missing: a function that returns `null` gave a result without `data`, and a key with the value `null` was missing in an object. iOS and Web have always returned it. This applies to `callByName` and `callByUrl`, and also to objects nested in objects or arrays. A `null` item in an array was already returned.

```typescript
// The function returns { name: 'Alice', nickname: null }
const { data } = await FirebaseFunctions.callByName({ name: 'getUser' });
// Before on Android: { name: 'Alice' }
// Now on all platforms: { name: 'Alice', nickname: null }
```

The search finds the calls. Check code that treats a missing value and a `null` value differently, for example `data.nickname === undefined`, a default value such as `const { data = [] } = result` or `{ ...defaults, ...data }`:

```bash
grep -rnE "FirebaseFunctions\.(callByName|callByUrl)[<(]" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Android Gradle variables

The plugin no longer reads `firebaseFunctionsVersion` (`com.google.firebase:firebase-functions`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/messaging`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/messaging` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/messaging": {
-     "symlink": true
-   }
  }
```

### Android Dependencies

The plugin now uses version `26.0.3` of the `firebase-messaging` library. From version `26.0.2` on, the Firebase SDK sends topic requests directly to the FCM Registration API. If the API key of your Android app has API restrictions, make sure that the FCM Registration API and the Firebase Installations API are on its allowlist.

The API key is managed in the Google Cloud console. Tell the user about this entry if the app uses topics:

```bash
grep -rnE "subscribeToTopic|unsubscribeFromTopic" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### Token and topic calls on Android

On Android, `deleteToken`, `subscribeToTopic` and `unsubscribeFromTopic` now wait for the Firebase SDK, as on iOS. They resolve when the operation is done and reject when it fails.

Before, these calls resolved at once, also when the operation failed later.

```typescript
await FirebaseMessaging.subscribeToTopic({ topic: 'invalid topic!' });
// Before: resolves on Android
// Now: rejects with the error of the Firebase SDK
```

Things to know about `subscribeToTopic` and `unsubscribeFromTopic`:

- Without a network connection, or while the server cannot be reached, the call waits and the Firebase SDK tries again later. Do not let the start of your app wait for these calls.
- On a device without Google Play services, the Firebase SDK never finishes the operation, so the call neither resolves nor rejects. Call `isAvailable` first.
- If your app sets the version of `firebase-messaging` itself, use `26.0.2` or later. With an older version, a topic call can stay open for good, for example when the server refuses it or when it starts without a network.

The search finds the calls. Check that each call handles a rejection and that the start of the app does not wait for a topic call:

```bash
grep -rnE "FirebaseMessaging\.(deleteToken|subscribeToTopic|unsubscribeFromTopic)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Silent push notifications on iOS

This affects apps that receive silent push notifications on iOS. The plugin now receives them through a function that your app delegate calls, so that a notification that arrives before the plugin is loaded is not lost. The plugin no longer listens for the `didReceiveRemoteNotification` notification. Replace it in `ios/App/App/AppDelegate.swift`:

```bash
grep -n "didReceiveRemoteNotification" ios/App/App/AppDelegate.swift
```

```diff
+ import FirebaseMessagingPlugin

func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
-  NotificationCenter.default.post(name: Notification.Name.init("didReceiveRemoteNotification"), object: completionHandler, userInfo: userInfo)
+  FirebaseMessagingPlugin.handleRemoteNotificationReceived(userInfo, completionHandler: completionHandler)
}
```

The search also finds the line with `func application` of the function. Only the line with `NotificationCenter.default.post` is the old code. Add the import only if the file does not have it yet. No hit means that the app delegate does not pass silent push notifications to the plugin, and there is nothing to replace.

The plugin now calls `completionHandler` for you. It does so when your app calls `completeNotification(...)`, and at the latest 25 seconds after the notification was received. If your app calls it itself, pass `nil` instead.

Without this change, the `notificationReceived` listener is no longer called for silent push notifications on iOS.

### Android Gradle variables

The plugin no longer reads `firebaseMessagingVersion` (`com.google.firebase:firebase-messaging`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/performance`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/performance` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/performance": {
-     "symlink": true
-   }
  }
```

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### Invalid trace names

On Android and iOS, `startTrace` now rejects a trace name that is empty, longer than 100 characters or starts with an underscore. Whitespace at both ends does not count. The error message is `traceName is invalid.`

Before, `startTrace` resolved for such a name and no trace was recorded.

```typescript
await FirebasePerformance.startTrace({ traceName: '_my_trace' });
// Before: resolves, but no trace is recorded
// Now: rejects with "traceName is invalid."
```

Two more things change on Android:

- Later calls for such a trace, for example `putAttribute` or `stopTrace`, resolved as well. They now reject with `No trace was found with the provided traceName.`, as on iOS.
- The names that the Android SDK uses for its own traces, for example names that start with `_st_`, were started and recorded before. They are now rejected like every other name with a leading underscore.

The search finds the calls. Check the trace name of each call:

```bash
grep -rnE "FirebasePerformance\.startTrace\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Result of `getAttributes`

On Android and iOS, `getAttributes` no longer returns the attributes under the old key `result`. All platforms return them under `attributes`, as documented.

```bash
grep -rnE "FirebasePerformance\.getAttributes\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
  const result = await FirebasePerformance.getAttributes({ traceName: 'my_trace' });
- const attributes = result.result;
+ const attributes = result.attributes;
```

Replace `result.result` with `result.attributes`.

### Null values on Android

On Android, `getAttribute` now returns `value: null` for an attribute that is not set. Before, `value` was missing in the result. iOS and Web have always returned `null`.

```typescript
const result = await FirebasePerformance.getAttribute({ traceName: 'my_trace', attribute: 'never_set' });
// Before on Android: {}
// Now on all platforms: { value: null }
```

The search finds the calls. Check code that treats a missing value and a `null` value differently, for example `result.value === undefined`, `'value' in result` or a default value such as `const { value = 'none' } = result`:

```bash
grep -rnE "FirebasePerformance\.getAttribute\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Large `incrementBy` values on Android

This affects apps that call `incrementMetric` on Android with a whole number above `2147483647` or below `-2147483648` as `incrementBy`.

```bash
grep -rnE "FirebasePerformance\.incrementMetric\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

On Android, the metric now changes by that number, as on iOS and Web. Before, such a number was ignored and the metric grew by `1`.

```typescript
await FirebasePerformance.incrementMetric({
  traceName: 'my_trace',
  metricName: 'bytes',
  incrementBy: 3000000000,
});
// Before on Android: the metric grows by 1
// Now on all platforms: the metric grows by 3000000000
```

The search finds the calls. Read the options of each call, because `incrementBy` can be on a line below the hit. The code needs no change. Tell the user about each call whose `incrementBy` can be above `2147483647` or below `-2147483648`, for example a number of bytes. On Android, the values of that metric change with this version.

### Android Gradle variables

The plugin no longer reads `firebasePerfVersion` (`com.google.firebase:firebase-perf`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/remote-config`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/remote-config` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/remote-config": {
-     "symlink": true
-   }
  }
```

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### `source` property

The `source` property of `GetBooleanResult`, `GetNumberResult`, `GetStringResult` and `GetAllResultValue` is no longer optional. The plugin returns it on every platform, so only the types change. If your code creates one of these objects itself, for example in a test mock, add the `source` property.

The search finds the code that names one of these types. The type check of the app also shows each object without `source`:

```bash
grep -rnE "GetBooleanResult|GetNumberResult|GetStringResult|GetAllResultValue" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `setMinimumFetchInterval` method

The deprecated `setMinimumFetchInterval(...)` method and its `SetMinimumFetchIntervalOptions` interface have been removed. The method only worked on the Web. Replace `setMinimumFetchInterval({ minimumFetchIntervalInSeconds })` with `setSettings({ minimumFetchIntervalInSeconds })`, which works on Android, iOS and Web. A setting that a `setSettings(...)` call leaves out goes back to its default, so pass `fetchTimeoutInSeconds` in the same call if your app sets it.

```bash
grep -rnE "setMinimumFetchInterval|SetMinimumFetchIntervalOptions" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- await FirebaseRemoteConfig.setMinimumFetchInterval({ minimumFetchIntervalInSeconds: 3600 });
+ await FirebaseRemoteConfig.setSettings({ minimumFetchIntervalInSeconds: 3600 });
```

### `setSettings` on the Web

On the Web, `setSettings(...)` now sets a setting that the call leaves out to its default value, as on Android and iOS. The defaults are 60 seconds for `fetchTimeoutInSeconds` and 43200 seconds for `minimumFetchIntervalInSeconds`.

Before, the Web kept the value of an earlier call. If your app sets the two settings in separate calls, pass both in one call.

```bash
grep -rnE "FirebaseRemoteConfig\.setSettings\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- await FirebaseRemoteConfig.setSettings({ fetchTimeoutInSeconds: 30 });
- await FirebaseRemoteConfig.setSettings({ minimumFetchIntervalInSeconds: 3600 });
+ await FirebaseRemoteConfig.setSettings({ fetchTimeoutInSeconds: 30, minimumFetchIntervalInSeconds: 3600 });
```

### `fetchConfig` on Android and iOS

On Android and iOS, `fetchConfig(...)` now uses the minimum fetch interval of `setSettings(...)` if the call does not set `minimumFetchIntervalInSeconds`, as on the Web.

Before, such a call always used 43200 seconds (12 hours) on Android and iOS, also if `setSettings(...)` had set another interval. If your app relies on that, pass `minimumFetchIntervalInSeconds: 43200` to `fetchConfig(...)`.

On Android, `setSettings(...)` keeps its values across app starts. So `fetchConfig(...)` also uses an interval that your app has set in an earlier app start.

The search finds the calls. A `fetchConfig(...)` call without `minimumFetchIntervalInSeconds` is affected if the app also calls `setSettings(...)` with an interval:

```bash
grep -rnE "FirebaseRemoteConfig\.(fetchConfig|setSettings)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Android Gradle variables

The plugin no longer reads `firebaseConfigVersion` (`com.google.firebase:firebase-config`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-firebase/storage`

**Version:** `9` (Capacitor 8: `8`)

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `symlink` package option

Remove the `symlink` option for `@capacitor-firebase/storage` from `experimental.ios.spm.packageOptions` in your Capacitor configuration. The plugin does not need it, and with the Capacitor CLI 9.0.0 the option stops the iOS build.

```bash
grep -n -B1 "symlink" capacitor.config.*
```

```diff
  "packageOptions": {
-   "@capacitor-firebase/storage": {
-     "symlink": true
-   }
  }
```

### Peer Dependencies

The `firebase` peer dependency has been updated to version `^13.4.0`. This version of `firebase` needs Node.js 24.12 or later. See the [release notes](https://firebase.google.com/support/release-notes/js) for the changes of the SDK.

```bash
grep -n '"firebase"' package.json
node --version
```

If `package.json` lists `firebase` in a version below 13, run `npm install firebase@13`. If Node.js is older than 24.12, tell the user.

### iOS Dependencies

The Firebase iOS SDK has been updated to version `13.3.0`. See the [release notes](https://firebase.google.com/support/release-notes/ios) for the changes of the SDK. Another Swift package of the app that uses the Firebase iOS SDK must allow version `13.3.0` or later.

### Paths of listed files on Android

On Android, `listFiles` now returns the `path` of each file without a leading slash. iOS and Web have always returned it without one.

```typescript
const result = await FirebaseStorage.listFiles({ path: 'images' });
// Before on Android: { items: [{ path: '/images/mountains.png', ... }], ... }
// Now on all platforms: { items: [{ path: 'images/mountains.png', ... }], ... }
```

The search finds the calls. Check code that removes the leading slash itself or compares the `path` with a text that starts with a slash:

```bash
grep -rnE "FirebaseStorage\.listFiles\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Emulator over HTTP on iOS

On iOS, the Firebase SDK no longer sends Auth and App Check tokens over HTTP to an emulator host other than `localhost`. If such a token exists, for example because a user is signed in, the call now rejects with an `unauthenticated` error. This affects a real device that connects to the emulator on your computer. The simulator is not affected. Use the simulator or connect to the emulator over HTTPS.

This entry only matters if the app connects to the emulator:

```bash
grep -rnE "FirebaseStorage\.useEmulator\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Generation numbers on iOS

On iOS, `getMetadata` now returns `generation` and `metadataGeneration` as strings. Before, both were numbers. Android and Web have always returned strings.

```typescript
const result = await FirebaseStorage.getMetadata({ path: 'images/mountains.png' });
// Before on iOS: { generation: 1700000000000000, metadataGeneration: 1, ... }
// Now on all platforms: { generation: '1700000000000000', metadataGeneration: '1', ... }
```

The search finds the calls and the reads. Check code that compares these values with a number or calculates with them, for example `result.metadataGeneration === 1`:

```bash
grep -rnE "FirebaseStorage\.getMetadata\(|metadataGeneration|\.generation" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Android Gradle variables

The plugin no longer reads `firebaseStorageVersion` (`com.google.firebase:firebase-storage`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## Plugins without a breaking change of their own

None. Each of the eleven Capacitor Firebase plugins has a block above.
