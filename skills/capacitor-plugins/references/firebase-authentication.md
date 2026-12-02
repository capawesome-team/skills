# Firebase Authentication

Unofficial Capacitor plugin for Firebase Authentication. Supports many sign-in providers with native SDKs.

**Package:** `@capacitor-firebase/authentication`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/authentication/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/authentication firebase@12
npx cap sync
```

## Configuration

### iOS

The file that gets a URL open depends on the lifecycle of the app. Check it:

```bash
grep -c "UIApplicationSceneManifest" ios/App/App/Info.plist
```

#### App delegate lifecycle (count `0`)

Verify that `ios/App/App/AppDelegate.swift` contains this method. Add it if it is missing:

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

#### UIScene lifecycle (count above `0`)

This is the template since Capacitor 8.5. Here iOS does not call `application(_:open:options:)` on the `AppDelegate`. It delivers a URL open to `scene(_:openURLContexts:)` in `ios/App/App/SceneDelegate.swift`. See https://capacitorjs.com/docs/updating/8-5.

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

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/authentication": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

The GoogleSignIn and Facebook SDKs are included by default through the `Google` and `Facebook` package traits. To leave out an SDK that the app does not use, list only the traits to keep in the same `spm` object. `["Google"]` keeps GoogleSignIn and leaves out Facebook. `["Lite"]` leaves out both.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "swiftToolsVersion": "6.1",
        "packageTraits": {
          "@capacitor-firebase/authentication": ["Google"]
        }
      }
    }
  }
}
```

SPM trait support requires Capacitor CLI 8.3.0+ and Xcode 16.3+ (Swift 6.1+). A sign-in method of a provider whose SDK is left out rejects with an error.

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

- `authDomain` (string): Custom auth domain. Android/iOS only.
- `skipNativeAuth` (boolean, default `false`): Skip the native authentication. Only needed to use the Firebase JavaScript SDK. Only works with `signInWithApple` (iOS only), `signInWithFacebook`, `signInWithGoogle` and `signInWithPhoneNumber`. Android/iOS only.
- `providers` (string[], default `[]`): The providers the plugin loads. Android/iOS only. Possible values: `"apple.com"`, `"facebook.com"`, `"gc.apple.com"`, `"github.com"`, `"google.com"`, `"microsoft.com"`, `"playgames.google.com"`, `"twitter.com"`, `"yahoo.com"`, `"phone"`.
### Sign-in providers

Each sign-in method has its own setup steps. Read the setup page of every method the app uses and apply it. Add the provider ID to the `providers` array where the page says so.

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

#### Google Sign-In

The most common provider. Steps from its setup page:

1. Add `google.com` to the `providers` array.
2. Android: add these variables to `android/variables.gradle`, then run `npx cap update`:

```diff
 ext {
+    rgcfaIncludeGoogle = true
+    androidxCredentialsVersion = '1.3.0'
 }
```

3. Android (user): add the SHA-1 fingerprint of the app to the [Firebase console settings](https://console.firebase.google.com/project/_/settings/general/). For an app on Google Play, also add the SHA-1 of the **app signing key certificate** from the Play Console. Then download `google-services.json` again and replace `android/app/google-services.json`.
4. iOS with CocoaPods: add this pod to `ios/App/Podfile` under `# Add your Pods here` (not in `def capacitor_pods`). Add the `post_install` script to the same file to disable code signing for bundles. A `Podfile` can have only one `post_install` block. If one exists, put the `installer.pods_project.targets.each` loop into it. Then run `npx cap update`.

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

5. iOS with SPM: no extra dependency step. The `Google` trait is on by default.
6. iOS: add the `REVERSED_CLIENT_ID` value from `ios/App/App/GoogleService-Info.plist` as a URL scheme to `ios/App/App/Info.plist`. If `CFBundleURLTypes` already exists, add the `dict` to its array.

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

7. User: enable **Google** on the **Sign-in method** tab of the **Auth** section in the Firebase console.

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
- For the Firebase Emulator call `useEmulator({ host: '10.0.2.2', port: 9099 })` before any other method. `10.0.2.2` reaches the host computer from an Android emulator.
- The plugin uses third-party SDKs for native sign-in. They can initialize on their own and collect data. See https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/authentication/docs/third-party-sdks.md.