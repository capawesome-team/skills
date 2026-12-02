# iOS Configuration

Apply the sections in this order. The Firebase project, the `GoogleService-Info.plist` file and the APNs key are covered in `references/firebase-setup.md`.

## Swift Package Manager: Avoid the Package Identity Collision

Skip this section if `ios/App/Podfile` exists (CocoaPods project).

If `ios/App/CapApp-SPM/Package.swift` exists, the project uses Swift Package Manager. Add a `packageOptions` entry for the plugin to the Capacitor configuration file. It avoids a SwiftPM package identity collision.

This option requires **Capacitor CLI 8.4.0 or later**. Read the `@capacitor/cli` version from `package.json`. On Capacitor 6 or 7 the option does not exist, so skip this section there. On Capacitor 8.0 to 8.3, update the Capacitor packages first:

```bash
npm install @capacitor/core@^8.4.0 @capacitor/ios@^8.4.0 @capacitor/android@^8.4.0
npm install -D @capacitor/cli@^8.4.0
```

Leave out `@capacitor/android` if the project has no `android/` directory.

In `capacitor.config.ts`:

```diff
 const config: CapacitorConfig = {
+  experimental: {
+    ios: {
+      spm: {
+        packageOptions: {
+          '@capacitor-firebase/messaging': {
+            symlink: true,
+          },
+        },
+      },
+    },
+  },
 };
```

In `capacitor.config.json`:

```diff
 {
+  "experimental": {
+    "ios": {
+      "spm": {
+        "packageOptions": {
+          "@capacitor-firebase/messaging": {
+            "symlink": true
+          }
+        }
+      }
+    }
+  }
 }
```

If the `experimental.ios.spm.packageOptions` object already exists, add only the `@capacitor-firebase/messaging` entry to it.

## AppDelegate.swift

Add the following three methods to `ios/App/App/AppDelegate.swift` inside the `AppDelegate` class body. If a method with the same signature already exists, add only the `NotificationCenter.default.post(...)` line to it:

```diff
 class AppDelegate: UIResponder, UIApplicationDelegate {

+    func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
+        NotificationCenter.default.post(name: .capacitorDidRegisterForRemoteNotifications, object: deviceToken)
+    }
+
+    func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
+        NotificationCenter.default.post(name: .capacitorDidFailToRegisterForRemoteNotifications, object: error)
+    }
+
+    func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
+        NotificationCenter.default.post(name: Notification.Name.init("didReceiveRemoteNotification"), object: completionHandler, userInfo: userInfo)
+    }

 }
```

These methods tell the plugin about new APNs device tokens and incoming push notifications. They stay in `AppDelegate.swift` also in a project that uses the UIScene lifecycle of Capacitor 8.5. The remote notification callbacks keep working there.

## Combined Usage with @capacitor-firebase/authentication

Skip this section if `@capacitor-firebase/authentication` is not in `package.json`.

Add the following to `ios/App/App/AppDelegate.swift`:

```diff
+import FirebaseAuth

 func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
+    if Auth.auth().canHandle(url) {
+        return true
+    }
     return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
 }
```

Then check whether the project uses the UIScene lifecycle:

```bash
grep -c "UIApplicationSceneManifest" ios/App/App/Info.plist
```

If the command prints a number above `0`, iOS no longer calls `application(_:open:options:)` on the `AppDelegate`. It delivers URL opens to `scene(_:openURLContexts:)` in `ios/App/App/SceneDelegate.swift`. The official Capacitor guide says to move custom URL logic into the matching `SceneDelegate` method, next to the `SceneDelegateProxy` call: https://capacitorjs.com/docs/updating/8-5. Tell the user about this and apply the check there:

```diff
+import FirebaseAuth

 func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
+    for context in URLContexts where Auth.auth().canHandle(context.url) {
+        return
+    }
     SceneDelegateProxy.shared.scene(scene, openURLContexts: URLContexts)
 }
```

## Enable Capabilities

The app needs two capabilities: **Push Notifications**, and **Background Modes** with **Remote notifications**.

### Background Modes

This capability is a key in `ios/App/App/Info.plist`. Check it:

```bash
grep -c "remote-notification" ios/App/App/Info.plist
```

If the count is `0`, add the background mode to `ios/App/App/Info.plist` inside the top-level `<dict>`:

```diff
 <dict>
+    <key>UIBackgroundModes</key>
+    <array>
+        <string>remote-notification</string>
+    </array>
 </dict>
```

If the `UIBackgroundModes` array already exists, add only the `<string>remote-notification</string>` entry to it.

### Push Notifications

This capability is the `aps-environment` key in the entitlements file of the app. Follow these steps in this order:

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
   +    <key>aps-environment</key>
   +    <string>development</string>
    </dict>
   ```

   If the file already contains `aps-environment`, change nothing.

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
         <key>aps-environment</key>
         <string>development</string>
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

4. With manual signing, for example a build with an uploaded provisioning profile, the capability must also be enabled for the App ID in the Apple Developer portal, and the provisioning profile must be created again. See `references/firebase-setup.md` for the App ID.

## Prevent Auto Initialization (Optional)

When a registration token is generated, the library uploads the identifier and configuration data to Firebase. To prevent FCM from automatically generating a registration token on app startup, add the following to `ios/App/App/Info.plist`:

```diff
 <dict>
+    <key>FirebaseMessagingAutoInitEnabled</key>
+    <false/>
 </dict>
```

Only apply this if the user explicitly requests to control when token registration occurs. A call to `getToken()` enables auto initialization again.
