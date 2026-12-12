# Local Notifications

Schedule device notifications locally without server-based push.

**Package:** `@capacitor/local-notifications`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/local-notifications

## Installation

```bash
npm install @capacitor/local-notifications@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Configuration

### Android

- Android 13+: `checkPermissions()` / `requestPermissions()` required before notifications are sent.
- Android 12+: Scheduled notifications are only exact with this permission. Add it before `<application>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
```

- Android 14: `USE_EXACT_ALARM` allows exact alarms without a user prompt. Use it only if exact alarms are central to the app.
- Users can turn off exact alarms in the app settings. Check with `checkExactNotificationSetting()` on app launch.

### Capacitor Config

Optional. In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "LocalNotifications": {
      "smallIcon": "ic_stat_icon_config_sample",
      "iconColor": "#488AFF",
      "sound": "beep.wav",
      "presentationOptions": ["badge", "sound", "banner", "list"]
    }
  }
}
```

- `smallIcon` (string): Default status bar icon. The drawable resource ID, which is the file name without extension, of an icon in `android/app/src/main/res/drawable`. Android only.
- `iconColor` (string): Default color of the status bar icon. Android only.
- `sound` (string): Default notification sound. On Android 8+ it sets the default channel sound and cannot be changed unless the app is uninstalled. Android only.
- `presentationOptions` (string[], since 8.2.0): `badge`, `sound`, `banner`, `list`. iOS only.

## Usage

```typescript
import { LocalNotifications } from '@capacitor/local-notifications';

let permission = await LocalNotifications.checkPermissions();
if (permission.display !== 'granted') {
  permission = await LocalNotifications.requestPermissions();
}

await LocalNotifications.schedule({
  notifications: [
    {
      title: 'Reminder',
      body: 'Time to check in!',
      id: 1,
      schedule: { at: new Date(Date.now() + 1000 * 60) },
    },
  ],
});

LocalNotifications.addListener('localNotificationActionPerformed', (notification) => {
  console.log('Action:', notification.actionId);
});
```

## Notes

- A schedule uses one of `at`, `on` or `every`.
- `id` must be a 32-bit integer on Android.
- For a notification that must fire in Doze mode, set `schedule.allowWhileIdle: true`. Such notifications fire at most once per 9 minutes per app.
- Channel config on Android 8+ affects sound and cannot change post-install.
- `createChannel()`, `deleteChannel()`, `listChannels()`, `changeExactNotificationSetting()` and `checkExactNotificationSetting()` are Android only.
- `update()`, `getByIds()`, `getAll()` and `removeDeliveredNotificationsById()` exist since 8.3.0.
- In version 9, a notification no longer has the `summaryArgument` option (iOS). Remove it from the code of an app that moves to version 9.
- Since 8.3.0, native errors have codes from `OS-PLUG-LNOT-0001` to `OS-PLUG-LNOT-0018`, for example `OS-PLUG-LNOT-0005` when notifications are not enabled on the device.
