# Intercom

Unofficial Capacitor plugin for the Intercom live chat and customer support platform.

**Package:** `@capawesome/capacitor-intercom`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/intercom.md

## Installation

```bash
npm install @capawesome/capacitor-intercom@0.2 @intercom/messenger-js-sdk@0.0.20
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

Keep the version of `@intercom/messenger-js-sdk`. The plugin only accepts version 0.0.20 (`^0.0.20`).

Requires an active [Intercom](https://www.intercom.com/) account. The **App ID** and the platform-specific **API keys** are in the Intercom dashboard under **Settings → Installation**.

## Configuration

### Android

#### Push Notifications

Delivered through Firebase Cloud Messaging. The plugin uses the base SDK of Intercom (`io.intercom.android:intercom-sdk-base`), so the app forwards the push token and incoming messages itself. Forward the FCM token and incoming messages from JavaScript. Forward the FCM token on Android only. On iOS, Intercom needs the APNs device token (see below):

```typescript
import { Capacitor } from '@capacitor/core';
import { FirebaseMessaging } from '@capacitor-firebase/messaging';
import { Intercom } from '@capawesome/capacitor-intercom';

if (Capacitor.getPlatform() === 'android') {
  // Forward a new FCM token.
  await FirebaseMessaging.addListener('tokenReceived', async ({ token }) => {
    await Intercom.sendPushTokenToIntercom({ token });
  });

  // Forward the current FCM token at every app start.
  const { token } = await FirebaseMessaging.getToken();
  await Intercom.sendPushTokenToIntercom({ token });
}

FirebaseMessaging.addListener('notificationReceived', async ({ notification }) => {
  const data = notification.data ?? {};
  const { intercom } = await Intercom.isIntercomPushNotification({ data });
  if (intercom) {
    await Intercom.handlePushNotification({ data });
  }
});
```

The `tokenReceived` event is only emitted for a new token. So also send the token of `getToken()` at every app start.

On Android, `sendPushTokenToIntercom()` takes the FCM registration token. Version 9 of `@capacitor-firebase/messaging` deprecates `getToken()` and `tokenReceived`, but both still work while its Installation ID switch is off. In an app that sends its push token to Intercom, keep that switch off: do not add the `firebase_messaging_installation_id_enabled` entry to `android/app/src/main/AndroidManifest.xml`. With the switch on, `getToken()` rejects and `tokenReceived` is no longer emitted.

If the switch is already on, stop. The commands under "Registration: Installation ID or FCM token" in [firebase-messaging.md](firebase-messaging.md) show whether it is on. The app then uses the Installation ID flow, and its server sends to Firebase Installation IDs. Never turn the switch off on your own. Tell the user that the push notifications of Intercom on Android need the FCM token, and that the app cannot read this token while the switch is on. Ask how to go on: leave out the push notifications of Intercom on Android, or move the app and its server back to the token flow. On iOS the switch does not matter for Intercom, because Intercom takes the APNs device token there.

### iOS

#### Swift Package Manager

This plugin supports Swift Package Manager only. If `ios/App/Podfile` exists, the project uses CocoaPods and must move to Swift Package Manager first with the skill `capacitor-app-spm-migration`.

#### Info.plist

To manage push notifications yourself (and coexist with other push plugins), disable Intercom's automatic push integration in `ios/App/App/Info.plist`:

```xml
<key>IntercomAutoIntegratePushNotifications</key>
<false/>
```

#### Push Notifications

1. The app needs the **Push Notifications** capability. It is the `aps-environment` key with the value `development` in the entitlements file of the app. Add the key by the rule in [ios-entitlements.md](ios-entitlements.md).
2. Register for remote notifications with the push plugin that the app already has. Check `package.json` for `@capacitor-firebase/messaging` and `@capacitor/push-notifications`. An app has only one of the two. Never install `@capacitor/push-notifications` next to `@capacitor-firebase/messaging`.
3. Forward the APNs device token as a hexadecimal string. The code depends on the push plugin of the app.

With `@capacitor-firebase/messaging`, use its `apnsTokenReceived` event. The event is iOS only and needs version 8.2.0 or newer of that plugin. It also needs the `AppDelegate.swift` methods of [firebase-messaging.md](firebase-messaging.md):

```typescript
import { FirebaseMessaging } from '@capacitor-firebase/messaging';
import { Intercom } from '@capawesome/capacitor-intercom';

await FirebaseMessaging.addListener('apnsTokenReceived', async ({ token }) => {
  await Intercom.sendPushTokenToIntercom({ token });
});
```

With `@capacitor/push-notifications`:

```typescript
import { PushNotifications } from '@capacitor/push-notifications';
import { Intercom } from '@capawesome/capacitor-intercom';

PushNotifications.addListener('registration', async ({ value }) => {
  await Intercom.sendPushTokenToIntercom({ token: value });
});
```

### Web

The Messenger is loaded from Intercom's CDN at runtime. Allow `https://widget.intercom.io`, `https://js.intercomcdn.com`, and `wss://*.intercom.io` in your Content Security Policy.

## Usage

### Initialize

```typescript
import { Intercom } from '@capawesome/capacitor-intercom';

await Intercom.initialize({
  appId: 'YOUR_APP_ID',
  androidApiKey: 'YOUR_ANDROID_API_KEY',
  iosApiKey: 'YOUR_IOS_API_KEY',
});
```

### Log in and update a user

```typescript
import { Intercom } from '@capawesome/capacitor-intercom';

await Intercom.setUserHash({ userHash: 'YOUR_HMAC_HASH' });
await Intercom.loginUser({ userId: 'jane-doe', email: 'jane.doe@example.com' });

await Intercom.updateUser({
  name: 'Jane Doe',
  customAttributes: { plan: 'pro' },
  companies: [{ id: 'capawesome', name: 'Capawesome', plan: 'enterprise' }],
});

await Intercom.logout();
```

### Present the Messenger and content

```typescript
import { Intercom } from '@capawesome/capacitor-intercom';

await Intercom.present({ space: 'home' });
await Intercom.presentContent({ type: 'article', id: '123456' });
await Intercom.presentMessageComposer({ initialMessage: 'I need help with…' });
await Intercom.hide();
```

### Unread conversation count

```typescript
import { Intercom } from '@capawesome/capacitor-intercom';

await Intercom.addListener('unreadConversationCountChange', ({ count }) => {
  console.log('Unread conversations:', count);
});

const { count } = await Intercom.getUnreadConversationCount();
```

## Notes

- `initialize(...)` must be called before every other method.
- Identity verification: generate the user hash (HMAC) or JWT on your backend and call `setUserHash(...)` / `setUserJwt(...)` **before** logging in the user. Never ship the secret key in the app.
- Spaces (`present`): `home`, `messages`, `help-center`, `tickets`. Content types (`presentContent`): `article`, `carousel`, `conversation`, `help-center-collections`, `survey`. `help-center-collections` takes `ids`, the others take `id`.
- More methods: `logEvent(...)` and `setInAppMessagesVisible(...)`.
- The deprecated `register*` login methods are intentionally not exposed — use `loginUser(...)` and `loginUnidentifiedUser(...)`.
- Android and iOS only: `handlePushNotification(...)`, `isIntercomPushNotification(...)`, `sendPushTokenToIntercom(...)`, `setBottomPadding(...)`, and the `carousel` and `help-center-collections` content types.
- `messengerShown` / `messengerHidden` are not emitted on Android (the SDK exposes no visibility hook).
- `setBottomPadding(...)` uses pixels on Android and points on iOS.
- On the web, the launcher is visible right after `initialize(...)` — call `setLauncherVisible({ visible: false })` to match the mobile behavior. `getUnreadConversationCount()` returns the last value received from the change event there.
- This project is not affiliated with Intercom Inc.
