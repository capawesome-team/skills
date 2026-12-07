# Testing Push Notifications

Every test needs the target of the device. Which one depends on the flow that Step 1 of `SKILL.md` recorded:

| Flow | Target | How to get it |
| ---- | ------ | ------------- |
| Installation ID flow (plugin version 9) | Firebase Installation ID (FID) | Run the app, grant the permission and call `register()`. Copy `event.installationId` of the `registered` event from the log output. |
| Token flow (deprecated in plugin version 9) | FCM token | Run the app, grant the permission and call `getToken()`. Copy the token from the log output. |

## Via Firebase Console

This is the easiest way and needs no server-side code. It needs a signed-in person, so hand these steps to the user:

1. Open the [Firebase console](https://console.firebase.google.com/) and select the project.
2. Open **Messaging**. The Firebase documentation lists it under **DevOps & Engagement** in the sidebar.
3. Create a campaign. For the first message, select **Create your first campaign**, then **Firebase Notification messages**, then **Create**. Otherwise select **New campaign** on the **Campaigns** tab, then **Notifications**.
4. Enter a **Notification title** and **Notification text**.
5. Click **Send test message**.
6. Paste the Firebase Installation ID or the FCM token into the field **Add a Firebase Installation ID or FCM registration token** and confirm the input.
7. Click **Test**.

The notification should appear on the device. If the app is in the foreground, the `notificationReceived` listener fires. If the app is in the background, the system displays the notification and tapping it fires `notificationActionPerformed`.

## Via Firebase Admin SDK (Server-Side)

The Admin SDK needs a service account key. The user generates it in the Firebase console under **Project settings** > **Service accounts** with **Generate new private key**. The key file is a secret. Keep it outside the app project and never commit it.

Install the Firebase Admin SDK on the backend, not in the app project:

```bash
npm install firebase-admin
```

Send a notification. The example is for the Installation ID flow and uses the `fid` field:

```typescript
import { initializeApp, cert } from 'firebase-admin/app';
import { getMessaging } from 'firebase-admin/messaging';

// Initialize with the service account key
initializeApp({
  credential: cert('path/to/serviceAccountKey.json'),
});

const message = {
  notification: {
    title: 'Test Notification',
    body: 'This is a test push notification.',
  },
  fid: '<FIREBASE_INSTALLATION_ID>',
};

const response = await getMessaging().send(message);
console.log('Message sent:', response);
```

In the token flow, replace the `fid` line with `token: '<FCM_DEVICE_TOKEN>',`.

If the installed `firebase-admin` version does not know the `fid` field yet, update the package.

## Via cURL

Send a test notification using the FCM HTTP v1 API. The example is for the Installation ID flow and uses the `fid` field:

```bash
curl -X POST \
  "https://fcm.googleapis.com/v1/projects/<YOUR_PROJECT_ID>/messages:send" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "message": {
      "fid": "<FIREBASE_INSTALLATION_ID>",
      "notification": {
        "title": "Test Notification",
        "body": "This is a test push notification."
      }
    }
  }'
```

In the token flow, replace the `"fid"` line with `"token": "<FCM_DEVICE_TOKEN>",`. The `token` field is deprecated in the FCM HTTP v1 API.

Obtain the access token using the Google Cloud CLI: `gcloud auth print-access-token`.

## Testing Tips

- **iOS Simulator cannot receive push notifications.** Test on a physical iOS device.
- **Android Emulator can receive push notifications** if Google Play Services are installed (use a Google APIs system image).
- **Background notifications**: Close the app or put it in the background before sending. Verify the system notification appears and tapping it fires `notificationActionPerformed`.
- **Foreground notifications**: Keep the app open and verify the `notificationReceived` listener fires.
- **Data-only messages**: On Android, data push notifications trigger `notificationReceived` even in the background. On iOS, the listener is only called in the background for silent push notifications, which are messages with the `content-available` key.
- **Web**: Pass the VAPID key first (see `references/web-setup.md`). It goes to `register()` in the Installation ID flow and to `getToken()` in the token flow. When the browser tab is not focused, the notification arrives through the service worker.
- **No `registered` event (Installation ID flow)**: Check that the switch is set on the platform under test, see `references/android-setup.md` and `references/ios-setup.md`, and that the listener is added before `register()` is called.
