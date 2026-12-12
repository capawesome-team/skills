# Safe Area Handling

Keep content out of the areas that system bars, notches, the Dynamic Island and rounded corners cover.

## Overview

The `env(safe-area-inset-top)`, `env(safe-area-inset-right)`, `env(safe-area-inset-bottom)` and `env(safe-area-inset-left)` CSS functions return the distance that content must stay clear of on each edge.

- **iOS**: The WebView returns correct `env(safe-area-inset-*)` values.
- **Android**: WebView versions below 140 have a bug and return incorrect values. Capacitor 8 and 9 work around it with the built-in `SystemBars` plugin (see `references/edge-to-edge.md`). On Capacitor 7 a plugin is needed.

On Capacitor 8.6.1 or later and on Capacitor 9, `viewport-fit=cover` plus the CSS pattern below handles safe areas on iOS and Android without a plugin. On Android, edge-to-edge must also be enabled in `MainActivity` (Step 3 of `references/edge-to-edge.md`).

The inset handling of `SystemBars` on Android has another default in each version. Read the major version of `@capacitor/core` in `package.json`:

| Capacitor | Default of `insetsHandling` | `--safe-area-inset-*` variables | `env(safe-area-inset-*)` |
| --------- | --------------------------- | ------------------------------- | ------------------------ |
| 9 | `native` | Not injected. | Correct on WebView 140 and later. `0px` below 140, where the WebView itself is padded. |
| 8 | `css` | Injected with correct values. | Same as with `native`. |

If the Capacitor configuration file sets `plugins.SystemBars.insetsHandling`, that value applies instead of the default.

## Step 1: Set `viewport-fit=cover`

Add `viewport-fit=cover` to the viewport meta tag in `index.html`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```

## Step 2: Use the Safe-Area CSS Pattern

Read the injected `--safe-area-inset-*` variable first, fall back to `env(safe-area-inset-*)`, and end with `0px` for browsers that define neither. This works with `insetsHandling` set to `css` (default in Capacitor 8) and to `native` (default in Capacitor 9), and on iOS. With `native` the variable is not defined, so the `env()` fallback applies.

Define the insets once in the global stylesheet:

```css
:root {
  --safe-top: var(--safe-area-inset-top, env(safe-area-inset-top, 0px));
  --safe-right: var(--safe-area-inset-right, env(safe-area-inset-right, 0px));
  --safe-bottom: var(--safe-area-inset-bottom, env(safe-area-inset-bottom, 0px));
  --safe-left: var(--safe-area-inset-left, env(safe-area-inset-left, 0px));
}

.pt-safe {
  padding-top: var(--safe-top);
}

.pb-safe {
  padding-bottom: var(--safe-bottom);
}

.px-safe {
  padding-left: var(--safe-left);
  padding-right: var(--safe-right);
}
```

Code that reads `--safe-area-inset-*` on its own, without the `env()` fallback, breaks with `insetsHandling: 'native'`. Always use the full pattern.

`native` is the default in Capacitor 9. So such code breaks after an upgrade from Capacitor 8 to Capacitor 9, unless the project sets `insetsHandling: 'css'`. Find these places in the web code. `src` is the usual source folder. Use the folder of the project:

```bash
grep -rn -e "--safe-area-inset-" src
```

Change every hit without the `env()` fallback to the full pattern:

```diff
-padding-top: var(--safe-area-inset-top);
+padding-top: var(--safe-area-inset-top, env(safe-area-inset-top, 0px));
```

JavaScript that reads a variable, for example with `getPropertyValue('--safe-area-inset-top')`, gets no value with `native`. To keep such code working without a change, set `insetsHandling: 'css'` (see `references/edge-to-edge.md`).

### Fixed Bars

A fixed header or bottom navigation needs the inset added to its height, not only to its padding:

```css
.top-bar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: calc(56px + var(--safe-top));
  padding-top: var(--safe-top);
}

.bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: calc(64px + var(--safe-bottom));
  padding-bottom: var(--safe-bottom);
}

.page {
  padding-top: calc(56px + var(--safe-top));
  padding-bottom: calc(64px + var(--safe-bottom));
}
```

### Landscape

In landscape, the notch or display cutout moves to one side, and the left and right insets become non-zero:

```css
.list-item {
  padding-left: calc(16px + var(--safe-left));
  padding-right: calc(16px + var(--safe-right));
}
```

### System Bar Colors

With edge-to-edge, the system bars have no background of their own. To give a bar a solid color, place a fixed element with the height of its inset behind it:

```html
<div class="status-bar-background"></div>
<div class="navigation-bar-background"></div>
```

```css
.status-bar-background,
.navigation-bar-background {
  position: fixed;
  left: 0;
  right: 0;
  background-color: #3880ff;
  z-index: 1000;
}

.status-bar-background {
  top: 0;
  height: var(--safe-top);
}

.navigation-bar-background {
  bottom: 0;
  height: var(--safe-bottom);
}
```

Pair the color with a matching `SystemBars` style so the icons stay readable (see `references/edge-to-edge.md`).

## Ionic Framework

Ionic components apply safe-area padding on their own. `ion-header` pads the top, `ion-footer` and `ion-tab-bar` pad the bottom, and `ion-toolbar` and `ion-tab-bar` pad the sides. They read the `--ion-safe-area-top`, `--ion-safe-area-right`, `--ion-safe-area-bottom` and `--ion-safe-area-left` variables. Do not add an own inset to those components, or it counts twice.

Two cases need manual CSS:

```css
/* A FAB on a page without ion-header or ion-footer */
ion-fab[vertical="top"] {
  margin-top: var(--ion-safe-area-top, 0);
}

ion-fab[vertical="bottom"] {
  margin-bottom: var(--ion-safe-area-bottom, 0);
}

/* A page without ion-header */
.headerless ion-content {
  --padding-top: var(--ion-safe-area-top, 0);
}
```

## Tailwind CSS

The community package `tailwindcss-safe-area` adds safe-area utilities such as `pt-safe`, `px-safe` and `pb-safe-or-4`. It reads `env()` only, which is safe with the `native` and the `css` inset handling.

```bash
npm install tailwindcss-safe-area
```

For Tailwind v4, import it after Tailwind in the main CSS file:

```css
@import "tailwindcss";
@import "tailwindcss-safe-area";
```

## Capacitor 7: Plugins

The built-in inset handling exists since Capacitor 8. On Capacitor 7, use one of these plugins. Do not install both.

### Option A: `@capawesome/capacitor-android-edge-to-edge-support`

Applies the insets to the WebView itself, so the CSS needs no safe-area handling on Android. See `references/edge-to-edge.md`.

### Option B: `@capacitor-community/safe-area`

This plugin detects the Chromium WebView version and applies a workaround for versions with the inset bug.

```bash
npm install @capacitor-community/safe-area@^7.0.0
npx cap sync
```

Enable edge-to-edge in `android/app/src/main/java/<package path>/MainActivity.java`. Call `EdgeToEdge.enable(this)` right after `super.onCreate(...)`:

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

Keep the `package` line of the existing file. If `onCreate` already exists, add only the `EdgeToEdge.enable(this);` line and the two imports. This is the same change as in `references/edge-to-edge.md`.

Plugin configuration:

```typescript
const config: CapacitorConfig = {
  plugins: {
    SafeArea: {
      detectViewportFitCoverChanges: true,
      initialViewportFitCover: true,
    },
  },
};
```

When using `@capacitor-community/safe-area`:
- Remove `@capacitor/status-bar` if installed — the safe-area plugin manages system bar styling.
- Set `resizeOnFullScreen: false` for `@capacitor/keyboard` to avoid WebView resizing conflicts.
- Do not install `@capawesome/capacitor-android-edge-to-edge-support` alongside this plugin.

The plugin also has a version 8 for Capacitor 8 (`npm install @capacitor-community/safe-area@8`). There it needs `SystemBars.insetsHandling` set to `'disable'`. Prefer the built-in handling on Capacitor 8 and 9. For the API of the plugin and its full setup, use the `capacitor-plugins` skill and the plugin's README.
