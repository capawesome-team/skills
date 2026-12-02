# Firebase Messaging

Unofficial Capacitor plugin for Firebase Cloud Messaging. Push notifications, topic subscriptions, channels.

**Package:** `@capacitor-firebase/messaging`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/cloud-messaging/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/messaging firebase@12
npx cap sync
```

## Configuration

### Android

Optional. To change the version of `com.google.firebase:firebase-messaging`, set `firebaseMessagingVersion` in `android/variables.gradle` (default: `25.0.1`).

Add the notification icon inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml`. Replace `push_icon_name` with the name of the icon resource. The icon should be white pixels on a transparent background. Without this entry Android uses the app icon, which often shows as a white square.

```xml
<meta-data android:name="com.google.firebase.messaging.default_notification_icon" android:resource="@mipmap/push_icon_name" />
```

Optional. To prevent automatic token generation, add this inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data
    android:name="firebase_messaging_auto_init_enabled"
    android:value="false" />
<meta-data
    android:name="firebase_analytics_collection_enabled"
    android:value="false" />
```

### iOS

Must NOT have `@capacitor/push-notifications` or another push notification plugin installed at the same time.

The app needs the **Push Notifications** capability. It is the `aps-environment` key in the entitlements file of the app. Add the key by the rule in [ios-entitlements.md](ios-entitlements.md):

```xml
<key>aps-environment</key>
<string>development</string>
```

The user must upload the APNs certificate or the APNs auth key to Firebase. See [Upload the APNS Certificate or Key to Firebase](https://capacitorjs.com/docs/guides/push-notifications-firebase#upload-the-apns-certificate-or-key-to-firebase).

Add to `ios/App/App/AppDelegate.swift`:

```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
  NotificationCenter.default.post(name: .capacitorDidRegisterForRemoteNotifications, object: deviceToken)
}

func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
  NotificationCenter.default.post(name: .capacitorDidFailToRegisterForRemoteNotifications, object: error)
}

func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
  NotificationCenter.default.post(name: Notification.Name.init("didReceiveRemoteNotification"), object: completionHandler, userInfo: userInfo)
}
```

These three methods stay in `AppDelegate.swift`, also in an app with the UIScene lifecycle.

Only if `@capacitor-firebase/authentication` is also installed: the URL of a sign-in redirect must reach Firebase Authentication. The file that gets a URL open depends on the lifecycle of the app. Check it:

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

Optional. To prevent automatic token generation, set `FirebaseMessagingAutoInitEnabled` to `NO` in `ios/App/App/Info.plist`:

```xml
<key>FirebaseMessagingAutoInitEnabled</key>
<false/>
```

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/messaging": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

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
3. Pass the VAPID public key to `getToken({ vapidKey: 'YOUR_VAPID_KEY' })`.

## Usage

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

await FirebaseMessaging.requestPermissions();
const { token } = await FirebaseMessaging.getToken();

await FirebaseMessaging.subscribeToTopic({ topic: 'news' });

await FirebaseMessaging.addListener('notificationReceived', (event) => {
  console.log('notificationReceived', event);
});
await FirebaseMessaging.addListener('notificationActionPerformed', (event) => {
  console.log('notificationActionPerformed', event);
});
```

## Notes

- `subscribeToTopic()` / `unsubscribeFromTopic()` are Android/iOS only.
- The `tokenReceived` and `notificationActionPerformed` listeners are Android/iOS only. The `apnsTokenReceived` listener is iOS only.
- With the app in the background, `notificationReceived` is only called for data push notifications on Android and for silent push notifications on iOS.
- Notification channels (`createChannel()`, `deleteChannel()`, `listChannels()`) are Android SDK 26+ only.
- On Android, `checkPermissions()` / `requestPermissions()` only needed on Android 13+.
- `deleteToken()` stops push notifications for the device, for example after sign-out.
- For a full push notification setup, use the `capacitor-push-notifications` skill.
