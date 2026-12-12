# Facebook Login

Capacitor plugin for native Facebook Login.

**Package:** `@capacitor-community/facebook-login`

**Platforms:** Android, iOS, Web
**Documentation:** https://github.com/capacitor-community/facebook-login (configuration: https://github.com/capacitor-community/facebook-login/blob/main/docs/configuration.md)

## Installation

```bash
npm install @capacitor-community/facebook-login@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. It targets iOS 16 or later and Android API 26 or later. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6. Version 8 targets iOS 15 or later and Android API 24 or later.

The user must create or select an app in the [Meta App Dashboard](https://developers.facebook.com/apps/) and enable Facebook Login. Ask the user for the app ID, the client token and the app name.

## Configuration

### Android

In `android/app/src/main/AndroidManifest.xml`, add the following under `<manifest><application>`:

```xml
<meta-data android:name="com.facebook.sdk.ApplicationId" android:value="@string/facebook_app_id"/>
<meta-data android:name="com.facebook.sdk.ClientToken" android:value="@string/facebook_client_token"/>
```

In `android/app/src/main/res/values/strings.xml`, add:

```xml
<string name="facebook_app_id">[APP_ID]</string>
<string name="facebook_client_token">[CLIENT_TOKEN]</string>
```

Replace `[APP_ID]` and `[CLIENT_TOKEN]` with your Facebook application credentials.

#### Variables

Optional. To use a specific SDK version, set this variable in `android/variables.gradle`:

- `facebookSDKVersion`: version of `com.facebook.android:facebook-login`. In version 9 the default is `19.0.1`. In version 8 it is `18.3.0`.

### iOS

The plugin declares `FBSDKCoreKit` and `FBSDKLoginKit` as dependencies for CocoaPods and Swift Package Manager. Do not add the Facebook iOS SDK to `ios/App/Podfile` or to the Swift packages by hand.

The native code depends on the Capacitor major of the project (`@capacitor/core` in `package.json`).

In a Capacitor 9 project, initialize the SDK in `ios/App/App/AppDelegate.swift`:

```diff
 import UIKit
 import Capacitor
+import FBSDKCoreKit

 class AppDelegate: NSObject, UIApplicationDelegate {
     func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
+        FBSDKCoreKit.ApplicationDelegate.shared.application(application, didFinishLaunchingWithOptions: launchOptions)
         return true
     }
```

Then forward the login callback URL in the `.onOpenURL` handler of `ios/App/App/App.swift`. Keep the call to `SceneDelegateProxy`:

```diff
 import SwiftUI
 import Capacitor
+import FBSDKCoreKit
```

```diff
                 .onOpenURL { url in
+                    _ = FBSDKCoreKit.ApplicationDelegate.shared.application(UIApplication.shared, open: url, options: [:])
                     SceneDelegateProxy.shared.handle(openURL: url)
                 }
```

In a Capacitor 8, 7 or 6 project, initialize the SDK and forward the login callback URL in `ios/App/App/AppDelegate.swift`:

```swift
import UIKit
import Capacitor
import FBSDKCoreKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        ApplicationDelegate.shared.application(
            application,
            didFinishLaunchingWithOptions: launchOptions
        )
        return true
    }

    func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
        if ApplicationDelegate.shared.application(
            app,
            open: url,
            sourceApplication: options[.sourceApplication] as? String,
            annotation: options[.annotation]
        ) {
            return true
        }
        return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
    }
}
```

In an app with the UIScene lifecycle, which is the template since Capacitor 8.5, iOS does not call `application(_:open:options:)`. Check the README of the plugin for the scene form before you add this code.

In `ios/App/App/Info.plist`, add the following inside the outermost `<dict>`:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>fb[APP_ID]</string>
        </array>
    </dict>
</array>
<key>FacebookAppID</key>
<string>[APP_ID]</string>
<key>FacebookClientToken</key>
<string>[CLIENT_TOKEN]</string>
<key>FacebookDisplayName</key>
<string>[APP_NAME]</string>
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>fbapi</string>
    <string>fbapi20130214</string>
    <string>fbapi20130410</string>
    <string>fbapi20130702</string>
    <string>fbapi20131010</string>
    <string>fbapi20131219</string>
    <string>fbapi20140410</string>
    <string>fbapi20140116</string>
    <string>fbapi20150313</string>
    <string>fbapi20150629</string>
    <string>fbapi20160328</string>
    <string>fbauth</string>
    <string>fb-messenger-share-api</string>
    <string>fbauth2</string>
    <string>fbshareextension</string>
</array>
```

Replace `[APP_ID]`, `[CLIENT_TOKEN]`, and `[APP_NAME]` with your Facebook application credentials.

### Web

Initialize the Facebook JavaScript SDK after the DOM is available and before any other plugin method:

```typescript
import { FacebookLogin } from '@capacitor-community/facebook-login';

await FacebookLogin.initialize({
  appId: '[APP_ID]',
  locale: 'en_US',
});
```

## Usage

```typescript
import { FacebookLogin, FacebookLoginResponse } from '@capacitor-community/facebook-login';

// Login
const FACEBOOK_PERMISSIONS = ['email', 'user_birthday', 'user_photos', 'user_gender'];
const result = await FacebookLogin.login({ permissions: FACEBOOK_PERMISSIONS });

if (result.accessToken) {
  console.log(`Facebook access token is ${result.accessToken.token}`);
}

// Get current access token
const tokenResult = await FacebookLogin.getCurrentAccessToken();

// Get user profile
const profile = await FacebookLogin.getProfile<{ email: string }>({
  fields: ['email'],
});

// Logout
await FacebookLogin.logout();
```

## Notes

- On Web, `initialize()` must be called before any other method.
- On Android and iOS, the SDK is initialized via the native configuration files. `initialize()` does nothing there.
- In the Meta App Dashboard, the user must add the Android package name, the activity class and the key hashes, and the iOS bundle ID.
- The `login()` method accepts an optional `tracking` parameter (`'limited'` or `'enabled'`) and an optional `nonce` for limited login on iOS.
- Additional methods: `logEvent()`, `setAutoLogAppEventsEnabled()`, `setAdvertiserTrackingEnabled()`, `setAdvertiserIDCollectionEnabled()`.
