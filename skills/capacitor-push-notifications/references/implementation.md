# Push Notification Implementation

API reference: https://capawesome.io/docs/sdks/capacitor/firebase/cloud-messaging.md

## Platform Support

| API | Android | iOS | Web |
| --- | ------- | --- | --- |
| `checkPermissions()`, `requestPermissions()` | Yes | Yes | Yes |
| `isAvailable()` (plugin 9.0.0+) | `false` if Google Play services is missing, outdated, disabled or being updated | Always `true` | `false` if the browser lacks an API or blocks the storage that FCM needs |
| `isSupported()` (deprecated in plugin 9) | Always `true` | Always `true` | Yes |
| `register(...)`, `unregister()` (plugin 9.0.0+) | With the switch on | With the switch on | Yes |
| `registered` and `unregistered` listeners (plugin 9.0.0+) | With the switch on | With the switch on | Yes |
| `getToken(...)`, `deleteToken()` (deprecated in plugin 9) | With the switch off | With the switch off | Yes |
| `tokenReceived` listener (deprecated in plugin 9) | With the switch off | With the switch off | No |
| `notificationReceived` listener | Yes | Yes | Yes |
| `notificationActionPerformed` listener | Yes | Yes | No |
| `apnsTokenReceived` listener (plugin 8.2.0+) | No | Yes | No |
| `completeNotification(...)` (plugin 9.0.0+) | No | Yes | No |
| `subscribeToTopic(...)`, `unsubscribeFromTopic(...)` | Yes | Yes | No |
| `getDeliveredNotifications()`, `removeDeliveredNotifications(...)`, `removeAllDeliveredNotifications()` | Yes | Yes | No |
| `createChannel(...)`, `deleteChannel(...)`, `listChannels()` | SDK 26+ | No | No |

"The switch" is the native switch for Firebase Installation IDs of plugin version 9. See `references/android-setup.md` and `references/ios-setup.md`. Plugin version 8 and older have no switch and only the token API.

## Choose the Registration Flow

Step 1 of `SKILL.md` records the flow. It detects what the project has and asks the user when nothing is set up yet. Use the code of that flow only.

| Project | Flow | Section |
| ------- | ---- | ------- |
| Capacitor 9, the switch is on, or the user chose Installation IDs for a new setup | Installation ID flow | "Installation ID Flow (Plugin Version 9)" |
| Capacitor 9, the app stays on tokens (the switch is off and the code uses `getToken()`), or the user chose tokens for a new setup | Token flow | "Token Flow" |
| Capacitor 6, 7 or 8 | Token flow | "Token Flow" |

Never mix the two flows in one app. On the Web, never use `register()` together with `getToken()`.

## Core Implementation

### Request Permissions

Request notification permissions before the app registers. On Android 12 and below, permissions are granted by default, so the methods only need to be called on Android 13+. On Android 13+ and iOS, the user must explicitly grant permission.

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

const requestPermissions = async (): Promise<boolean> => {
  const result = await FirebaseMessaging.requestPermissions();
  return result.receive === 'granted';
};
```

### Check Permissions

Check current permission status without prompting:

```typescript
const checkPermissions = async (): Promise<string> => {
  const result = await FirebaseMessaging.checkPermissions();
  return result.receive; // 'prompt' | 'prompt-with-rationale' | 'granted' | 'denied'
};
```

### Installation ID Flow (Plugin Version 9)

`register()` registers the app instance with FCM using its Firebase Installation ID (FID). On Android and iOS the switch for Firebase Installation IDs must be on. Otherwise `register()` rejects.

`register()` does not return the FID. The FID arrives in the `registered` event. Add the listener first, then call `register()`:

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

const addRegistrationListeners = async (): Promise<void> => {
  await FirebaseMessaging.addListener('registered', (event) => {
    console.log('Firebase Installation ID:', event.installationId);
    // Send event.installationId to your backend
  });
  await FirebaseMessaging.addListener('unregistered', (event) => {
    console.log('No longer registered:', event.installationId);
    // Remove event.installationId from your backend
  });
};

const register = async (): Promise<void> => {
  await FirebaseMessaging.register();
};
```

On **Web**, pass the VAPID key and the service worker registration to `register()` (see `references/web-setup.md`). There `register()` asks for the notification permission if it was not granted or denied yet, and rejects if the permission is denied.

Things to know:

- The `registered` event is emitted after every successful `register()` call, also when the FID has not changed. The backend must accept the same FID again without creating a second entry.
- The FID can change. The new FID arrives in the `registered` event. Subscribe to the topics of the app again when the FID changes.
- The backend sends a message to the FID with the `fid` field of the FCM HTTP v1 API. When the backend gets an FID, it removes any FCM token that it stored for this app instance before.
- `register()` does not change FCM auto initialization. On the Web, and on Android and iOS while auto initialization is off, the app instance registers only when the app calls `register()`. Call `register()` at every app start.

### Unregister (Installation ID Flow)

`unregister()` deletes the registration of the app instance. Call it when the user signs out. On success the `unregistered` event is emitted with the FID that is no longer active:

```typescript
const unregister = async (): Promise<void> => {
  await FirebaseMessaging.unregister();
};
```

While FCM auto initialization is on, the SDK may register the app instance again after `unregister()`, for example at the next app start.

### Token Flow

Use this section in a Capacitor 6, 7 or 8 project, and in a Capacitor 9 app on the token flow.

In plugin version 9, `getToken()`, `deleteToken()` and the `tokenReceived` event are deprecated. They work on Android and iOS only while the switch for Firebase Installation IDs is off. With the switch on, `getToken()` and `deleteToken()` reject and `tokenReceived` is no longer emitted.

#### Get FCM Token

Register the app to receive push notifications and retrieve the FCM token. An FCM token belongs to one app installation. Send it to the backend to target this device with push notifications. The token can change over time, so request it on every app start and sync it to the backend.

```typescript
const getToken = async (): Promise<string> => {
  const { token } = await FirebaseMessaging.getToken();
  return token;
};
```

On **Web**, pass the VAPID key and service worker registration (see `references/web-setup.md`).

`getToken()` also enables FCM auto initialization again if it was disabled.

#### Delete FCM Token

Delete the FCM token and unregister the app to stop receiving push notifications. Call this when the user signs out:

```typescript
const deleteToken = async (): Promise<void> => {
  await FirebaseMessaging.deleteToken();
};
```

On Android with plugin version 9, `deleteToken()` waits for the Firebase SDK. It resolves when the token is deleted and rejects when that fails. Before, it resolved at once.

#### Listen for Token Refresh

The FCM token can change over time. Listen for updates and send the new token to your backend. Android and iOS only:

```typescript
await FirebaseMessaging.addListener('tokenReceived', (event) => {
  console.log('New FCM token:', event.token);
  // Send event.token to your backend
});
```

### Listen for Notifications

```typescript
// Fired when a push notification is received
await FirebaseMessaging.addListener('notificationReceived', (event) => {
  console.log('Notification received:', event.notification);
});

// Fired when the user performs an action on a notification, for example taps it.
// Android and iOS only.
await FirebaseMessaging.addListener('notificationActionPerformed', (event) => {
  console.log('Notification tapped:', event.notification);
  console.log('Action ID:', event.actionId);
});
```

When `notificationReceived` fires:

- **Foreground**: for every push notification, on Android and iOS.
- **Background on Android**: only for data push notifications.
- **Background on iOS**: only for silent push notifications (messages with the `content-available` key). This needs the `remote-notification` background mode and the third `AppDelegate.swift` method of the installed plugin version, see `references/ios-setup.md`.

Fields of `event.notification`: `id`, `title`, `body`, `data`, plus `clickAction`, `link` and `tag` on Android, `subtitle` on iOS, and `image` on the Web. `notificationActionPerformed` also carries `actionId` and, on iOS, `inputValue`.

### Remove All Listeners

```typescript
await FirebaseMessaging.removeAllListeners();
```

## Complete Setup Example

A typical initialization flow combining the core methods. Call it once at every app start. Use the example of the flow that Step 1 of `SKILL.md` recorded.

### Installation ID Flow (Plugin Version 9)

```typescript
import { Capacitor } from '@capacitor/core';
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

const initializePushNotifications = async (): Promise<void> => {
  const { isAvailable } = await FirebaseMessaging.isAvailable();
  if (!isAvailable) {
    console.warn('Push notifications are not available on this device');
    return;
  }

  // Listen for the Firebase Installation ID. Add this before register().
  await FirebaseMessaging.addListener('registered', (event) => {
    console.log('Firebase Installation ID:', event.installationId);
    // TODO: Send event.installationId to backend
  });
  await FirebaseMessaging.addListener('unregistered', (event) => {
    console.log('No longer registered:', event.installationId);
    // TODO: Remove event.installationId from backend
  });

  if (Capacitor.isNativePlatform()) {
    // Listen for notification taps
    await FirebaseMessaging.addListener('notificationActionPerformed', (event) => {
      console.log('Notification tapped:', event.notification);
      // TODO: Navigate based on notification data
    });
  }

  // Listen for incoming notifications
  await FirebaseMessaging.addListener('notificationReceived', (event) => {
    console.log('Notification received:', event.notification);
  });

  // Request permission
  const permissionResult = await FirebaseMessaging.requestPermissions();
  if (permissionResult.receive !== 'granted') {
    console.warn('Push notification permission not granted');
    return;
  }

  // Register. On the Web, pass the options from `references/web-setup.md`.
  await FirebaseMessaging.register();
};
```

### Token Flow

```typescript
import { Capacitor } from '@capacitor/core';
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

const initializePushNotifications = async (): Promise<void> => {
  if (Capacitor.isNativePlatform()) {
    // Listen for token refresh
    await FirebaseMessaging.addListener('tokenReceived', (event) => {
      console.log('Token refreshed:', event.token);
      // TODO: Send token to backend
    });

    // Listen for notification taps
    await FirebaseMessaging.addListener('notificationActionPerformed', (event) => {
      console.log('Notification tapped:', event.notification);
      // TODO: Navigate based on notification data
    });
  }

  // Listen for incoming notifications
  await FirebaseMessaging.addListener('notificationReceived', (event) => {
    console.log('Notification received:', event.notification);
  });

  // Request permission
  const permissionResult = await FirebaseMessaging.requestPermissions();
  if (permissionResult.receive !== 'granted') {
    console.warn('Push notification permission not granted');
    return;
  }

  // Get FCM token. On the Web, pass the options from `references/web-setup.md`.
  const { token } = await FirebaseMessaging.getToken();
  console.log('FCM token:', token);
  // TODO: Send token to backend
};
```

## Move from the Token Flow to the Installation ID Flow

Apply this section only in a Capacitor 9 project, and only when the user wants the app to move from FCM tokens to Firebase Installation IDs. Follow the order. The switch comes last. Once it is on, `getToken()` and `deleteToken()` reject on that platform and `tokenReceived` is no longer emitted.

1. Tell the user what changes on the server, and wait for the user's yes. The server must send to the `fid` field of the FCM HTTP v1 API. It stores the Firebase Installation ID of an app instance and removes the FCM token that it stored for this app instance before.
2. Find every use of the token API. Replace `src` with the folder of the web source code:

   ```bash
   grep -rn "FirebaseMessaging.getToken\|FirebaseMessaging.deleteToken\|tokenReceived\|GetTokenOptions" src
   ```

3. Replace each use. The code is in the section "Installation ID Flow (Plugin Version 9)" under "Core Implementation":

   | Token flow | Installation ID flow |
   | ---------- | -------------------- |
   | `getToken(options)` and the `token` that it returns | `register(options)`. The ID does not come back from the call. It arrives as `event.installationId` in the `registered` listener |
   | `tokenReceived` listener | `registered` listener. Add it before the call to `register()` |
   | `deleteToken()` | `unregister()`, with the `unregistered` listener if the backend must forget the ID |
   | `GetTokenOptions` | `RegisterOptions`. It has the same two options, `vapidKey` and `serviceWorkerRegistration` |

   Where the code sent the token to the backend, send `event.installationId` from the `registered` listener.

4. Run the command of item 2 again. It must print nothing. Never go on while a token call is left.
5. Set the switch on every native platform of the project, in the same change. Follow the section "Enable Firebase Installation IDs (Plugin Version 9)" in `references/android-setup.md` and in `references/ios-setup.md`.
6. Run `npx cap sync` and test with the Firebase Installation ID as the target, see `references/testing.md`.

## Optional Features

### Topic Subscriptions (Android/iOS Only)

Subscribe to a topic to receive messages sent to that topic without managing individual devices:

```typescript
await FirebaseMessaging.subscribeToTopic({ topic: 'news' });
await FirebaseMessaging.unsubscribeFromTopic({ topic: 'news' });
```

The call resolves once the server has confirmed it. On Android this holds since plugin version 9. Before, the call resolved at once on Android, also when the operation failed later.

Things to know for plugin version 9:

- Without a network connection, or while the server cannot be reached, the call waits and the Firebase SDK tries again later. Never let the start of the app wait for a topic call. Do not `await` it in the startup path.
- An invalid topic name rejects with the error of the Firebase SDK.
- On an Android device without Google Play services the call never returns. Call `isAvailable()` first and skip the topic call if it resolves with `false`.
- In the Installation ID flow, subscribe to the topics again when the FID changes.

### Notification Channels (Android SDK 26+ Only)

Create custom notification channels to let users control notification behavior per channel:

```typescript
import { FirebaseMessaging, Importance, Visibility } from '@capacitor-firebase/messaging';

await FirebaseMessaging.createChannel({
  id: 'orders',
  name: 'Order Updates',
  description: 'Notifications about order status changes',
  importance: Importance.High,
  visibility: Visibility.Private,
  sound: 'notification_sound', // file in android/app/src/main/res/raw/
  vibration: true,
  lights: true,
  lightColor: '#FF0000',
});

// Delete a channel
await FirebaseMessaging.deleteChannel({ id: 'orders' });

// List all channels
const { channels } = await FirebaseMessaging.listChannels();
```

Values: `Importance` is `Min` (1), `Low` (2), `Default` (3), `High` (4) or `Max` (5). `Visibility` is `Secret` (-1), `Private` (0) or `Public` (1). A channel with an importance of at least `3` should have a sound. `lightColor` accepts `#RRGGBB` and `#RRGGBBAA`.

### APNs Token (iOS Only)

The `apnsTokenReceived` listener is called when the native APNs token is received. It exists since plugin version 8.2.0:

```typescript
await FirebaseMessaging.addListener('apnsTokenReceived', (event) => {
  console.log('APNs token:', event.token); // uppercase hex-encoded string
});
```

### Complete a Silent Push Notification (iOS Only)

`completeNotification()` exists since plugin version 9.0.0. It tells iOS that the app has finished handling a silent push notification, so that iOS can suspend the app again. Call it at the end of the `notificationReceived` listener, with the `id` of the notification:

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

Things to know:

- Add the lines to the `notificationReceived` listener that the app already has. Never add a second listener for them.
- The call is optional. If the app never calls it, the plugin tells iOS itself, 25 seconds after the notification was received.
- On Android and the Web the call rejects with `UNIMPLEMENTED`. Keep the platform check.
- The call resolves without effect if no notification with this `id` waits to be completed.
- The call needs the `completionHandler` in the third `AppDelegate.swift` method of plugin version 9, see `references/ios-setup.md`. If that method passes `nil`, the call has no effect.

### Delivered Notifications Management (Android/iOS Only)

```typescript
// Get all visible notifications
const { notifications } = await FirebaseMessaging.getDeliveredNotifications();

// Remove specific notifications
await FirebaseMessaging.removeDeliveredNotifications({
  notifications: [{ id: 'notification-id' }],
});

// Remove all notifications
await FirebaseMessaging.removeAllDeliveredNotifications();
```

`getDeliveredNotifications()` and `removeAllDeliveredNotifications()` cover all delivered notifications, including local notifications, and not only FCM notifications. On Android, the `data` field of an FCM notification is not included in the result.
