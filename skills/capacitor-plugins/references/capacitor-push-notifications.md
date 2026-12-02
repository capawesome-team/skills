# Push Notifications

Native push notifications via FCM (Android) and APNs (iOS).

**Package:** `@capacitor/push-notifications`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/push-notifications

This plugin returns the APNs token on iOS and the FCM token on Android. To get an FCM token on iOS too, or to support the Web, use `@capacitor-firebase/messaging` (see [firebase-messaging.md](firebase-messaging.md)) and the `capacitor-push-notifications` skill. Do not install both plugins.

## Installation

```bash
npm install @capacitor/push-notifications@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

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

- `presentationOptions` (string[]): `badge` (iOS only), `sound`, `banner`, `list` and `alert`. `alert` is deprecated on iOS. Use `banner` and `list` there. On Android, `banner` and `list` behave like `alert`. An empty array shows nothing.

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
- iOS does not support silent/background push via this plugin.
- Android won't trigger callbacks for data-only notifications if app is killed.
- `createChannel()`, `deleteChannel()` and `listChannels()` are Android only (Android 8, SDK 26, or newer).
- `unregister()` deletes the Firebase token on Android and unregisters APNs on iOS.
