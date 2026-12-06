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
      "insetsHandling": "native",
      "style": "DARK",
      "hidden": false,
      "animation": "NONE"
    }
  }
}
```

- `insetsHandling` (string): How problematic insets are handled on Android. Android only. In a Capacitor 9 project the default is `native`, and an unknown value falls back to `native`. In a Capacitor 8 project the default is `css`. Read the Capacitor major from `@capacitor/core` in `package.json`.
  - `native` (recommended): On Android WebView below version 140, the webview gets padding and the `env(safe-area-inset-*)` variables are `0px`. From version 140, the webview follows the `viewport-fit` meta tag, and with `viewport-fit=cover` the `env(safe-area-inset-*)` variables hold the correct values.
  - `css`: Same as `native`. It also injects the CSS variables `--safe-area-inset-*` with the correct values. In a Capacitor 9 project these variables are only set with `css`. If the CSS of the app reads them, set `insetsHandling` to `css` or change the CSS to `env(safe-area-inset-*)`.
  - `disable` (not recommended): No handling of safe area insets.
- `initialViewportFitValueHint` (string): Initial value for the `viewport-fit` meta tag, for example `cover`. It helps to prevent layout jumps. Android only.
- `style` (string, default `DEFAULT`): `DARK`, `LIGHT` or `DEFAULT`.
- `hidden` (boolean, default `false`): Hide the system bars on start.
- `animation` (string, default `FADE`): `FADE` or `NONE`. iOS only.
- `disabled` (boolean, default `false`): Only with Capacitor 9.1.0 or newer. `true` stops the plugin from loading on iOS and Android. Its methods then fail as unimplemented and the other options are ignored. On Android it also turns off the handling of safe area insets, like `insetsHandling: 'disable'`.

### Android

Only if `insetsHandling` is not `disable`. This step is about the call `EdgeToEdge.enable(this);` in `onCreate` of the activity that extends `BridgeActivity` (`MainActivity` under `android/app/src/main/java/`).

In a Capacitor 9 project, the plugin needs this call to apply the safe area insets. A new Capacitor 9 app has it already. After an upgrade from Capacitor 8, check the file. If the call is missing, add it:

```diff
 package com.example.app;

+import android.os.Bundle;
+import androidx.activity.EdgeToEdge;
 import com.getcapacitor.BridgeActivity;

-public class MainActivity extends BridgeActivity {}
+public class MainActivity extends BridgeActivity {
+
+    @Override
+    protected void onCreate(Bundle savedInstanceState) {
+        super.onCreate(savedInstanceState);
+        EdgeToEdge.enable(this);
+    }
+}
```

If the activity already overrides `onCreate`, add only the two imports and `EdgeToEdge.enable(this);` right after `super.onCreate(...)`. In a Kotlin activity, import `androidx.activity.enableEdgeToEdge` and call `enableEdgeToEdge()`.

In a Capacitor 8 project, the call is not required. Consider adding it in the same way.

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
