# Status Bar

Configure style, visibility, and background color of the Status Bar.

**Package:** `@capacitor/status-bar`

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/status-bar

For edge-to-edge apps on Capacitor 8, see also the System Bars API ([capacitor-system-bars.md](capacitor-system-bars.md)).

## Installation

```bash
npm install @capacitor/status-bar@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. Without a version, npm installs version 9, which fails in a Capacitor 8 project.

## Configuration

### iOS

Set `UIViewControllerBasedStatusBarAppearance` to `YES` in `ios/App/App/Info.plist`:

```xml
<key>UIViewControllerBasedStatusBarAppearance</key>
<true/>
```

Optional. The status bar is visible by default and uses `Style.Default`. To change the defaults, add `UIStatusBarHidden` and/or `UIStatusBarStyle` to `ios/App/App/Info.plist`.

### Capacitor Config

Optional. In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "StatusBar": {
      "overlaysWebView": false,
      "style": "DARK",
      "backgroundColor": "#ffffffff"
    }
  }
}
```

- `overlaysWebView` (boolean, default `true`): Whether the status bar is overlaid. Not available on Android 15+.
- `style` (string, default `default`): `DARK` (light text for dark backgrounds), `LIGHT` (dark text for light backgrounds) or `DEFAULT`.
- `backgroundColor` (string, default `#000000`): Hex color. Does not work if `overlaysWebView` is `true`. Not available on Android 15+.

## Usage

```typescript
import { Animation, StatusBar, Style } from '@capacitor/status-bar';

await StatusBar.setStyle({ style: Style.Dark });
await StatusBar.hide({ animation: Animation.Fade });
await StatusBar.show();
const info = await StatusBar.getInfo();

// Not available on Android 15+
await StatusBar.setBackgroundColor({ color: '#ffffff' });
await StatusBar.setOverlaysWebView({ overlay: true });
```

## Notes

- **Android 16+ breaking change**: For apps that target Android 16 (API level 36) with Capacitor 8, `overlaysWebView` and `backgroundColor` no longer function due to enforced edge-to-edge behavior. The same applies to `setOverlaysWebView()` and `setBackgroundColor()`.
- Animation parameter is iOS-only. `Animation.Slide` does not work on iOS 15+.
- The `statusTap` window event is iOS only: `window.addEventListener('statusTap', ...)`.
- Events: `statusBarVisibilityChanged` and `statusBarOverlayChanged`.
