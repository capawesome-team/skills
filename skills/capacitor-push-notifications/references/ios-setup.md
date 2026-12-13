# iOS Configuration

Apply the sections in this order. The Firebase project, the `GoogleService-Info.plist` file and the APNs key are covered in `references/firebase-setup.md`.

## Swift Package Manager

The rules differ by plugin version. Read the major version of `@capacitor-firebase/messaging` from `package.json`. It is `9` in a Capacitor 9 project and `8` in a Capacitor 8 project. Apply only the subsection of that version.

### Plugin Version 9: Swift Package Manager Only

Plugin version 9 has no CocoaPods support, because Firebase no longer publishes its Apple SDKs to CocoaPods as of version 13.

1. If `ios/App/Podfile` exists, stop. The project uses CocoaPods. Move it to Swift Package Manager with the `capacitor-app-spm-migration` skill, then return here.
2. Plugin version 9 needs **no** `packageOptions` entry. Never add one for `@capacitor-firebase/messaging`. With Capacitor CLI 9.0.0 the entry stops the iOS build.
3. Check whether an older setup left an entry:

   ```bash
   grep -n "capacitor-firebase/messaging" capacitor.config.ts capacitor.config.json 2>/dev/null
   ```

   If a line under `experimental.ios.spm.packageOptions` is printed, remove the entry of this plugin. In `capacitor.config.ts`:

   ```diff
            packageOptions: {
   -          '@capacitor-firebase/messaging': {
   -            symlink: true,
   -          },
            },
   ```

   In `capacitor.config.json`, remove the same entry and keep the JSON valid:

   ```diff
            "packageOptions": {
   -          "@capacitor-firebase/messaging": {
   -            "symlink": true
   -          }
            }
   ```

   Remove only the entry of `@capacitor-firebase/messaging`. The entry `/// <reference types="@capacitor-firebase/messaging" />` and the `plugins.FirebaseMessaging` object are something else and stay. Two Firebase plugins still need a `symlink` entry in version 9: `@capacitor-firebase/app-check`, and `@capacitor-firebase/app` when `@capacitor/app` is installed too. Keep those entries. They need Capacitor CLI 9.1.0 or later.

Then continue with the section "AppDelegate.swift".

### Plugin Version 8 or Older: Avoid the Package Identity Collision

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

The app delegate needs three methods in `ios/App/App/AppDelegate.swift` inside the `AppDelegate` class body. The third method differs by plugin version. Read the major version of `@capacitor-firebase/messaging` from `package.json` and apply only the subsection of that version.

### Plugin Version 9

1. Add the import to `ios/App/App/AppDelegate.swift`, below the `import` lines that the file already has. Skip this if the file already has the line:

   ```diff
   +import FirebaseMessagingPlugin
   ```

2. An app that comes from plugin version 8 has the old line in the third method. Look for it:

   ```bash
   grep -n '"didReceiveRemoteNotification"' ios/App/App/AppDelegate.swift
   ```

   If a line is printed, replace it:

   ```diff
    func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
   -    NotificationCenter.default.post(name: Notification.Name.init("didReceiveRemoteNotification"), object: completionHandler, userInfo: userInfo)
   +    FirebaseMessagingPlugin.handleRemoteNotificationReceived(userInfo, completionHandler: completionHandler)
    }
   ```

   Plugin version 9 does not listen for the `didReceiveRemoteNotification` notification. With the old line, the `notificationReceived` listener is not called for silent push notifications on iOS.

3. Add every one of the three methods that the file does not have yet. Never change the class line. Add only the methods:

   ```diff
    class AppDelegate: NSObject, UIApplicationDelegate {

   +    func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
   +        NotificationCenter.default.post(name: .capacitorDidRegisterForRemoteNotifications, object: deviceToken)
   +    }
   +
   +    func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
   +        NotificationCenter.default.post(name: .capacitorDidFailToRegisterForRemoteNotifications, object: error)
   +    }
   +
   +    func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
   +        FirebaseMessagingPlugin.handleRemoteNotificationReceived(userInfo, completionHandler: completionHandler)
   +    }

    }
   ```

   If one of the first two methods already exists with the same signature, add only the `NotificationCenter.default.post(...)` line to it. If the third method already exists without a `FirebaseMessagingPlugin.handleRemoteNotificationReceived(...)` line, add only that line to it.

The plugin calls `completionHandler` itself. It does so when the app calls `completeNotification()` for the notification, and at the latest 25 seconds after the notification was received. The call is in `references/implementation.md`, section "Complete a Silent Push Notification (iOS Only)". If code of the app in this method calls `completionHandler` itself, pass `nil` instead: `FirebaseMessagingPlugin.handleRemoteNotificationReceived(userInfo, completionHandler: nil)`.

Silent push notifications that arrive while the app is in the background also need the `remote-notification` background mode. The section "Background Modes" below adds it.

### Plugin Version 8 or Older

Add the following three methods. If a method with the same signature already exists, add only the `NotificationCenter.default.post(...)` line to it.

The diff shows the class line of a Capacitor 8 project or older. Never change the class line. Add only the methods:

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

### Where the Methods Live

These methods tell the plugin about new APNs device tokens and incoming push notifications. They stay in `AppDelegate.swift` in every project:

- **Capacitor 9**: The app starts from the SwiftUI `App` struct in `ios/App/App/App.swift`. That file attaches the `AppDelegate` with `@UIApplicationDelegateAdaptor`, so the remote notification callbacks still reach `AppDelegate.swift`. Never add the three methods to `App.swift` or `SceneDelegate.swift`.
- **Capacitor 8.5 with the UIScene lifecycle**: The remote notification callbacks keep working in `AppDelegate.swift`.

## Combined Usage with @capacitor-firebase/authentication

Skip this section if `@capacitor-firebase/authentication` is not in `package.json`.

**Plugin version 9:** There is nothing to add. The Authentication plugin handles URL opens itself. Never add `Auth.auth().canHandle(url)` to `App.swift`, `AppDelegate.swift` or `SceneDelegate.swift`.

An app that comes from plugin version 8 can still have the check in `application(_:open:options:)` of `ios/App/App/AppDelegate.swift`. In a Capacitor 9 project iOS no longer calls this method, so the check is dead code. Look for it:

```bash
grep -n "canHandle" ios/App/App/AppDelegate.swift
```

If a line is printed, delete the check:

```diff
 func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
-    if Auth.auth().canHandle(url) {
-        return true
-    }
     return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
 }
```

Delete the line `import FirebaseAuth` too, if no other code in the file uses `Auth`. If the method now only returns the `ApplicationDelegateProxy` call, delete the whole method. The upgrade to Capacitor 9 removes such a method, see the reference `upgrade-v8-to-v9.md` of the `capacitor-app-upgrades` skill.

A Capacitor 9 project must also not have a method `scene(_:openURLContexts:)` in `ios/App/App/SceneDelegate.swift`. Such a method takes URL opens away from `.onOpenURL` in `App.swift`, and then no plugin sees them. If the file still has this method with a `canHandle` check, the upgrade to Capacitor 9 is not finished. Use the `capacitor-app-upgrades` skill.

Skip the rest of this section.

**Plugin version 8 or older:** Add the following to `ios/App/App/AppDelegate.swift`:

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

## Enable Firebase Installation IDs (Plugin Version 9)

Apply this section only for the **Installation ID flow** that Step 1 of `SKILL.md` recorded. Skip it for the token flow and for plugin version 8 or older.

Never add the key without the user's yes. Step 1 of `SKILL.md` asks for it when the project does not have the switch on yet.

Check first:

```bash
grep -c "FirebaseMessagingInstallationIdEnabled" ios/App/App/Info.plist
```

If the count is `0`, add the key to `ios/App/App/Info.plist` inside the top-level `<dict>`:

```diff
 <dict>
+    <key>FirebaseMessagingInstallationIdEnabled</key>
+    <true/>
 </dict>
```

If the count is above `0`, the key exists. Read the line below it. With `<true/>` the switch is on. Change nothing. With `<false/>` the switch is off. Set the value to `<true/>`. Never add the key a second time:

```diff
     <key>FirebaseMessagingInstallationIdEnabled</key>
-    <false/>
+    <true/>
```

The key belongs in `Info.plist`, never in `GoogleService-Info.plist`.

The key switches the app from FCM registration tokens to Firebase Installation IDs on iOS:

- With the key set to `true`, `register()` and `unregister()` work. `getToken()` and `deleteToken()` reject, and the `tokenReceived` event is no longer emitted.
- Without the key, or with the key set to `<false/>`, `getToken()`, `deleteToken()` and `tokenReceived` work. They are deprecated in plugin version 9. `register()` and `unregister()` reject.

Set the switch on Android too, see `references/android-setup.md`. Then one code path works on both platforms.

## Prevent Auto Initialization (Optional)

When the app instance is registered, the library uploads the identifier and configuration data to Firebase. To prevent FCM from registering the app instance automatically on app startup, add the following to `ios/App/App/Info.plist`:

```diff
 <dict>
+    <key>FirebaseMessagingAutoInitEnabled</key>
+    <false/>
 </dict>
```

Only apply this if the user explicitly requests to control when the registration occurs. What turns it on again depends on the flow:

- **Token flow**: A call to `getToken()` enables auto initialization again.
- **Installation ID flow**: `register()` does not change auto initialization. While it is off, the app instance registers only when the app calls `register()`. Call `register()` at every app start.
