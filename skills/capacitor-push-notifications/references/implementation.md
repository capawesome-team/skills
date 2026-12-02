# Push Notification Implementation

API reference: https://capawesome.io/docs/sdks/capacitor/firebase/cloud-messaging/

## Platform Support

| API | Android | iOS | Web |
| --- | ------- | --- | --- |
| `checkPermissions()`, `requestPermissions()` | Yes | Yes | Yes |
| `isSupported()` | Always `true` | Always `true` | Yes |
| `getToken(...)`, `deleteToken()` | Yes | Yes | Yes |
| `notificationReceived` listener | Yes | Yes | Yes |
| `notificationActionPerformed` listener | Yes | Yes | No |
| `tokenReceived` listener | Yes | Yes | No |
| `apnsTokenReceived` listener (plugin 8.2.0+) | No | Yes | No |
| `subscribeToTopic(...)`, `unsubscribeFromTopic(...)` | Yes | Yes | No |
| `getDeliveredNotifications()`, `removeDeliveredNotifications(...)`, `removeAllDeliveredNotifications()` | Yes | Yes | No |
| `createChannel(...)`, `deleteChannel(...)`, `listChannels()` | SDK 26+ | No | No |

## Core Implementation

### Request Permissions

Request notification permissions before retrieving the FCM token. On Android 12 and below, permissions are granted by default, so the methods only need to be called on Android 13+. On Android 13+ and iOS, the user must explicitly grant permission.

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

### Get FCM Token

Register the app to receive push notifications and retrieve the FCM token. An FCM token belongs to one app installation. Send it to the backend to target this device with push notifications. The token can change over time, so request it on every app start and sync it to the backend.

```typescript
const getToken = async (): Promise<string> => {
  const { token } = await FirebaseMessaging.getToken();
  return token;
};
```

On **Web**, pass the VAPID key and service worker registration (see `references/web-setup.md`).

`getToken()` also enables FCM auto initialization again if it was disabled.

### Delete FCM Token

Delete the FCM token and unregister the app to stop receiving push notifications. Call this when the user signs out:

```typescript
const deleteToken = async (): Promise<void> => {
  await FirebaseMessaging.deleteToken();
};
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
- **Background on iOS**: only for silent push notifications (messages with the `content-available` key).

Fields of `event.notification`: `id`, `title`, `body`, `data`, plus `clickAction`, `link` and `tag` on Android, `subtitle` on iOS, and `image` on the Web. `notificationActionPerformed` also carries `actionId` and, on iOS, `inputValue`.

### Listen for Token Refresh

The FCM token can change over time. Listen for updates and send the new token to your backend. Android and iOS only:

```typescript
await FirebaseMessaging.addListener('tokenReceived', (event) => {
  console.log('New FCM token:', event.token);
  // Send event.token to your backend
});
```

### Remove All Listeners

```typescript
await FirebaseMessaging.removeAllListeners();
```

## Complete Setup Example

A typical initialization flow combining the core methods:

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

## Optional Features

### Topic Subscriptions (Android/iOS Only)

Subscribe to a topic to receive messages sent to that topic without managing individual device tokens:

```typescript
await FirebaseMessaging.subscribeToTopic({ topic: 'news' });
await FirebaseMessaging.unsubscribeFromTopic({ topic: 'news' });
```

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
