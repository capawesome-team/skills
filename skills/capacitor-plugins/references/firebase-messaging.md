# Firebase Messaging

Unofficial Capacitor plugin for Firebase Cloud Messaging. Push notifications, topic subscriptions, channels.

**Package:** `@capacitor-firebase/messaging`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/cloud-messaging.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/messaging@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/messaging@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Registration: Installation ID or FCM token

Version 9 has two flows to register the app instance with FCM. A native switch on Android and iOS selects the flow. Find out the flow before the configuration.

| | Installation ID flow | Token flow |
| --- | --- | --- |
| Plugin version | 9 | 9 (deprecated), 8 and older |
| Methods | `register()`, `unregister()` | `getToken()`, `deleteToken()` |
| Events | `registered`, `unregistered`, both with `installationId` | `tokenReceived` with `token` |
| Native switch on Android and iOS | On | Off, the default |
| The server of the app sends to | The Firebase Installation ID (FID), in the `fid` field of the FCM HTTP v1 API | The FCM registration token |

- With the switch on, `getToken()` and `deleteToken()` reject and `tokenReceived` is no longer emitted. With the switch off, `register()` and `unregister()` reject. The Web has no switch.
- Version 8 and older only have the token flow. Skip the switch and the check below there.

In a Capacitor 9 project, first detect what the project has. Run only the commands for files that exist. Replace `src` with the folder of the web source code:

```bash
grep -c "firebase_messaging_installation_id_enabled" android/app/src/main/AndroidManifest.xml
grep -c "FirebaseMessagingInstallationIdEnabled" ios/App/App/Info.plist
grep -rn "FirebaseMessaging.register\|FirebaseMessaging.unregister" src
grep -rn "FirebaseMessaging.getToken\|FirebaseMessaging.deleteToken\|tokenReceived" src
```

A count above `0` means that the file names the switch. The switch is on with `android:value="true"` in the manifest and with `<true/>` in `Info.plist`.

| What the project has | Flow |
| --- | --- |
| A switch that is on, or code that calls `register()` or `unregister()` | Installation ID flow. The app already uses it. |
| No switch that is on, and code that uses `getToken()`, `deleteToken()` or `tokenReceived` | Token flow. The app stays on tokens. |
| None of these | Nothing is set up yet. Ask the user. |

- **Nothing is set up yet:** ask the user which flow the app should use. Never decide this alone, because the server of the app must send to the same kind of target. Recommend the Installation ID flow for an app whose server does not store FCM tokens yet. FCM registration tokens are deprecated in version 9.
- **Intercom needs the token flow on Android.** `@capawesome/capacitor-intercom` takes the FCM registration token on Android for the push notifications of Intercom, and `getToken()` rejects while the switch is on. If `package.json` lists that plugin, do not recommend the Installation ID flow. Tell the user about this before the user picks a flow. See [capawesome-intercom.md](capawesome-intercom.md).
- **Never turn the switch on without the user's yes.** In an app whose server sends to FCM tokens, the server must change to the `fid` field together with the switch. The token flow keeps working while the switch is off. Move such an app only when the user asks for it.
- If the signs do not agree, tell the user and ask which flow the app should use. This is the case when the switch is on for one platform and off for the other, or when the code calls `register()` while the switch of a native platform is off. One app uses one flow.

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-messaging`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). Never set a version below `26.0.2` there. With an older version a topic call can stay open for good. With version 8, set `firebaseMessagingVersion` in `android/variables.gradle` (default: `25.0.1`). Other plugins can read the same variable.

Add the notification icon inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml`. Replace `push_icon_name` with the name of the icon resource. The icon should be white pixels on a transparent background. Without this entry Android uses the app icon, which often shows as a white square.

```xml
<meta-data android:name="com.google.firebase.messaging.default_notification_icon" android:resource="@mipmap/push_icon_name" />
```

Version 9, only for the Installation ID flow: the switch must be on. If the entry is missing, add it only with the user's yes (see "Registration: Installation ID or FCM token" above). It goes inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data
    android:name="firebase_messaging_installation_id_enabled"
    android:value="true" />
```

Optional. To prevent the automatic registration at app start (auto-init), add this inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data
    android:name="firebase_messaging_auto_init_enabled"
    android:value="false" />
<meta-data
    android:name="firebase_analytics_collection_enabled"
    android:value="false" />
```

Version 9, only if the app uses topics: from `firebase-messaging` 26.0.2 on, the Firebase SDK sends topic requests directly to the FCM Registration API. Tell the user: if the API key of the Android app has API restrictions, the FCM Registration API and the Firebase Installations API must be on its allowlist.

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

Must NOT have `@capacitor/push-notifications` or another push notification plugin installed at the same time.

The app needs the **Push Notifications** capability. It is the `aps-environment` key in the entitlements file of the app. Add the key by the rule in [ios-entitlements.md](ios-entitlements.md):

```xml
<key>aps-environment</key>
<string>development</string>
```

The user must upload the APNs certificate or the APNs auth key to Firebase. See [Upload the APNS Certificate or Key to Firebase](https://capacitorjs.com/docs/guides/push-notifications-firebase#upload-the-apns-certificate-or-key-to-firebase). Take only that section from the guide. The other iOS steps of the guide are for `@capacitor/push-notifications`. For this plugin, follow the README of the plugin.

The `AppDelegate` class in `ios/App/App/AppDelegate.swift` needs three methods. Add each one that the class does not have yet. Never add a method a second time. An app that comes from version 8 already has all three, and only the body of the third one changes (see the check below). The first two are the same for version 9 and version 8:

```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
  NotificationCenter.default.post(name: .capacitorDidRegisterForRemoteNotifications, object: deviceToken)
}

func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
  NotificationCenter.default.post(name: .capacitorDidFailToRegisterForRemoteNotifications, object: error)
}
```

The third method depends on the plugin version.

**Version 9.** Add this import at the top of `ios/App/App/AppDelegate.swift`:

```swift
import FirebaseMessagingPlugin
```

Then add the third method. It passes the notification to the plugin:

```swift
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
  FirebaseMessagingPlugin.handleRemoteNotificationReceived(userInfo, completionHandler: completionHandler)
}
```

- The plugin calls `completionHandler` itself. It does so when the app calls `completeNotification()` for the notification (see "Usage"), and at the latest 25 seconds after the notification was received. If the app calls `completionHandler` in its own code, pass `nil` instead: `FirebaseMessagingPlugin.handleRemoteNotificationReceived(userInfo, completionHandler: nil)`.
- Version 9 does not listen for the `didReceiveRemoteNotification` notification of version 8. An app that comes from version 8 still has the old line. Search for it after the update to version 9:

  ```bash
  grep -n '"didReceiveRemoteNotification"' ios/App/App/AppDelegate.swift
  ```

  If the command prints a line, add the import above and replace the line:

  ```diff
   func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
  -  NotificationCenter.default.post(name: Notification.Name.init("didReceiveRemoteNotification"), object: completionHandler, userInfo: userInfo)
  +  FirebaseMessagingPlugin.handleRemoteNotificationReceived(userInfo, completionHandler: completionHandler)
   }
  ```

  With the old line the `notificationReceived` listener is not called for silent push notifications on iOS.

**Version 8.** Add the third method without an import:

```swift
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
  NotificationCenter.default.post(name: Notification.Name.init("didReceiveRemoteNotification"), object: completionHandler, userInfo: userInfo)
}
```

These three methods stay in `AppDelegate.swift`, also in an app with the UIScene lifecycle and in a Capacitor 9 project.

Only if the app must receive silent push notifications while it is in the background: add the `remote-notification` background mode to `ios/App/App/Info.plist`. If the file already has the `UIBackgroundModes` key, add only the `<string>` line to its array:

```xml
<key>UIBackgroundModes</key>
<array>
  <string>remote-notification</string>
</array>
```

Version 9, only for the Installation ID flow: the switch must be on. If the key is missing, add it only with the user's yes (see "Registration: Installation ID or FCM token" above). Set `FirebaseMessagingInstallationIdEnabled` to `YES` in `ios/App/App/Info.plist`:

```xml
<key>FirebaseMessagingInstallationIdEnabled</key>
<true/>
```

Optional. To prevent the automatic registration at app start (auto-init), set `FirebaseMessagingAutoInitEnabled` to `NO` in `ios/App/App/Info.plist`:

```xml
<key>FirebaseMessagingAutoInitEnabled</key>
<false/>
```

#### Combined use with Authentication

Only if `@capacitor-firebase/authentication` is also installed.

**Version 9.** There is no step. The Authentication plugin handles URL opens itself. Never add `Auth.auth().canHandle` to `ios/App/App/App.swift`, `ios/App/App/AppDelegate.swift` or `ios/App/App/SceneDelegate.swift`.

An app that comes from version 8 can still have this check. Search for it after the update to version 9:

```bash
grep -rn "Auth.auth().canHandle" ios/App/App
```

Delete the check in every file that the command prints. Never move it into the `.onOpenURL` closure of `ios/App/App/App.swift`. "URL opens" in [firebase-authentication.md](firebase-authentication.md) says which lines to remove. Skip the rest of this section in a Capacitor 9 project.

**Version 8 or older.** The URL of a sign-in redirect must reach Firebase Authentication. The file that gets a URL open depends on the lifecycle of the app. Check it:

```bash
grep -c "UIApplicationSceneManifest" ios/App/App/Info.plist
```

If the count is `0`, change the `application(_:open:options:)` method in `ios/App/App/AppDelegate.swift`:

```diff
+import FirebaseAuth

 func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
+    if Auth.auth().canHandle(url) {
+        return true
+    }
     return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
 }
```

If the count is above `0`, the app uses the UIScene lifecycle, which is the template since Capacitor 8.5. Here iOS does not call `application(_:open:options:)`. Change the `scene(_:openURLContexts:)` method in `ios/App/App/SceneDelegate.swift` instead:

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

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/messaging` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/messaging`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

### Capacitor Config (iOS)

Sets how a push notification is shown while the app is in the foreground. In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "FirebaseMessaging": {
      "presentationOptions": ["alert", "badge", "sound"]
    }
  }
}
```

- `presentationOptions` (string[], default `["alert", "badge", "sound"]`): Possible values are `badge`, `sound`, `alert` and `criticalAlert`. An empty array shows nothing. iOS only.

### Web

1. Configure Web Credentials with FCM (VAPID key). See [Configure Web Credentials with FCM](https://firebase.google.com/docs/cloud-messaging/js/client#configure_web_credentials_with).
2. Add a `firebase-messaging-sw.js` file to the root of the domain. The file can be empty if the app does not need push notifications in the background.
3. Pass the VAPID public key to the call that registers the app. With the Installation ID flow of version 9 that is `register({ vapidKey: 'YOUR_VAPID_KEY' })`. With the token flow it is `getToken({ vapidKey: 'YOUR_VAPID_KEY' })`. Never use `register()` together with `getToken()` on the Web.

## Usage

Version 9 with the Installation ID flow:

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

await FirebaseMessaging.addListener('registered', (event) => {
  // Send event.installationId to the server of the app.
  console.log('registered', event.installationId);
});
await FirebaseMessaging.addListener('unregistered', (event) => {
  // Remove event.installationId from the server of the app.
  console.log('unregistered', event.installationId);
});
await FirebaseMessaging.addListener('notificationReceived', (event) => {
  console.log('notificationReceived', event);
});
await FirebaseMessaging.addListener('notificationActionPerformed', (event) => {
  console.log('notificationActionPerformed', event);
});

await FirebaseMessaging.requestPermissions();
await FirebaseMessaging.register();

// For example after sign-out:
await FirebaseMessaging.unregister();
```

The token flow, with version 8 and older or with version 9 while the switch is off:

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

await FirebaseMessaging.requestPermissions();
const { token } = await FirebaseMessaging.getToken();

await FirebaseMessaging.addListener('tokenReceived', (event) => {
  console.log('tokenReceived', event.token);
});
await FirebaseMessaging.addListener('notificationReceived', (event) => {
  console.log('notificationReceived', event);
});
await FirebaseMessaging.addListener('notificationActionPerformed', (event) => {
  console.log('notificationActionPerformed', event);
});
```

Topics, with both flows. Android and iOS only:

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

await FirebaseMessaging.subscribeToTopic({ topic: 'news' });
await FirebaseMessaging.unsubscribeFromTopic({ topic: 'news' });
```

Version 9, iOS only. Tell iOS when the app has finished handling a silent push notification, so that iOS can suspend the app again. The call is optional. If the app never calls it, the plugin tells iOS itself, 25 seconds after the notification was received. Add the lines to the `notificationReceived` listener that the app already has:

```typescript
import { Capacitor } from '@capacitor/core';
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

await FirebaseMessaging.addListener('notificationReceived', async (event) => {
  // Await the work of the app for this notification first.
  const id = event.notification.id;
  if (Capacitor.getPlatform() === 'ios' && id) {
    await FirebaseMessaging.completeNotification({ id });
  }
});
```

## Notes

- `register()` does not return the FID. The FID comes with the `registered` event. The event is emitted after every successful `register()` call, also if the FID has not changed. Send the FID to the server of the app and remove an FCM token that the server stored for this app instance.
- `register()` does not change FCM auto-init. On the Web, and on Android and iOS while auto-init is off, the app instance only registers when `register()` is called. Call it at every app start then.
- `unregister()` stops push notifications for the app instance, for example after sign-out. The `unregistered` event has the FID that is no longer active. While auto-init is on, the SDK may register the app instance again, for example at the next app start.
- Subscribe to the topics again when the FID changes.
- On the Web, `register()` requests the notification permission if it is not granted or denied yet. It rejects if the permission is denied.
- `getToken()` also turns FCM auto-init on again. `deleteToken()` stops push notifications for the device, for example after sign-out.
- `subscribeToTopic()` / `unsubscribeFromTopic()` are Android/iOS only.
- With version 9 on Android, `subscribeToTopic()`, `unsubscribeFromTopic()` and `deleteToken()` wait for the Firebase SDK, as on iOS. They resolve when the operation is done and reject when it fails. Without a network connection a topic call waits and the SDK tries again later, so do not let the start of the app wait for it. On a device without Google Play services a topic call never returns. Call `isAvailable()` first. With version 8 these calls resolved at once on Android.
- Version 9 has `isAvailable()`. On Android it resolves with `isAvailable: false` if Google Play services is missing, outdated, disabled or being updated. On iOS it always resolves with `true`. On the Web it resolves with `false` if the browser lacks an API or blocks the storage that FCM needs. Call it before the app registers or subscribes. `isSupported()` is deprecated in version 9 and always returns `true` on Android and iOS. With version 8 there is no `isAvailable()`, use `isSupported()` there.
- `getDeliveredNotifications()`, `removeDeliveredNotifications()` and `removeAllDeliveredNotifications()` are Android/iOS only.
- Version 9 with the Installation ID flow and callable functions (`@capacitor-firebase/functions`): on Android, a callable function no longer receives an FCM registration token (`instanceIdToken`). On the Web, a call of a callable function can stop the delivery of messages to the FID, because the Firebase JavaScript SDK then requests an FCM registration token on its own. See https://github.com/firebase/firebase-js-sdk/issues/10135. Tell the user if the app uses both on the Web.
- The `tokenReceived` and `notificationActionPerformed` listeners are Android/iOS only. The `apnsTokenReceived` listener is iOS only. On Android and iOS, `registered` and `unregistered` are only emitted while the switch is on.
- With the app in the background, `notificationReceived` is only called for data push notifications on Android and for silent push notifications on iOS.
- `completeNotification()` exists since version 9 and is iOS only. On Android and the Web it rejects with `UNIMPLEMENTED`, so keep the platform check. It takes the `id` of the notification from the `notificationReceived` listener. It resolves without effect if no notification with this `id` waits to be completed.
- Notification channels (`createChannel()`, `deleteChannel()`, `listChannels()`) are Android only. With version 8 they need Android SDK 26 or newer.
- On Android, `checkPermissions()` / `requestPermissions()` only needed on Android 13+.
- For a full push notification setup, use the `capacitor-push-notifications` skill.
