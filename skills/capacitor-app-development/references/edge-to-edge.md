# Android Edge-to-Edge Support

Handle Android apps that draw their content behind the status bar and the navigation bar.

## Overview

Edge-to-edge means the app content extends behind the system bars (status bar and navigation bar). The bars stay visible, but they sit on top of the content. The app is responsible for keeping its content out of those areas.

- Starting with **Android 15 (API 35)**, the system enforces edge-to-edge for apps that target SDK 35 or later.
- Apps that target **SDK 36** can no longer opt out on Android 16. Capacitor 8 targets SDK 36.
- Android WebView versions below 140 have a bug: `env(safe-area-inset-*)` returns incorrect values there.

Pick the approach by the Capacitor version in `package.json`:

| Capacitor | Approach |
| --------- | -------- |
| 8 | Built-in `SystemBars` plugin of `@capacitor/core` plus safe-area CSS. No extra plugin needed. |
| 8, legacy app that should keep its old layout | `@capawesome/capacitor-android-edge-to-edge-support` 8.x with `insetsHandling: 'disable'`. |
| 7 | `@capawesome/capacitor-android-edge-to-edge-support` 7.x (deprecated) or `@capacitor-community/safe-area`. |

## Capacitor 8: Built-in Support

The `SystemBars` plugin ships with `@capacitor/core` since 8.0.0. There is nothing to install. It handles the insets on Android and offers an API for the style and the visibility of the system bars.

Upgrade to **Capacitor 8.6.1 or later** before working on insets. The releases up to 8.6.1 fixed several inset and keyboard problems:

```bash
npm install @capacitor/core@^8.6.1 @capacitor/android@^8.6.1 @capacitor/ios@^8.6.1
npm install -D @capacitor/cli@^8.6.1
npx cap sync
```

Leave out the platform package of a platform the project does not have.

### Step 1: Set `viewport-fit=cover`

Add `viewport-fit=cover` to the viewport meta tag in `index.html`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```

### Step 2: Choose the Insets Handling

The `insetsHandling` option of `SystemBars` controls how Capacitor works around the WebView bug. It is only supported on Android.

| Value | Behavior |
| ----- | -------- |
| `css` | Default in Capacitor 8. Same as `native`, and it also injects the CSS variables `--safe-area-inset-top`, `--safe-area-inset-right`, `--safe-area-inset-bottom` and `--safe-area-inset-left` with correct values. |
| `native` | Recommended. Available since 8.5.2. On WebView versions below 140 it pads the WebView and sets the `env(safe-area-inset-*)` values to `0px`. On version 140 and later the WebView follows the `viewport-fit` meta tag, and the `env(safe-area-inset-*)` values are correct. |
| `disable` | Not recommended. Turns the insets handling off. The app has to handle the insets itself. Required when a plugin such as `@capawesome/capacitor-android-edge-to-edge-support` handles them. |

`native` does not inject the `--safe-area-inset-*` variables. CSS written with the pattern in Step 4 works with both values.

```typescript
const config: CapacitorConfig = {
  plugins: {
    SystemBars: {
      insetsHandling: 'css',
      style: 'DARK',
    },
  },
};
```

### Step 3: Enable Edge-to-Edge in `MainActivity`

The Capacitor documentation recommends calling `EdgeToEdge.enable(this)` in the activity when `insetsHandling` is not `disable`. Add it to `android/app/src/main/java/<package path>/MainActivity.java`, right after `super.onCreate(...)`:

```diff
 package com.example.app;

+import android.os.Bundle;
+import androidx.activity.EdgeToEdge;
 import com.getcapacitor.BridgeActivity;

-public class MainActivity extends BridgeActivity {}
+public class MainActivity extends BridgeActivity {
+    @Override
+    protected void onCreate(Bundle savedInstanceState) {
+        super.onCreate(savedInstanceState);
+        EdgeToEdge.enable(this);
+    }
+}
```

Keep the `package` line of the existing file. If `onCreate` already exists, add only the `EdgeToEdge.enable(this);` line and the two imports.

### Step 4: Apply Safe-Area CSS

Read the injected variable first, fall back to `env()`, and end with `0px`:

```css
.app-header {
  padding-top: var(--safe-area-inset-top, env(safe-area-inset-top, 0px));
}

.app-footer {
  padding-bottom: var(--safe-area-inset-bottom, env(safe-area-inset-bottom, 0px));
}
```

See `references/safe-area.md` for reusable classes, fixed bars, Ionic and Tailwind.

### SystemBars API

```typescript
import { SystemBars, SystemBarsStyle, SystemBarType } from '@capacitor/core';

// Light system bar content on a dark background
await SystemBars.setStyle({ style: SystemBarsStyle.Dark });

// Dark system bar content on a light background, for the status bar only
await SystemBars.setStyle({ style: SystemBarsStyle.Light, bar: SystemBarType.StatusBar });

// Hide and show all system bars
await SystemBars.hide();
await SystemBars.show();

// Hide the navigation bar only
await SystemBars.hide({ bar: SystemBarType.NavigationBar });

// Set the status bar animation, iOS only
await SystemBars.setAnimation({ animation: 'NONE' });
```

- `SystemBarsStyle`: `Dark` (`'DARK'`), `Light` (`'LIGHT'`), `Default` (`'DEFAULT'`, follows the device appearance).
- `SystemBarType`: `StatusBar`, `NavigationBar`.
- `SystemBars` has **no** `setOverlaysWebView()` and **no** `setBackgroundColor()` method. For a colored bar, place a fixed element with the height of the inset behind it (see `references/safe-area.md`).
- On iOS, `SystemBars` requires `UIViewControllerBasedStatusBarAppearance` set to `YES` (`<true/>`) in `ios/App/App/Info.plist`.

### `@capacitor/status-bar` on Android 15 and Later

The `@capacitor/status-bar` plugin still exists for legacy functionality. Its `setOverlaysWebView()` method is supported on iOS and on Android 14 and lower (or Android 15 with the edge-to-edge opt-out). In an app that targets SDK 36, `overlaysWebView: false` and `setBackgroundColor()` have no effect on Android 16. Use `SystemBars` for the style and the visibility.

## Keeping the Old Layout: `@capawesome/capacitor-android-edge-to-edge-support`

Despite its name, this plugin does not turn edge-to-edge on. It applies the system bar insets to the WebView, so the web content never reaches under the bars and the CSS needs no safe-area handling on Android. It fits in three cases:

- A legacy app with many screens that should not be restyled.
- A project on Capacitor 7, where the built-in inset handling does not exist.
- Colored system bars without extra markup.

| Plugin version | Capacitor version | Status |
| -------------- | ----------------- | ------ |
| 8.x | 8 and later | Active support |
| 7.x | 7 | Deprecated |

### Installation

```bash
npm install @capawesome/capacitor-android-edge-to-edge-support
npx cap sync
```

On Capacitor 7, install version 7 instead: `npm install @capawesome/capacitor-android-edge-to-edge-support@7`.

On Capacitor 8, the built-in insets handling of `SystemBars` is always on by default. Turn it off, so the two mechanisms do not run at the same time:

```typescript
const config: CapacitorConfig = {
  plugins: {
    SystemBars: {
      insetsHandling: 'disable',
    },
  },
};
```

If `@capacitor/keyboard` is installed, keep `resizeOnFullScreen` at its default of `false`:

```typescript
const config: CapacitorConfig = {
  plugins: {
    Keyboard: {
      resizeOnFullScreen: false,
    },
  },
};
```

### Configuration

```typescript
/// <reference types="@capawesome/capacitor-android-edge-to-edge-support" />

const config: CapacitorConfig = {
  plugins: {
    EdgeToEdge: {
      backgroundColor: '#ffffff',
      statusBarColor: '#ffffff',
      navigationBarColor: '#000000',
    },
  },
};
```

- `backgroundColor`: The color of the status bar and the navigation bar area.
- `statusBarColor`: The color of the status bar area only. Since 8.0.0.
- `navigationBarColor`: The color of the navigation bar area only. Since 8.0.0.

### API

```typescript
import { EdgeToEdge } from '@capawesome/capacitor-android-edge-to-edge-support';
import { SystemBars, SystemBarsStyle } from '@capacitor/core';

// Enable or disable the edge-to-edge mode at runtime
await EdgeToEdge.enable();
await EdgeToEdge.disable();

// Read the insets that are applied to the WebView
const insets = await EdgeToEdge.getInsets();

// Switch to a dark theme
await SystemBars.setStyle({ style: SystemBarsStyle.Dark });
await EdgeToEdge.setBackgroundColor({ color: '#000000' });
```

The plugin only works on Android. For full plugin setup, use the `capacitor-plugins` skill.

### Moving Off the Plugin

To move a Capacitor 8 project from the plugin to the built-in handling:

1. Upgrade Capacitor to 8.6.1 or later.
2. Remove the plugin: `npm uninstall @capawesome/capacitor-android-edge-to-edge-support`, then `npx cap sync`.
3. Delete the `EdgeToEdge` block and the `insetsHandling: 'disable'` line from the Capacitor configuration file.
4. Replace calls to `EdgeToEdge.setBackgroundColor()`, `EdgeToEdge.setStatusBarColor()` and `EdgeToEdge.setNavigationBarColor()` with background elements, and `EdgeToEdge.getInsets()` with the CSS variables (see `references/safe-area.md`).
5. Add `viewport-fit=cover`, apply the safe-area CSS, and enable edge-to-edge in `MainActivity` as described above.
6. Check every screen with content at the top or bottom edge. The CSS has never seen non-zero insets on Android before.

## Keyboard

Before Capacitor 8.6.1, `SystemBars` kept reporting the navigation bar inset while the keyboard was open, so an element pinned above the keyboard had an extra gap. Version 8.6.1 fixes this and also respects `android:windowSoftInputMode="adjustNothing"` in `AndroidManifest.xml`.

## Test Matrix

Check every screen with content at an edge in these configurations:

- Android API level 34 or lower, where edge-to-edge is not enforced by default.
- Android 15 and 16, with gesture navigation and with three-button navigation.
- An Android WebView below 140, if users run older devices.
- Landscape orientation, for the left and right insets.
- The keyboard open on screens with inputs near the bottom edge.

Guide with more detail: https://capawesome.io/blog/capacitor-edge-to-edge-and-safe-areas-guide/
