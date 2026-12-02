# System Bars

Modern edge-to-edge API for configuring system bars (status bar + navigation bar). For legacy functionality, use the Status Bar plugin ([capacitor-status-bar.md](capacitor-status-bar.md)).

**Package:** `@capacitor/core` (bundled)

**Platforms:** Android, iOS
**Documentation:** https://capacitorjs.com/docs/apis/system-bars

## Installation

Bundled with `@capacitor/core` since Capacitor 8. No separate install needed. Capacitor 7 and 6 do not have this API. In a Capacitor 7 or 6 project, use the Status Bar plugin ([capacitor-status-bar.md](capacitor-status-bar.md)).

## Configuration

### iOS

Set `UIViewControllerBasedStatusBarAppearance` to `YES` in `ios/App/App/Info.plist`:

```xml
<key>UIViewControllerBasedStatusBarAppearance</key>
<true/>
```

### Capacitor Config

Optional. In `capacitor.config.json` (or `capacitor.config.ts`):

```json
{
  "plugins": {
    "SystemBars": {
      "insetsHandling": "css",
      "style": "DARK",
      "hidden": false,
      "animation": "NONE"
    }
  }
}
```

- `insetsHandling` (string, default `css`): How problematic insets are handled on Android. Android only.
  - `native` (recommended): On Android WebView below version 140, the webview gets padding and the `env(safe-area-inset-*)` variables are `0px`. From version 140, the webview follows the `viewport-fit` meta tag, and with `viewport-fit=cover` the `env(safe-area-inset-*)` variables hold the correct values.
  - `css`: Same as `native`. It also injects the CSS variables `--safe-area-inset-*` with the correct values.
  - `disable` (not recommended): No handling of safe area insets.
- `initialViewportFitValueHint` (string): Initial value for the `viewport-fit` meta tag, for example `cover`. It helps to prevent layout jumps. Android only.
- `style` (string, default `DEFAULT`): `DARK`, `LIGHT` or `DEFAULT`.
- `hidden` (boolean, default `false`): Hide the system bars on start.
- `animation` (string, default `FADE`): `FADE` or `NONE`. iOS only.

### Android

Only if `insetsHandling` is not `disable`. Consider calling `EdgeToEdge.enable(this);` in `onCreate` of the `BridgeActivity` of the app (`MainActivity` under `android/app/src/main/java/`).

## Usage

```typescript
import { SystemBars, SystemBarsStyle, SystemBarType } from '@capacitor/core';

await SystemBars.setStyle({ style: SystemBarsStyle.Dark });
await SystemBars.hide();
await SystemBars.show();
await SystemBars.hide({ bar: SystemBarType.NavigationBar });
await SystemBars.setAnimation({ animation: 'NONE' });
```

## Notes

- `setAnimation()` is iOS-only (values: 'FADE', 'NONE').
- `hide()`, `show()` and `setStyle()` take an optional `bar`: `SystemBarType.StatusBar` or `SystemBarType.NavigationBar`. Without it they apply to both bars.
- `SystemBarsStyle.Dark` is light content for a dark background. `SystemBarsStyle.Light` is dark content for a light background.
- System Bars has no `setOverlaysWebView()` and no `setBackgroundColor()`. Handle the safe areas with `env(safe-area-inset-*)` in CSS.
