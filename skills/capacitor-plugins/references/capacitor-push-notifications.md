# Push Notifications

Native push notifications via FCM (Android) and APNs (iOS).

**Package:** `@capacitor/push-notifications`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/push-notifications

This plugin returns the APNs token on iOS and the FCM token on Android. To reach iOS devices through Firebase Cloud Messaging too, or to support the Web, use `@capacitor-firebase/messaging` (see [firebase-messaging.md](firebase-messaging.md)) and the `capacitor-push-notifications` skill. Its version 9 registers a device with a Firebase Installation ID. The FCM token is deprecated there and is the only way in older versions. Do not install both plugins.

## Installation

```bash
npm install @capacitor/push-notifications@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Configuration

### iOS

1. The app needs the **Push Notifications** capability. It is the `aps-environment` key in the entitlements file of the app. Add the key by the rule in [ios-entitlements.md](ios-entitlements.md):

```xml
<key>aps-environment</key>
<string>development</string>
```

2. Add both methods to `ios/App/App/AppDelegate.swift`:

```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
  NotificationCenter.default.post(name: .capacitorDidRegisterForRemoteNotifications, object: deviceToken)
}

func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
  NotificationCenter.default.post(name: .capacitorDidFailToRegisterForRemoteNotifications, object: error)
}
```

The two methods go into `AppDelegate.swift` in every Capacitor version. In a Capacitor 9 project the app starts from `ios/App/App/App.swift`, and that file attaches the `AppDelegate`. Never add the methods to `App.swift`.

### Android

- The plugin uses the Firebase Cloud Messaging SDK. The user must create a Firebase project and register the app. Then place the `google-services.json` file at `android/app/google-services.json`. No Firebase SDK and no manifest entry must be added by hand.
- Android 13+: `checkPermissions()` / `requestPermissions()`.
- Optional. To change the version of `com.google.firebase:firebase-messaging`, set `firebaseMessagingVersion` in `android/variables.gradle` (default: `25.0.1`).
- Notification icon inside the `<application>` tag of `android/app/src/main/AndroidManifest.xml` (white on transparent). Replace `push_icon_name` with the name of the icon resource:

```xml
<meta-data android:name="com.google.firebase.messaging.default_notification_icon" android:resource="@mipmap/push_icon_name" />
```

- Optional. Default notification channel inside the `<application>` tag. The channel must also be created in code with `createChannel()`:

```xml
<meta-data
    android:name="com.google.firebase.messaging.default_notification_channel_id"
    android:value="@string/default_notification_channel_id" />
```

### Capacitor Config

Sets how a push notification is shown while the app is in the foreground. In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "PushNotifications": {
      "presentationOptions": ["badge", "sound", "banner", "list"]
    }
  }
}
```

- `presentationOptions` (string[]): `badge` (iOS only), `sound`, `banner`, `list` and `alert`. An empty array shows nothing.
- `alert` on iOS: plugin version 9 no longer supports it. Use `banner` and `list`. If an older configuration has `alert`, replace it with `banner` and `list` when the project moves to Capacitor 9. In plugin version 8 and older, `alert` is deprecated on iOS and still works.
- `alert` on Android: it still works. `banner` and `list` behave like `alert` there.

## Usage

```typescript
import { PushNotifications } from '@capacitor/push-notifications';

await PushNotifications.addListener('registration', (token) => {
  console.log('FCM/APNs token:', token.value);
});

await PushNotifications.addListener('registrationError', (err) => {
  console.error('Registration error:', err.error);
});

await PushNotifications.addListener('pushNotificationReceived', (notification) => {
  console.log('Received:', notification.title, notification.body);
});

await PushNotifications.addListener('pushNotificationActionPerformed', (action) => {
  console.log('Action:', action.actionId);
});

let permission = await PushNotifications.checkPermissions();
if (permission.receive === 'prompt') {
  permission = await PushNotifications.requestPermissions();
}
if (permission.receive === 'granted') {
  await PushNotifications.register();
}
```

## Notes

- Add the listeners before `register()` is called.
- On iOS, the token of the `registration` event is the APNs token. On Android it is the FCM token.
- The official guide https://capacitorjs.com/docs/guides/push-notifications-firebase adds the Firebase SDK to the iOS app by hand to get an FCM token on iOS. In a Capacitor 9 project that guide has one more step: it turns off Firebase method swizzling with the key `FirebaseAppDelegateProxyEnabled` in `ios/App/App/Info.plist`. Without it the `registration` event can stay away without an error. Follow the section "Disable Firebase method swizzling (Capacitor 9)" of the guide when the app uses that setup. This step belongs to `@capacitor/push-notifications` with that guide. For `@capacitor-firebase/messaging`, follow the README of that plugin.
- iOS does not support silent/background push via this plugin.
- Android won't trigger callbacks for data-only notifications if app is killed.
- `createChannel()`, `deleteChannel()` and `listChannels()` are Android only (Android 8, SDK 26, or newer).
- `unregister()` deletes the Firebase token on Android and unregisters APNs on iOS.
