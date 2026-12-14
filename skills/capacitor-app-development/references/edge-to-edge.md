# Android Edge-to-Edge Support

Handle Android apps that draw their content behind the status bar and the navigation bar.

## Overview

Edge-to-edge means the app content extends behind the system bars (status bar and navigation bar). The bars stay visible, but they sit on top of the content. The app is responsible for keeping its content out of those areas.

- Starting with **Android 15 (API 35)**, the system enforces edge-to-edge for apps that target SDK 35 or later.
- Apps that target **SDK 36 or higher** can no longer opt out on Android 16 and later. Capacitor 8 targets SDK 36. Capacitor 9 targets SDK 37.
- Android WebView versions below 140 have a bug: `env(safe-area-inset-*)` returns incorrect values there.

Pick the approach by the major version of `@capacitor/core` in `package.json`:

| Capacitor | Approach |
| --------- | -------- |
| 9 | Built-in `SystemBars` plugin of `@capacitor/core` plus safe-area CSS. No extra plugin needed. The default of `insetsHandling` is `native`. |
| 9, legacy app that should keep its old layout | `@capawesome/capacitor-android-edge-to-edge-support` 9.x with `insetsHandling: 'disable'`. Without the plugin: built-in `SystemBars` plugin with the default `insetsHandling` and no `viewport-fit=cover` in the viewport meta tag. See "Capacitor 9: Keep the Old Layout Without the Plugin". |
| 8 | Built-in `SystemBars` plugin of `@capacitor/core` plus safe-area CSS. No extra plugin needed. The default of `insetsHandling` is `css`. |
| 8, legacy app that should keep its old layout | `@capawesome/capacitor-android-edge-to-edge-support` 8.x with `insetsHandling: 'disable'`. |
| 7 | `@capawesome/capacitor-android-edge-to-edge-support` 7.x (deprecated) or `@capacitor-community/safe-area`. |

## Capacitor 8 and 9: Built-in Support

The `SystemBars` plugin ships with `@capacitor/core` since 8.0.0. There is nothing to install. It handles the insets on Android and offers an API for the style and the visibility of the system bars.

The two versions differ in two points:

| | Capacitor 8 | Capacitor 9 |
| --- | --- | --- |
| Default of `insetsHandling` | `css` | `native` |
| `EdgeToEdge.enable(this)` in `MainActivity` | Recommended. The Capacitor 8 template does not have it. | Needed. The Capacitor 9 template has it. An upgraded project gets it in the upgrade. |

In a Capacitor 8 project, upgrade to **Capacitor 8.6.1 or later** before working on insets. The releases up to 8.6.1 fixed several inset and keyboard problems:

```bash
npm install @capacitor/core@^8.6.1 @capacitor/android@^8.6.1 @capacitor/ios@^8.6.1
npm install -D @capacitor/cli@^8.6.1
npx cap sync
```

Leave out the platform package of a platform the project does not have. Skip this upgrade in a Capacitor 9 project.

### Step 1: Set `viewport-fit=cover`

Add `viewport-fit=cover` to the viewport meta tag in `index.html`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```

### Step 2: Choose the Insets Handling

The `insetsHandling` option of `SystemBars` controls how Capacitor works around the WebView bug. It is only supported on Android.

| Value | Behavior |
| ----- | -------- |
| `native` | Default in Capacitor 9. Recommended. Available since 8.5.2. On WebView versions below 140 it pads the WebView and sets the `env(safe-area-inset-*)` values to `0px`. On version 140 and later the WebView follows the `viewport-fit` meta tag, and the `env(safe-area-inset-*)` values are correct. It does not inject the `--safe-area-inset-*` variables. |
| `css` | Default in Capacitor 8. Same as `native`, and it also injects the CSS variables `--safe-area-inset-top`, `--safe-area-inset-right`, `--safe-area-inset-bottom` and `--safe-area-inset-left` with correct values. |
| `disable` | Not recommended. Turns the insets handling off. The app has to handle the insets itself. Required when a plugin such as `@capawesome/capacitor-android-edge-to-edge-support` handles them. |

In Capacitor 9, an unknown value also falls back to `native`.

CSS written with the pattern in Step 4 works with `native` and with `css`. CSS that reads a `--safe-area-inset-*` variable on its own, without the `env()` fallback, gets no value with `native`. Search the web code for such places before choosing the value. `src` is the usual source folder. Use the folder of the project:

```bash
grep -rn -e "--safe-area-inset-" src
```

Then choose:

- **Capacitor 9 project, no hit or every hit uses the pattern of Step 4**: Leave the option out. The default `native` applies.
- **Capacitor 9 project, hits without the `env()` fallback**: This happens after an upgrade from Capacitor 8, where the variables were injected by default. Change these places to the pattern of Step 4. If that is not possible now, set `insetsHandling: 'css'` to keep the behavior of Capacitor 8.
- **Capacitor 8 project**: Leave the option out to keep the default `css`. `native` is the recommended value and the default of Capacitor 9. To use it now, set `insetsHandling: 'native'`. This needs Capacitor 8.5.2 or later and CSS that uses the pattern of Step 4.

To set a value, add the option under `plugins.SystemBars` in the Capacitor configuration file:

```typescript
const config: CapacitorConfig = {
  plugins: {
    SystemBars: {
      insetsHandling: 'native',
      style: 'DARK',
    },
  },
};
```

### Step 3: Enable Edge-to-Edge in `MainActivity`

`SystemBars` applies the insets only when edge-to-edge is enabled in the activity. This holds for `native` and for `css`. Skip this step if `insetsHandling` is `disable`.

- In Capacitor 9, edge-to-edge in `MainActivity` is needed. A project created with Capacitor 9 already has it. A project that was upgraded from Capacitor 8 has it only if the upgrade added it.
- In Capacitor 8, the Capacitor documentation recommends it. The template does not have it.

Check whether the activity already enables it:

```bash
grep -rn -e "EdgeToEdge.enable" -e "enableEdgeToEdge" android/app/src/main/java
```

If the command prints a line of the main activity, skip the rest of this step. If it prints nothing, add the call right after `super.onCreate(...)`.

For a Java activity, edit `android/app/src/main/java/<package path>/MainActivity.java`:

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

For a Kotlin activity, edit `android/app/src/main/java/<package path>/MainActivity.kt`:

```diff
 package com.example.app

+import android.os.Bundle
+import androidx.activity.enableEdgeToEdge
 import com.getcapacitor.BridgeActivity

-class MainActivity : BridgeActivity()
+class MainActivity : BridgeActivity() {
+    override fun onCreate(savedInstanceState: Bundle?) {
+        super.onCreate(savedInstanceState)
+        enableEdgeToEdge()
+    }
+}
```

Keep the `package` line of the existing file. If `onCreate` already exists, add only the imports and the `EdgeToEdge.enable(this);` or `enableEdgeToEdge()` line.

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

The `@capacitor/status-bar` plugin still exists for legacy functionality. Its `setOverlaysWebView()` method is supported on iOS and on Android 14 and lower (or Android 15 with the edge-to-edge opt-out). In an app that targets SDK 36 or higher, `overlaysWebView: false` and `setBackgroundColor()` have no effect on Android 16 and later. Capacitor 8 targets SDK 36 and Capacitor 9 targets SDK 37, so this applies to both. Use `SystemBars` for the style and the visibility.

## Keeping the Old Layout: `@capawesome/capacitor-android-edge-to-edge-support`

Despite its name, this plugin does not turn edge-to-edge on. It applies the system bar insets to the WebView, so the web content never reaches under the bars and the CSS needs no safe-area handling on Android. It fits in three cases:

- A legacy app with many screens that should not be restyled.
- A project on Capacitor 7, where the built-in inset handling does not exist.
- Colored system bars without extra markup.

| Plugin version | Capacitor version | Status |
| -------------- | ----------------- | ------ |
| 9.x | 9 | Active support |
| 8.x | 8 | Deprecated |
| 7.x | 7 | Deprecated |

In a Capacitor 9 project (`@capacitor/core` 9 in `package.json`), the built-in handling can also keep the old layout without the plugin. See "Capacitor 9: Keep the Old Layout Without the Plugin" below.

### Installation

```bash
npm install @capawesome/capacitor-android-edge-to-edge-support@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. On Capacitor 7, use `@7`.

On Capacitor 8 and 9, the built-in insets handling of `SystemBars` is always on by default. Turn it off, so the two mechanisms do not run at the same time:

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
await EdgeToEdge.setStatusBarColor({ color: '#000000' });
await EdgeToEdge.setNavigationBarColor({ color: '#000000' });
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

A project that was upgraded to Capacitor 9 and still has the plugin follows the same steps without step 1. To keep the old layout there, leave out `viewport-fit=cover` and the safe-area CSS in step 5, as the next section describes.

### Capacitor 9: Keep the Old Layout Without the Plugin

In a Capacitor 9 project, the built-in `SystemBars` plugin keeps the web content out of the system bars when all three points are true:

1. `insetsHandling` is not `disable`. The default is `native`, so leave the option out.
2. Edge-to-edge is enabled in `MainActivity` (Step 3 above).
3. The viewport meta tag in the `index.html` of the web app has no `viewport-fit=cover`.

Capacitor then pads the WebView by the size of the system bars. The web content never reaches under the bars, and the CSS needs no safe-area handling on Android.

If the tag has `viewport-fit=cover`, the web content reaches under the bars on Android WebView 140 and later. Do not remove the value without asking the user, because the tag also applies on iOS. Keep it and apply the safe-area CSS of Step 4 instead.

## Keyboard

Before Capacitor 8.6.1, `SystemBars` kept reporting the navigation bar inset while the keyboard was open, so an element pinned above the keyboard had an extra gap. Version 8.6.1 fixes this and also respects `android:windowSoftInputMode="adjustNothing"` in `AndroidManifest.xml`.

## Test Matrix

Check every screen with content at an edge in these configurations:

- Android API level 34 or lower, where edge-to-edge is not enforced by default.
- Android 15 and 16, with gesture navigation and with three-button navigation. For a Capacitor 9 app also Android 17, the version it targets.
- An Android WebView below 140, if users run older devices.
- Landscape orientation, for the left and right insets.
- The keyboard open on screens with inputs near the bottom edge.

Guide with more detail: https://capawesome.io/blog/capacitor-edge-to-edge-and-safe-areas-guide/
