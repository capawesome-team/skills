# Android Edge-to-Edge Support

Support edge-to-edge display on Android with proper insets handling and configurable status bar / navigation bar background colors.

**Package:** `@capawesome/capacitor-android-edge-to-edge-support`
**Platforms:** Android
**Documentation:** https://capawesome.io/docs/sdks/capacitor/android-edge-to-edge-support.md

## Installation

```bash
npm install @capawesome/capacitor-android-edge-to-edge-support@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

### Android

#### Disable Capacitor SystemBars insets handling

Disable the built-in insets handling of the Capacitor SystemBars plugin in `capacitor.config.json`:

```json
{
  "plugins": {
    "SystemBars": {
      "insetsHandling": "disable"
    }
  }
}
```

This is required because the SystemBars plugin's insets handling is always enabled by default and conflicts with this plugin.

#### Capacitor Keyboard Plugin

If using the Capacitor Keyboard plugin, set `resizeOnFullScreen` to `false` in `capacitor.config.json`:

```json
{
  "plugins": {
    "Keyboard": {
      "resizeOnFullScreen": false
    }
  }
}
```

## Configuration

In `capacitor.config.json`:

```json
{
  "plugins": {
    "EdgeToEdge": {
      "navigationBarColor": "#000000",
      "statusBarColor": "#ffffff"
    }
  }
}
```

| Property             | Description                                                |
| -------------------- | ---------------------------------------------------------- |
| `navigationBarColor` | Hex color for navigation bar area only                     |
| `statusBarColor`     | Hex color for status bar area only                         |
| `backgroundColor`    | Hex color for both status bar and navigation bar. Deprecated. Use `statusBarColor` and `navigationBarColor` instead. |

## Usage

### Enable/disable edge-to-edge

```typescript
import { EdgeToEdge } from '@capawesome/capacitor-android-edge-to-edge-support';

await EdgeToEdge.enable();
await EdgeToEdge.disable();
```

### Get current insets

```typescript
import { EdgeToEdge } from '@capawesome/capacitor-android-edge-to-edge-support';

const insets = await EdgeToEdge.getInsets();
console.log('Top:', insets.top, 'Bottom:', insets.bottom);
```

### Set background colors

```typescript
import { EdgeToEdge } from '@capawesome/capacitor-android-edge-to-edge-support';

await EdgeToEdge.setNavigationBarColor({ color: '#000000' });
await EdgeToEdge.setStatusBarColor({ color: '#ffffff' });
```

### Use with SystemBars plugin

```typescript
import { EdgeToEdge } from '@capawesome/capacitor-android-edge-to-edge-support';
import { SystemBars, SystemBarsStyle } from '@capacitor/core';

await SystemBars.setStyle({ style: SystemBarsStyle.Dark });
await EdgeToEdge.setStatusBarColor({ color: '#000000' });
await EdgeToEdge.setNavigationBarColor({ color: '#000000' });
```

## Notes

- Despite its name, this plugin does **not** enable edge-to-edge mode by default. It preserves traditional app behavior by applying proper insets to the webview.
- `setBackgroundColor(...)` sets both colors at once and is deprecated. Use `setStatusBarColor(...)` and `setNavigationBarColor(...)` instead.
- The plugin is partially compatible with the Capacitor SystemBars API (e.g., `setStyle()` works alongside this plugin).
- Android-only. On iOS, edge-to-edge is handled natively.
