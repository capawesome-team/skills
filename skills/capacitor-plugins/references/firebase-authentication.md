# Firebase Authentication

Unofficial Capacitor plugin for Firebase Authentication. Supports many sign-in providers with native SDKs.

**Package:** `@capacitor-firebase/authentication`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/authentication.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/authentication@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/authentication@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-auth`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). The same holds for `com.google.android.gms:play-services-auth`, `com.google.android.gms:play-services-games-v2`, `com.google.android.libraries.identity.googleid:googleid` and `com.facebook.android:facebook-login`. With version 8, set `firebaseAuthVersion` in `android/variables.gradle` (default: `24.0.1`).

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

#### URL opens

**Version 9.** There is no step. The plugin handles URL opens itself. Never add `Auth.auth().canHandle` to `ios/App/App/App.swift`, `ios/App/App/AppDelegate.swift` or `ios/App/App/SceneDelegate.swift`.

An app that comes from version 8 can still have this check. Search for it after the update to version 9:

```bash
grep -rn "Auth.auth().canHandle" ios/App/App
```

Delete the check in every file that the command prints. In `AppDelegate.swift` and `SceneDelegate.swift`, the check is the `if` block or the `for` block that the two diffs for version 8 below add. Remove that block and leave the other lines of the method as they are. Remove the line `import FirebaseAuth` too, unless other code of the file uses it.

Never move the check into the `.onOpenURL` closure of `ios/App/App/App.swift`. The `capacitor-app-upgrades` skill moves URL code of the app into that closure. This check is the exception. If it is already there, delete it there too and keep the call of `SceneDelegateProxy.shared.handle(openURL:)`.

Skip the rest of this section in a Capacitor 9 project.

**Version 8 or older.** The file that gets a URL open depends on the lifecycle of the app. Check it:

```bash
grep -c "UIApplicationSceneManifest" ios/App/App/Info.plist
```

**App delegate lifecycle (count `0`).** Verify that `ios/App/App/AppDelegate.swift` contains this method. Add it if it is missing:

```swift
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
  return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
}
```

If `@capacitor-firebase/messaging` is also installed, change the method in `ios/App/App/AppDelegate.swift`:

```diff
+import FirebaseAuth

 func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
+    if Auth.auth().canHandle(url) {
+        return true
+    }
     return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
 }
```

**UIScene lifecycle (count above `0`).** This is the template since Capacitor 8.5. Here iOS does not call `application(_:open:options:)` on the `AppDelegate`. It delivers a URL open to `scene(_:openURLContexts:)` in `ios/App/App/SceneDelegate.swift`. See https://capacitorjs.com/docs/updating/8-5.

Verify that `ios/App/App/SceneDelegate.swift` contains this method. Add it if it is missing:

```swift
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    SceneDelegateProxy.shared.scene(scene, openURLContexts: URLContexts)
}
```

If `@capacitor-firebase/messaging` is also installed, change the method in `ios/App/App/SceneDelegate.swift`:

```diff
+import FirebaseAuth

 func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
+    for context in URLContexts where Auth.auth().canHandle(context.url) {
+        return
+    }
     SceneDelegateProxy.shared.scene(scene, openURLContexts: URLContexts)
 }
```

#### Swift Package Manager

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/authentication` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/authentication`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

#### Google and Facebook SDK (package traits)

The GoogleSignIn SDK and the Facebook SDK are linked through the package traits `Google` and `Facebook`. The default differs between the versions.

**Version 9.** No SDK is included by default. If the app uses `signInWithGoogle`, `linkWithGoogle`, `signInWithFacebook` or `linkWithFacebook`, enable the trait of that provider in `capacitor.config.json` (or `capacitor.config.ts`). The example includes both SDKs. List only the traits that the app needs:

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

Package traits need the `swiftToolsVersion` of the example. Without the trait, a sign-in method of that provider rejects with an error that says the SDK is not included in this build. If `ios/App/App/AppDelegate.swift` imports `FBSDKCoreKit`, the build fails until the `Facebook` trait is enabled. The `Lite` trait no longer exists. Remove `Lite` from `packageTraits`, otherwise the build fails.

**Version 8 with SPM.** Both SDKs are included by default. To leave out an SDK that the app does not use, list only the traits to keep in the same way. `["Google"]` keeps GoogleSignIn and leaves out Facebook. `["Lite"]` leaves out both. Package traits need Capacitor CLI 8.3.0 or newer and Xcode 16.3 or newer in a Capacitor 8 project.

### Capacitor Config

In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "FirebaseAuthentication": {
      "skipNativeAuth": false,
      "providers": ["apple.com", "google.com"]
    }
  }
}
```

- `authDomain` (string): Custom auth domain. The value is the host name without a scheme, for example `auth.example.com`. It must be an authorized domain of the Firebase project and be set up as a custom auth domain. Android/iOS only. Version 9 applies it: the sign-in pages of the web based providers (for example GitHub, Microsoft, Twitter, Yahoo and OpenID Connect) open on that domain. Version 8 ignores the option on Android and iOS and uses the default domain of the Firebase project.
- `skipNativeAuth` (boolean, default `false`): Skip the native authentication. Only needed to use the Firebase JavaScript SDK. Only works with `signInWithApple` (iOS only), `signInWithFacebook`, `signInWithGoogle`, `signInWithPhoneNumber` and `signInWithPlayGames` (Android only). The methods `createUserWithEmailAndPassword`, `signInAnonymously`, `signInWithCustomToken`, `signInWithEmailAndPassword` and `signInWithEmailLink` reject if this option is on. Android/iOS only.
- `providers` (string[], default `[]`): The providers the plugin loads. Android/iOS only. Possible values: `"apple.com"`, `"facebook.com"`, `"gc.apple.com"`, `"github.com"`, `"google.com"`, `"microsoft.com"`, `"playgames.google.com"`, `"twitter.com"`, `"yahoo.com"`, `"phone"`.
- `useAppCheckForGoogleSignIn` (boolean, default `false`): Send an App Check token with Google Sign-In requests. Only needed if App Check enforcement is on for **Google Identity for iOS** in the Firebase console. The setup page of Google below has the steps. iOS only. Needs version 8.7.0 or newer.

### Sign-in providers

Each sign-in method has its own setup steps. Read the setup page of every method the app uses and apply it. Add the provider ID to the `providers` array where the page says so.

The pages below describe version 9. In a Capacitor 8 project, read the page of version 8 instead: replace `blob/main` in the URL with `blob/@capacitor-firebase/authentication@8.7.0`.

| Method | Provider ID | Setup page |
| ------ | ----------- | ---------- |
| Apple | `apple.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-apple.md |
| Facebook | `facebook.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-facebook.md |
| Game Center (iOS) | `gc.apple.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-game-center.md |
| GitHub | `github.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-github.md |
| Google | `google.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-google.md |
| Microsoft | `microsoft.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-microsoft.md |
| OpenID Connect | | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-oidc.md |
| Play Games (Android) | `playgames.google.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-play-games.md |
| Twitter | `twitter.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-twitter.md |
| Yahoo | `yahoo.com` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-yahoo.md |
| Anonymous | | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-anonymous.md |
| Email link | | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-email-link.md |
| Phone number | `phone` | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-phone.md |
| Custom token | | https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/setup-custom-token.md |

With version 9 on iOS, the Facebook page needs the `Facebook` package trait and puts the URL handler of the Facebook SDK into the `.onOpenURL` modifier in `ios/App/App/App.swift`. The page of version 8 puts it into `ios/App/App/AppDelegate.swift`.

With version 9 on iOS, the plugin limits the Facebook SDK to version 18.0.x. Versions 18.1.0 to 19.0.1 can stop an app from starting after an App Store update. If the app or another package needs a newer version of the Facebook SDK, Swift Package Manager cannot resolve the packages. Tell the user then. Do not change the version rule of the plugin. On Android, version 9 uses `facebook-login` 18.3.0.

With version 9 on Android, the Play Games page needs the `rgcfaIncludePlayGames` variable in `android/variables.gradle`, the `game_services_project_id` string in `android/app/src/main/res/values/strings.xml` and a `meta-data` entry in `android/app/src/main/AndroidManifest.xml`. The page of version 8 only needs the `rgcfaIncludeGoogle` variable.

#### Google Sign-In

The most common provider. Steps from its setup page:

1. Add `google.com` to the `providers` array.
2. Android: add this variable to `android/variables.gradle`, then run `npx cap update`. With version 8, also add the line `androidxCredentialsVersion = '1.3.0'` to the same block. With version 9, remove that line if the file has it:

```diff
 ext {
+    rgcfaIncludeGoogle = true
 }
```

3. Android (user): add the SHA-1 fingerprint of the app to the [Firebase console settings](https://console.firebase.google.com/project/_/settings/general/). For an app on Google Play, also add the SHA-1 of the **app signing key certificate** from the Play Console. Then download `google-services.json` again and replace `android/app/google-services.json`.
4. iOS with version 9: enable the `Google` package trait. See "Google and Facebook SDK (package traits)" above.
5. iOS with version 8 and SPM: no extra dependency step. The `Google` trait is on by default.
6. iOS with version 8 or older and CocoaPods (`ios/App/Podfile` exists): add this pod to `ios/App/Podfile` under `# Add your Pods here` (not in `def capacitor_pods`). Add the `post_install` script to the same file to disable code signing for bundles. A `Podfile` can have only one `post_install` block. If one exists, put the `installer.pods_project.targets.each` loop into it. Then run `npx cap update`.

```diff
 target 'App' do
   capacitor_pods
   # Add your Pods here
+  pod 'CapacitorFirebaseAuthentication/Google', :path => '../../node_modules/@capacitor-firebase/authentication'
 end
```

```ruby
post_install do |installer|
    installer.pods_project.targets.each do |target|
        target.build_configurations.each do |config|
            if target.respond_to?(:product_type) and target.product_type == "com.apple.product-type.bundle"
                target.build_configurations.each do |config|
                    config.build_settings['CODE_SIGNING_ALLOWED'] = 'NO'
                end
            end
        end
    end
end
```

7. iOS: add the `REVERSED_CLIENT_ID` value from `ios/App/App/GoogleService-Info.plist` as a URL scheme to `ios/App/App/Info.plist`. If `CFBundleURLTypes` already exists, add the `dict` to its array.

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>YOUR_REVERSED_CLIENT_ID</string>
    </array>
  </dict>
</array>
```

8. User: enable **Google** on the **Sign-in method** tab of the **Auth** section in the Firebase console.

## Usage

```typescript
import { FirebaseAuthentication } from '@capacitor-firebase/authentication';

const result = await FirebaseAuthentication.signInWithGoogle();

const result2 = await FirebaseAuthentication.signInWithEmailAndPassword({
  email: 'mail@example.com',
  password: '1234',
});

const { user } = await FirebaseAuthentication.getCurrentUser();
const { token } = await FirebaseAuthentication.getIdToken();
await FirebaseAuthentication.signOut();
```

## Notes

- Native auth logs the user in only on the native layer. To also log in on the web layer (e.g., for Firestore via the Firebase JS SDK), follow https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/firebase-js-sdk.md.
- Phone number sign-in uses a listener pattern: attach the `phoneCodeSent` listener, then call `signInWithPhoneNumber()`, then `confirmVerificationCode()`. On Android, also attach `phoneVerificationCompleted` (Android only). On Web, the `recaptchaVerifier` option is required.
- `signInWithGameCenter()` is iOS only. `signInWithPlayGames()` and `getPendingAuthResult()` are Android only. `getRedirectResult()` and `setPersistence()` are Web only.
- For the Firebase Emulator call `useEmulator({ host: '10.0.2.2', port: 9099 })` before any other method. `10.0.2.2` reaches the host computer from an Android emulator. In a Capacitor 9 project the app needs the `ACCESS_LOCAL_NETWORK` permission on Android 17 or newer. See "Firebase Emulator on Android" in [Firebase SDK Setup](firebase-sdk-setup.md).
- Canceled flows with version 9: if the user cancels a sign-in or link flow, the call rejects with the error code `SIGN_IN_CANCELED` (`ErrorCode.SignInCanceled`) on every platform. With version 8 the code depends on the platform and the provider: `auth/web-context-canceled`, `auth/popup-closed-by-user`, `auth/user-cancelled` or no code. `auth/user-cancelled` is the code on Android and Web when the user cancels on the page of the provider. Version 9 uses the new code in two more places. On Android and iOS, the `phoneVerificationFailed` listener reports a closed reCAPTCHA page with it. On Android, `getPendingAuthResult()` rejects with it if the pending flow was canceled. Check code that compares one of the old codes.
- Link methods with version 9: a provider link method such as `linkWithGoogle()` rejects with `No user is signed in.` before the flow opens, if no user is signed in on the native layer. `linkWithPhoneNumber()` does the same on Android and iOS and sends no code. With `skipNativeAuth` no user is signed in on the native layer. Start the phone verification with `signInWithPhoneNumber()` there.
- With version 9, a link call that starts while a sign-in is still running rejects. Wait until the sign-in has finished.
- With version 9 on Android and iOS, a call that sets a password rejects with the error code `auth/password-does-not-meet-requirements` if the password does not meet the password policy of the Firebase project. With version 8 only the Web returns this code.
- With version 9 on iOS, `sendPasswordResetEmail()` rejects with the error code `auth/too-many-requests` when the limit for password reset emails is reached, as on Android and Web. With version 8 the code on iOS was `auth/internal-error`.
- `skipNativeAuth` with version 9 on iOS: `signInWithGithub()`, `signInWithMicrosoft()`, `signInWithOpenIdConnect()`, `signInWithTwitter()`, `signInWithYahoo()` and `signInWithGameCenter()` no longer follow the option. They always sign the user in on the native layer, as the web page providers do on Android. `signInAnonymously()`, `signInWithEmailAndPassword()` and `signInWithEmailLink()` now follow the `skipNativeAuth` option of the call, as on Android.
- `confirmVerificationCode()` with version 9 on Android and iOS does what the call that started the verification asked for. A code from `signInWithPhoneNumber()` signs in and a code from `linkWithPhoneNumber()` links. The plugin finds the verification by its `verificationId`. After an app restart the plugin does not know the verification. Then the code signs in and follows the `skipNativeAuth` configuration option.
- Google sign-in with version 9 on Android: the `useCredentialManager` option of `signInWithGoogle()` and `linkWithGoogle()` is removed, and the plugin always uses Credential Manager. Remove the option from every call. A call that passed `useCredentialManager: false` in version 8 changes: the user sees the sign-in sheet of Credential Manager, the result contains `accessToken` and `serverAuthCode` only with the `scopes` option, and a missing credential rejects with the error code `CREDENTIAL_NOT_AVAILABLE`.
- Play Games sign-in with version 9 on Android uses the Play Games Services v2 SDK. The SDK signs the player in when the app starts, before the app calls the plugin. The result has no `idToken`, the `scopes` option is ignored, and `signOut()` does not sign the player out of Play Games. If the sign-in does not complete, the call rejects with the error code `SIGN_IN_CANCELED`, also when it fails because of a wrong setup. If Android ends the app while the sign-in is open, the sign-in is not finished after the restart, and the user starts it again.
- The plugin uses third-party SDKs for native sign-in. They can initialize on their own and collect data. See https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/third-party-sdks.md.
