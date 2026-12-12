# Web Configuration

The Firebase web app and the VAPID key are created in `references/firebase-setup.md`.

## Initialize Firebase

Firebase must be initialized on the web platform. Add initialization code to the app's entry point (e.g., `main.ts`, `app.component.ts`, or equivalent):

```typescript
import { Capacitor } from '@capacitor/core';
import { initializeApp } from 'firebase/app';

const firebaseConfig = {
  apiKey: '<YOUR_API_KEY>',
  authDomain: '<YOUR_AUTH_DOMAIN>',
  projectId: '<YOUR_PROJECT_ID>',
  storageBucket: '<YOUR_STORAGE_BUCKET>',
  messagingSenderId: '<YOUR_MESSAGING_SENDER_ID>',
  appId: '<YOUR_APP_ID>',
};

// Only initialize Firebase on web — native platforms use google-services.json / GoogleService-Info.plist
if (!Capacitor.isNativePlatform()) {
  initializeApp(firebaseConfig);
}
```

The Firebase config values come from the Firebase console under **Project settings** > **General** > **Your apps** > **Web app**. Ask the user for them. On Android and iOS the plugin uses the native Firebase SDKs, so the JavaScript SDK must not be initialized there.

## Service Worker

Create a file `firebase-messaging-sw.js` in the public root of the project, so that it is served from the root of the domain:

- **Angular**: `src/firebase-messaging-sw.js` and add to the `assets` array in `angular.json`:
  ```diff
   "assets": [
  +    "src/firebase-messaging-sw.js"
   ]
  ```

- **Vite / React / Vue**: `public/firebase-messaging-sw.js` (no config change needed — files in `public/` are served from root).

- **Next.js**: `public/firebase-messaging-sw.js`.

### Minimal Service Worker (Foreground Only)

If the user does not want to receive push notifications in the background, the file can be empty:

```javascript
// firebase-messaging-sw.js
// Empty file — required for FCM web SDK initialization.
```

### Background Notification Support

If the user needs background notifications, populate the service worker. Replace `<FIREBASE_VERSION>` with the installed version of the `firebase` package. Read it from `node_modules/firebase/package.json`:

```javascript
// firebase-messaging-sw.js
importScripts('https://www.gstatic.com/firebasejs/<FIREBASE_VERSION>/firebase-app-compat.js');
importScripts('https://www.gstatic.com/firebasejs/<FIREBASE_VERSION>/firebase-messaging-compat.js');

firebase.initializeApp({
  apiKey: '<YOUR_API_KEY>',
  authDomain: '<YOUR_AUTH_DOMAIN>',
  projectId: '<YOUR_PROJECT_ID>',
  storageBucket: '<YOUR_STORAGE_BUCKET>',
  messagingSenderId: '<YOUR_MESSAGING_SENDER_ID>',
  appId: '<YOUR_APP_ID>',
});

const messaging = firebase.messaging();
```

Replace the config values with the same Firebase config used in the main app.

## VAPID Key

The VAPID key (generated in `references/firebase-setup.md`) is required when the app registers on the Web. Pass it as an option, together with the service worker registration. Which method takes the options depends on the flow that Step 1 of `SKILL.md` recorded. The Web has no native switch, so the code alone decides the flow. Never use `register()` together with `getToken()` on the Web.

### Installation ID Flow (Plugin Version 9)

Pass the options to `register()`. The Firebase Installation ID arrives in the `registered` event (see `references/implementation.md`):

```typescript
import { Capacitor } from '@capacitor/core';
import { FirebaseMessaging } from '@capacitor-firebase/messaging';
import type { RegisterOptions } from '@capacitor-firebase/messaging';

const register = async () => {
  const options: RegisterOptions = {};
  if (Capacitor.getPlatform() === 'web') {
    options.vapidKey = '<YOUR_VAPID_KEY>';
    options.serviceWorkerRegistration = await navigator.serviceWorker.register(
      'firebase-messaging-sw.js'
    );
  }
  await FirebaseMessaging.register(options);
};
```

On the Web, `register()` asks for the notification permission if it was not granted or denied yet. It rejects if the permission is denied. The app instance registers only when the app calls `register()`, so call it at every app start.

### Token Flow

Use this in a Capacitor 6, 7 or 8 project, and in a Capacitor 9 app on the token flow. `getToken()` and `GetTokenOptions` are deprecated in plugin version 9 and still work. Pass the options to `getToken()`:

```typescript
import { Capacitor } from '@capacitor/core';
import { FirebaseMessaging } from '@capacitor-firebase/messaging';
import type { GetTokenOptions } from '@capacitor-firebase/messaging';

const getToken = async () => {
  const options: GetTokenOptions = {};
  if (Capacitor.getPlatform() === 'web') {
    options.vapidKey = '<YOUR_VAPID_KEY>';
    options.serviceWorkerRegistration = await navigator.serviceWorker.register(
      'firebase-messaging-sw.js'
    );
  }
  const { token } = await FirebaseMessaging.getToken(options);
  return token;
};
```

In both flows the two options are only used on the Web. If `serviceWorkerRegistration` is not passed, a `firebase-messaging-sw.js` file must exist at the root location.

## Check Browser Support

Not every browser supports the APIs that push messaging needs. Check before asking for permission:

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';

const { isAvailable } = await FirebaseMessaging.isAvailable();
```

`isAvailable()` exists since plugin version 9. On the Web it resolves with `false` if the browser does not have all the APIs or blocks the storage that Firebase Cloud Messaging needs. On Android it resolves with `false` if Google Play services is missing, outdated, disabled or being updated. On iOS it always resolves with `true`.

With plugin version 8 and older, use `isSupported()` in the same way. It is deprecated in plugin version 9 and always returns `true` on Android and iOS.

## Show a Notification While the Tab Is Not Focused

On the Web, the `notificationActionPerformed` and `tokenReceived` listeners do not exist. When the browser tab of the app is not focused, the service worker posts a `message` event. Use the Notification Web API to show it:

```typescript
import { Capacitor } from '@capacitor/core';

if (Capacitor.getPlatform() === 'web') {
  navigator.serviceWorker.addEventListener('message', (event: any) => {
    const notification = new Notification(event.data.notification.title, {
      body: event.data.notification.body,
    });
    notification.onclick = () => {
      // Handle the click, for example navigate to a page
    };
  });
}
```

## Methods That Do Not Exist on the Web

These methods reject on the Web. The error code is `UNIMPLEMENTED` since plugin version 8 and `UNAVAILABLE` in older versions: `getDeliveredNotifications()`, `removeDeliveredNotifications(...)`, `removeAllDeliveredNotifications()`, `subscribeToTopic(...)`, `unsubscribeFromTopic(...)`, `createChannel(...)`, `deleteChannel(...)`, `listChannels()`. Call them only when `Capacitor.isNativePlatform()` returns `true`.
