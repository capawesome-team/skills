# Badge

Capacitor plugin to access and update the badge number of the app icon.

**Package:** `@capawesome/capacitor-badge`

**Platforms:** Android, iOS, Web (PWA)
**Documentation:** https://capawesome.io/docs/sdks/capacitor/badge.md

## Installation

```bash
npm install @capawesome/capacitor-badge@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

The plugin declares the required package visibility `<queries>` for the launcher badge APIs in its own `AndroidManifest.xml`. No additional configuration is required.

### iOS

No additional configuration is required.

### Plugin Configuration

In `capacitor.config.json`:

```json
{
  "plugins": {
    "Badge": {
      "persist": true,
      "autoClear": false
    }
  }
}
```

- `persist` (default: `true`): Restore the counter after reboot or app restart (Android and iOS).
- `autoClear` (default: `false`): Reset the counter when resuming the app. On iOS, this also clears all notifications (Android and iOS).

## Usage

```typescript
import { Badge } from '@capawesome/capacitor-badge';

const { count } = await Badge.get();
await Badge.set({ count: 5 });
await Badge.increase();
await Badge.decrease();
await Badge.clear();

const { isAvailable } = await Badge.isAvailable();
await Badge.checkPermissions();
await Badge.requestPermissions();
```

## Notes

- On Android, not all launchers support badges. Uses [ShortcutBadger](https://github.com/leolin310148/ShortcutBadger) under the hood. On stock Android launchers, such as the Pixel Launcher, no badge is displayed. Call `isAvailable()` to check whether badges are available on the current device.
- `isSupported()` is deprecated. Use `isAvailable()` instead.
- On iOS, calling `clear()` or setting count to `0` will remove the badge and clear all notifications.
- On Web, the app must run as an installed PWA (in the taskbar or dock).
- On Web, all methods except `isAvailable()` and `isSupported()` reject with the error code `UNAVAILABLE` if the browser has no Badging API. Call `isAvailable()` first or catch `UNAVAILABLE`.
