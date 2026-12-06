# Deep Links and Universal Links

Set up deep linking to open specific content in a Capacitor app from external URLs.

## Overview

- **iOS**: Universal Links — uses HTTPS domain verification via `apple-app-site-association`.
- **Android**: App Links — uses HTTPS domain verification via `assetlinks.json`.

Both mechanisms require a two-way association: the app declares it handles URLs for a domain, and the domain hosts a file that confirms the app is authorized.

## Prerequisites

- A domain with HTTPS hosting for the site association files.
- For iOS: Enrollment in the Apple Developer Program.
- For Android: A signing keystore with a known SHA256 fingerprint.
- The `@capacitor/app` plugin. Install it if `package.json` does not list it:

  ```bash
  npm install @capacitor/app@9
  npx cap sync
  ```

  This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Step 1: Listen for Deep Link Events

Add a listener for the `appUrlOpen` event using the `@capacitor/app` plugin. This should run early in the app initialization.

```typescript
import { App, URLOpenListenerEvent } from '@capacitor/app';

App.addListener('appUrlOpen', (event: URLOpenListenerEvent) => {
  const url = new URL(event.url);
  const path = url.pathname;
  // Route to the appropriate page based on the path
  // Example: router.push(path);
});
```

Adapt the routing logic to the framework in use (Angular Router, React Router, Vue Router, etc.). In Angular, run the navigation inside `NgZone.run(...)`.

The URL that launched the app is available via `App.getLaunchUrl()`.

## Step 2: Create Site Association Files

### iOS — `apple-app-site-association`

Create the file (no `.json` extension) and host it at `https://<domain>/.well-known/apple-app-site-association`:

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["<TEAM_ID>.<BUNDLE_ID>"],
        "components": [
          {
            "/": "/products/*",
            "comment": "Match all product URLs"
          },
          {
            "/": "/settings",
            "comment": "Match settings page"
          }
        ]
      }
    ]
  }
}
```

- Replace `<TEAM_ID>` with the App ID Prefix of the app identifier. It is usually the same as the Apple Developer Team ID.
- Replace `<BUNDLE_ID>` with the app's bundle identifier (e.g., `com.example.myapp`).
- The `components` array defines which URL paths the app should handle.

The file must be served with `Content-Type: application/json`.

### Android — `assetlinks.json`

Create the file and host it at `https://<domain>/.well-known/assetlinks.json`:

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "<APPLICATION_ID>",
      "sha256_cert_fingerprints": ["<SHA256_FINGERPRINT>"]
    }
  }
]
```

- Replace `<APPLICATION_ID>` with the Android application ID (e.g., `com.example.myapp`).
- Replace `<SHA256_FINGERPRINT>` with the SHA256 fingerprint of the signing certificate.

To obtain the SHA256 fingerprint from a keystore:

```bash
keytool -list -v -keystore /path/to/keystore.jks -alias <alias>
```

The command asks for the keystore password in the terminal. Let the user run it. Copy the `SHA256` value from the output and format it as colon-separated uppercase hex (e.g., `14:6D:E9:...`).

## Step 3: Configure iOS

### Enable Associated Domains on the App ID

The user has to do this in the Apple Developer portal:

1. Open **Certificates, Identifiers & Profiles** on the [Apple Developer site](https://developer.apple.com) and select the app's identifier.
2. Under **Capabilities**, enable **Associated Domains** and save.

### Add the Associated Domain to the App

The associated domain is an entry of the `com.apple.developer.associated-domains` key in the entitlements file of the app. Follow these steps in this order:

1. Check whether the app already has an entitlements file:

   ```bash
   grep -c CODE_SIGN_ENTITLEMENTS ios/App/App.xcodeproj/project.pbxproj
   ```

2. The count is above `0`: the app has an entitlements file. Read its path from that line. The path is relative to `ios/App/`. Add the key to that file. Do not create a second file.

   ```bash
   grep CODE_SIGN_ENTITLEMENTS ios/App/App.xcodeproj/project.pbxproj
   ```

   ```diff
    <dict>
   +    <key>com.apple.developer.associated-domains</key>
   +    <array>
   +        <string>applinks:example.com</string>
   +    </array>
    </dict>
   ```

   If the `com.apple.developer.associated-domains` key already exists, add only the `<string>` entry to its array.

3. The count is `0`: check the anchor.

   ```bash
   grep -c 'INFOPLIST_FILE = App/Info.plist;' ios/App/App.xcodeproj/project.pbxproj
   ```

   - It prints `2`: create `ios/App/App/App.entitlements` with the key:

     ```xml
     <?xml version="1.0" encoding="UTF-8"?>
     <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
     <plist version="1.0">
     <dict>
         <key>com.apple.developer.associated-domains</key>
         <array>
             <string>applinks:example.com</string>
         </array>
     </dict>
     </plist>
     ```

     Then add one line directly above **each** of the two `INFOPLIST_FILE = App/Info.plist;` lines in `ios/App/App.xcodeproj/project.pbxproj`:

     ```diff
     + 				CODE_SIGN_ENTITLEMENTS = App/App.entitlements;
       				INFOPLIST_FILE = App/Info.plist;
     ```

     Then check that `grep -c 'CODE_SIGN_ENTITLEMENTS = App/App.entitlements;' ios/App/App.xcodeproj/project.pbxproj` prints `2` and that `plutil -lint ios/App/App/App.entitlements` prints `OK` (on macOS).
   - It prints another number: the project differs from the template. Do not edit `project.pbxproj`. Ask the user to add the capability in Xcode (target App, Signing & Capabilities, + Capability).

4. With manual signing, for example a build with an uploaded provisioning profile, the capability must also be enabled for the App ID in the Apple Developer portal, and the provisioning profile must be created again.

Replace `example.com` with the domain of the app in every step.

### Where iOS Delivers the Links

With the files of the Capacitor template, the `appUrlOpen` listener and `App.getLaunchUrl()` work in every case below. No native code is needed for Step 1. This section only matters when the app has, or needs, its own native code for URL opens or universal links.

The file that receives the links depends on the entry point of the iOS project. Check in this order:

| Check | Entry point | iOS delivers links to | Custom native code goes into |
| ----- | ----------- | --------------------- | ---------------------------- |
| `ios/App/App/App.swift` exists | SwiftUI entry point of Capacitor 9 | The modifiers `.onOpenURL` and `.onContinueUserActivity` in `ios/App/App/App.swift` | The closures of these two modifiers |
| No `App.swift`, and `ios/App/App/Info.plist` has the key `UIApplicationSceneManifest` | UIScene lifecycle of Capacitor 8.5 | `ios/App/App/SceneDelegate.swift` | `scene(_:openURLContexts:)` and `scene(_:continue:)` of the `SceneDelegate` |
| No `App.swift`, and `Info.plist` has no key `UIApplicationSceneManifest` | Old lifecycle, Capacitor 8.4 and older | `ios/App/App/AppDelegate.swift` | `application(_:open:options:)` and `application(_:continue:restorationHandler:)` of the `AppDelegate` |

If `@capacitor/core` in `package.json` has the major version 9 and `ios/App/App/App.swift` does not exist, the iOS project has not been moved to the Capacitor 9 entry point. Finish the upgrade with the `capacitor-app-upgrades` skill first.

#### Capacitor 9: `App.swift`

In a Capacitor 9 project, `App.swift` forwards every link to Capacitor through `SceneDelegateProxy`. Put custom routing into the same closure, next to the forwarding call. `MyRouter.handle(url)` stands for the code of the app:

```diff
     var body: some Scene {
         WindowGroup {
             CapacitorView()
                 .ignoresSafeArea()
                 .onOpenURL { url in
+                    MyRouter.handle(url)
                     SceneDelegateProxy.shared.handle(openURL: url)
                 }
                 .onContinueUserActivity(NSUserActivityTypeBrowsingWeb) { activity in
                     SceneDelegateProxy.shared.handle(userActivity: activity)
                 }
         }
     }
```

- Code for a custom URL scheme goes into the `.onOpenURL` closure. This is the code that was in `AppDelegate.application(_:open:options:)` or `SceneDelegate.scene(_:openURLContexts:)` before.
- Code for universal links goes into the `.onContinueUserActivity` closure. This is the code that was in `AppDelegate.application(_:continue:restorationHandler:)` or `SceneDelegate.scene(_:continue:)` before.
- NEVER implement `scene(_:openURLContexts:)` or `scene(_:continue:)` in `ios/App/App/SceneDelegate.swift` of a Capacitor 9 project. A scene delegate with these methods takes the links away from the two modifiers. The links then no longer reach Capacitor, and `appUrlOpen` does not fire. The `SceneDelegate` class of Capacitor 9 is empty for this reason.
- `application(_:open:options:)` and `application(_:continue:restorationHandler:)` in `AppDelegate.swift` are never called. Move their code as described above and delete the methods.

Guide: https://capacitorjs.com/docs/v9/updating/9-0#route-url-schemes-and-universal-links

#### Capacitor 8.5: `SceneDelegate.swift`

In a UIScene project of Capacitor 8.5, the `SceneDelegate.swift` of the Capacitor template forwards the links through `SceneDelegateProxy`. Custom code in `application(_:open:options:)` or `application(_:continue:restorationHandler:)` of the `AppDelegate` no longer runs there and has to move into the matching `SceneDelegate` methods. Guide: https://capacitorjs.com/docs/updating/8-5

## Step 4: Configure Android

Add an intent filter to `android/app/src/main/AndroidManifest.xml` inside the `<activity>` tag for the main activity:

```diff
 <activity
     android:name=".MainActivity"
     ...>
+    <intent-filter android:autoVerify="true">
+        <action android:name="android.intent.action.VIEW" />
+        <category android:name="android.intent.category.DEFAULT" />
+        <category android:name="android.intent.category.BROWSABLE" />
+        <data android:scheme="https" android:host="example.com" />
+    </intent-filter>
 </activity>
```

The `android:autoVerify="true"` attribute tells Android to verify the domain association automatically. Keep the existing `<intent-filter>` with the `MAIN` action and add this one next to it.

## Step 5: Deploy and Verify

### Host the Association Files

Deploy the site association files to the web server. They must be accessible at:

- `https://<domain>/.well-known/apple-app-site-association`
- `https://<domain>/.well-known/assetlinks.json`

For web frameworks, place the files in the correct directory:

- **Angular**: Place the files under `src/.well-known/` and add this entry to the `assets` array in `angular.json`:
  ```json
  {
    "glob": "**/*",
    "input": "src/.well-known",
    "output": ".well-known/"
  }
  ```
- **React (Vite)**: Place in `public/.well-known/`.
- **Vue**: Place in `public/.well-known/`.

Check that both files are reachable:

```bash
curl -I https://<domain>/.well-known/apple-app-site-association
curl -I https://<domain>/.well-known/assetlinks.json
```

Both must answer with status `200`.

### Test

The website must host the association files, but the app does not need to be in the app stores.

1. Build and deploy the native app to a device.
2. Open a link to `https://<domain>/products/123` from an external app (e.g., Notes, Messages, an email).
3. If configured correctly, the app opens and the `appUrlOpen` listener fires.

Test both a cold start (app closed, then link tapped) and a warm start (app running). Check both against the `appUrlOpen` listener and `App.getLaunchUrl()`.

In a Capacitor 9 project, the cold start of a universal link on iOS is the case to watch. It arrives through `.onContinueUserActivity` in `ios/App/App/App.swift`. If it fails while the warm start works, check that `ios/App/App/SceneDelegate.swift` does not implement `scene(_:continue:)`.

### Debugging

- **iOS**: Use Apple's [Search API Validation Tool](https://search.developer.apple.com/appsearch-validation-tool/) to verify the association file.
- **Android**: Use Google's [Asset Links tool](https://developers.google.com/digital-asset-links/tools/generator) to generate and test the statement.
- **iOS not opening the app**: Verify the Associated Domains capability is enabled on the App ID and the `applinks:` entry matches the domain exactly. Long-press a link and check if "Open in App" appears.
- **Android not opening the app**: Verify `android:autoVerify="true"` is set. Check that the SHA256 fingerprint matches the signing key used for the installed build. A debug build is signed with the debug keystore, which has another fingerprint than the release keystore.
