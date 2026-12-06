---
name: capacitor-vue
description: "Guides the agent through Vue-specific patterns for Capacitor app development. Covers Vue 3 Composition API with Capacitor plugins, custom composables for native features, reactive plugin state, lifecycle hook patterns, Vue Router deep link integration, platform detection, PWA Elements setup, Quasar Framework integration, and Nuxt integration. Do not use for creating a new Capacitor app from scratch, upgrading Capacitor versions, installing specific plugins, Ionic Framework with Vue setup, or non-Vue frameworks."
license: MIT
compatibility: "Requires Node.js and npm. Xcode on macOS is required for iOS and Android Studio for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-vue
---

# Capacitor with Vue

Vue-specific patterns and best practices for Capacitor app development — Composition API, composables, reactivity, lifecycle hooks, Vue Router integration, and framework-specific guidance for Quasar and Nuxt.

## Prerequisites

1. **Capacitor 6, 7, 8, or 9** app with Vue 3. The current minor version is Vue 3.5. The current major version of Vue Router is 5.
2. Node.js and npm installed, in the versions that the Capacitor version of the project needs. Capacitor 9 needs Node.js 24 or later.
3. For iOS: Xcode installed. Capacitor 9 needs Xcode 27 or later.
4. For Android: Android Studio installed. Capacitor 9 needs Android Studio 2026.1.4 or later.

## Agent Behavior

- **Auto-detect before asking.** Check the project for `vite.config.ts`, `vite.config.js`, `quasar.config.js`, `quasar.config.ts`, `nuxt.config.ts`, `package.json`, `capacitor.config.ts` or `capacitor.config.json`, and existing directory structure. Only ask the user when something cannot be detected.
- **Guide step-by-step.** Walk the user through the process one step at a time.
- **Detect the meta-framework.** Determine whether the project uses plain Vue (Vite), Quasar, or Nuxt, and adapt instructions accordingly.

## Procedures

### Step 1: Analyze the Project

Auto-detect the following by reading project files:

1. **Vue version**: Read `vue` version from `package.json`.
2. **Capacitor version**: Read `@capacitor/core` version from `package.json`. In a Quasar project, read it from `src-capacitor/package.json`. If not present, Capacitor has not been added yet. Proceed to Step 2.
3. **Meta-framework**: Detect the framework by checking for these files in order:
   - `quasar.config.js` or `quasar.config.ts` — **Quasar** project. Proceed to `references/quasar.md`.
   - `nuxt.config.ts` or `nuxt.config.js` — **Nuxt** project. Proceed to `references/nuxt.md`.
   - `vite.config.ts` or `vite.config.js` — **Plain Vue (Vite)** project. Continue with the steps below.
4. **Platforms**: Check which directories exist (`android/`, `ios/`).
5. **Capacitor config format**: Check for `capacitor.config.ts` (TypeScript) or `capacitor.config.json` (JSON).
6. **Build output directory**: Read `build.outDir` from `vite.config.ts` or `vite.config.js`. The default is `dist`.

### Step 2: Add Capacitor to a Vue Project

Skip if `@capacitor/core` is already in `package.json`. Skip if the project uses Quasar (Quasar has its own Capacitor integration — see `references/quasar.md`).

1. Install Capacitor core and CLI in version 9:

   ```bash
   npm install @capacitor/core@9
   npm install -D @capacitor/cli@9
   ```

   This installs Capacitor 9. Capacitor 9 needs Node.js 24 or later. Check with `node --version` before the install and tell the user if Node.js is older. Always name the major version. Do not use the `latest` tag and do not leave the version out. Both can install a newer major version than this skill covers. If the user asks for an older version, use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

2. Initialize Capacitor. Pass the app name, the app ID and the web directory. Without them the CLI asks for them in the terminal. Ask the user for the app name and the app ID (reverse-domain format, e.g. `com.example.app`):

   ```bash
   npx cap init "<appName>" <appId> --web-dir dist
   ```

   Use the Vue build output path detected in Step 1 as the web directory. For Vite-based Vue projects, this is typically `dist`.

3. Verify the `webDir` value in the generated `capacitor.config.ts` or `capacitor.config.json` matches the Vue build output path. If incorrect, update it:

   **`capacitor.config.ts`:**
   ```typescript
   import type { CapacitorConfig } from '@capacitor/cli';

   const config: CapacitorConfig = {
     appId: 'com.example.app',
     appName: 'my-app',
     webDir: 'dist',
   };

   export default config;
   ```

   **`capacitor.config.json`:**
   ```json
   {
     "appId": "com.example.app",
     "appName": "my-app",
     "webDir": "dist"
   }
   ```

4. Build the Vue app and add platforms:

   ```bash
   npm run build
   npm install @capacitor/android@9 @capacitor/ios@9
   npx cap add android
   npx cap add ios
   npx cap sync
   ```

   The platform packages must have the major version of `@capacitor/core` in `package.json`. Use `@8`, `@7` or `@6` if the project has an older Capacitor version.

### Step 3: Project Structure

A Capacitor Vue project (Vite-based) has this structure:

```
my-app/
├── android/                  # Android native project
├── ios/                      # iOS native project
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── composables/          # Custom composables for Capacitor plugins
│   ├── router/
│   │   └── index.ts          # Vue Router configuration
│   ├── views/
│   ├── App.vue
│   └── main.ts
├── capacitor.config.ts       # or capacitor.config.json
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

Key points:
- The `android/` and `ios/` directories contain native projects and should be committed to version control.
- The `src/` directory contains the Vue app, which is the web layer of the Capacitor app.
- Place custom composables that wrap Capacitor plugins in `src/composables/`.
- Capacitor plugins are called from Vue components or composables inside `src/`.

### Step 4: Using Capacitor Plugins in Vue

Capacitor plugins are plain TypeScript APIs. Import and call them directly in Vue components using the Composition API.

Install an official `@capacitor/*` plugin with the major version in the command, for example `npm install @capacitor/geolocation@9` in a Capacitor 9 project. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6. Do not use the `latest` tag and do not leave the version out. Both can install a plugin for a newer Capacitor major version than the project has. A few official plugins have their own version numbers, for example `@capacitor/barcode-scanner`. Take their version from the reference of the plugin in the `capacitor-plugins` skill. Then run `npx cap sync`.

In a Quasar project, the Capacitor packages are in `src-capacitor/package.json`, not in the `package.json` of the root. Read the major version of `@capacitor/core` there, and run the install and `npx cap sync` in `src-capacitor/` (see `references/quasar.md`).

#### Direct Usage in a Component

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { Geolocation } from '@capacitor/geolocation';

const latitude = ref<number | null>(null);
const longitude = ref<number | null>(null);

async function getCurrentPosition() {
  const position = await Geolocation.getCurrentPosition();
  latitude.value = position.coords.latitude;
  longitude.value = position.coords.longitude;
}
</script>

<template>
  <div>
    <p>Latitude: {{ latitude }}</p>
    <p>Longitude: {{ longitude }}</p>
    <button @click="getCurrentPosition">Get Location</button>
  </div>
</template>
```

#### Wrapping Plugins in Composables (Recommended)

Wrapping Capacitor plugins in composables provides reusability, encapsulated reactive state, and automatic cleanup:

```typescript
// src/composables/useCamera.ts
import { ref } from 'vue';
import { Camera } from '@capacitor/camera';
import type { MediaResult } from '@capacitor/camera';

export function useCamera() {
  const photo = ref<MediaResult | null>(null);
  const error = ref<string | null>(null);

  async function takePhoto(): Promise<void> {
    try {
      error.value = null;
      photo.value = await Camera.takePhoto({ quality: 90 });
    } catch (e) {
      error.value = e instanceof Error ? e.message : String(e);
    }
  }

  async function pickFromGallery(): Promise<void> {
    try {
      error.value = null;
      const { results } = await Camera.chooseFromGallery({ quality: 90 });
      photo.value = results[0] ?? null;
    } catch (e) {
      error.value = e instanceof Error ? e.message : String(e);
    }
  }

  return {
    photo,
    error,
    takePhoto,
    pickFromGallery,
  };
}
```

`Camera.takePhoto()` and `Camera.chooseFromGallery()` need `@capacitor/camera` 8.1.0 or later. This version deprecated `Camera.getPhoto()` and `Camera.pickImages()`. If the project has an older version of the plugin, use `Camera.getPhoto({ quality: 90, resultType: CameraResultType.Uri, source: CameraSource.Camera })` (or `CameraSource.Photos` for the gallery) and the type `Photo`.

Use the composable in a component. The samples import with relative paths. A project from `npm create vite` has no `@/` alias.

```vue
<!-- src/components/PhotoCapture.vue -->
<script setup lang="ts">
import { useCamera } from '../composables/useCamera';

const { photo, error, takePhoto } = useCamera();
</script>

<template>
  <div>
    <button @click="takePhoto">Take Photo</button>
    <p v-if="error">Error: {{ error }}</p>
    <img v-if="photo?.webPath" :src="photo.webPath" alt="Captured photo" />
  </div>
</template>
```

### Step 5: Plugin Event Listeners with Lifecycle Hooks

Capacitor plugin event listeners must be registered in `onMounted` and removed in `onUnmounted` to prevent memory leaks. Vue's reactivity system picks up `ref` changes automatically, so there is no NgZone-equivalent issue — but cleanup is still critical.

#### Composable with Automatic Cleanup

```typescript
// src/composables/useNetwork.ts
import { ref, onMounted, onUnmounted } from 'vue';
import { Network } from '@capacitor/network';
import type { ConnectionStatus } from '@capacitor/network';
import type { PluginListenerHandle } from '@capacitor/core';

export function useNetwork() {
  const status = ref<ConnectionStatus | null>(null);
  let listenerHandle: PluginListenerHandle | null = null;

  onMounted(async () => {
    status.value = await Network.getStatus();
    listenerHandle = await Network.addListener('networkStatusChange', (newStatus) => {
      status.value = newStatus;
    });
  });

  onUnmounted(async () => {
    await listenerHandle?.remove();
  });

  return {
    status,
  };
}
```

Usage in a component:

```vue
<!-- src/components/NetworkStatus.vue -->
<script setup lang="ts">
import { useNetwork } from '../composables/useNetwork';

const { status } = useNetwork();
</script>

<template>
  <p v-if="status">Network: {{ status.connected ? 'Online' : 'Offline' }}</p>
</template>
```

#### App-Wide Listeners via App.vue

For listeners that should persist for the entire app lifecycle (e.g., app state changes), register them in `App.vue`:

```vue
<!-- src/App.vue -->
<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue';
import { App } from '@capacitor/app';
import type { PluginListenerHandle } from '@capacitor/core';
import { RouterView } from 'vue-router';

let appStateListener: PluginListenerHandle | null = null;

onMounted(async () => {
  appStateListener = await App.addListener('appStateChange', (state) => {
    console.log('App state changed. Is active:', state.isActive);
  });
});

onUnmounted(async () => {
  await appStateListener?.remove();
});
</script>

<template>
  <RouterView />
</template>
```

### Step 6: Platform Detection

Use `Capacitor.isNativePlatform()` and `Capacitor.getPlatform()` to conditionally run native-only code. Wrap this in a composable for reuse:

```typescript
// src/composables/usePlatform.ts
import { Capacitor } from '@capacitor/core';

export function usePlatform() {
  const platform = Capacitor.getPlatform() as 'web' | 'ios' | 'android';
  const isNative = Capacitor.isNativePlatform();
  const isIos = platform === 'ios';
  const isAndroid = platform === 'android';
  const isWeb = platform === 'web';

  return {
    platform,
    isNative,
    isIos,
    isAndroid,
    isWeb,
  };
}
```

Use it in components to show/hide native-only features:

```vue
<!-- src/components/DeviceSettings.vue -->
<script setup lang="ts">
import { usePlatform } from '../composables/usePlatform';

const { isNative } = usePlatform();

function openNativeSettings() {
  // Native-only logic
}
</script>

<template>
  <button v-if="isNative" @click="openNativeSettings()">Open Device Settings</button>
</template>
```

### Step 7: Deep Link Routing with Vue Router

Handle deep links by mapping Capacitor's `App.addListener('appUrlOpen', ...)` event to Vue Router navigation. Read `references/deep-links-and-back-button.md` for the composable `useDeepLinks()` and call it in `src/App.vue`.

### Step 8: Back Button Handling (Android)

Handle the Android hardware back button using `App.addListener('backButton', ...)` combined with Vue Router. Read `references/deep-links-and-back-button.md` for the composable `useBackButton()` and call it in `src/App.vue`.

Check `canGoBack` before calling `App.exitApp()`.

### Step 9: PWA Elements Setup

Some Capacitor plugins (e.g., Camera, Toast) use `@ionic/pwa-elements` for their UI on the web. With `@capacitor/camera` 8.1.0 or later, `Camera.takePhoto()` falls back to a file input when PWA Elements are not installed, and `Camera.chooseFromGallery()` always uses a file input on the web. If the project uses any of these plugins and targets the web:

1. Install PWA Elements:

   ```bash
   npm install @ionic/pwa-elements
   ```

2. Register the custom elements in `src/main.ts` **before** `createApp()`:

   ```typescript
   import { createApp } from 'vue';
   import { defineCustomElements } from '@ionic/pwa-elements/loader';
   import App from './App.vue';
   import router from './router';

   defineCustomElements(window);

   const app = createApp(App);
   app.use(router);
   app.mount('#app');
   ```

### Step 10: Build and Sync Workflow

After making changes to the Vue app, build and sync to native platforms:

```bash
npm run build
npx cap sync
```

To run on a device or emulator, list the targets first and pass one ID. Without `--target` the CLI asks for a device in the terminal when more than one is available:

```bash
npx cap run android --list
npx cap run android --target <android-target-id>
npx cap run ios --list
npx cap run ios --target <ios-target-id>
```

To open the native IDE for advanced configuration or debugging:

```bash
npx cap open android
npx cap open ios
```

#### Live Reload

The Capacitor CLI does not start the Vite dev server. Start it first and make it reachable from the network. The command keeps running, so start it in a second terminal or as a background process:

```bash
npm run dev -- --host
```

Vite prints the network URL of the dev server (the default port is 5173). The device must be in the same network as the computer. Then run the app with the address of the dev server. The options depend on the Capacitor major version of the project (`@capacitor/core` in `package.json`).

With a live reload option, `npx cap run` does not exit after the app has started. It prints `Press Ctrl+C to quit.` and waits, so it blocks the shell. Start it as a background process. Stop it with Ctrl+C (the `SIGINT` signal) after this line was printed. Only then does the CLI remove the dev server URL from the copied configuration file of the native project (`android/app/src/main/assets/capacitor.config.json` or `ios/App/App/capacitor.config.json`). If the process was ended in any other way, the URL stays in that file as `server.url`. Then run `npx cap sync <platform>` or `npx cap copy <platform>`, which write the file again.

In a Capacitor 9 project, pass the URL of the dev server with `--url`:

```bash
npx cap run android --url http://<ip-address>:5173 --target <android-target-id>
npx cap run ios --url http://<ip-address>:5173 --target <ios-target-id>
```

On a device with Android 17, the CLI then also grants the app the local network permission that live reload needs.

In a Capacitor 6, 7 or 8 project, pass the host and the port:

```bash
npx cap run android --live-reload --host <ip-address> --port 5173 --target <android-target-id>
npx cap run ios --live-reload --host <ip-address> --port 5173 --target <ios-target-id>
```

Capacitor 9 removed the options `--live-reload`, `--host`, `--port` and `--https`. Capacitor 8 and older do not have `--url`. The options `--livereload` and `--external` belong to the Ionic CLI (`ionic cap run`). The Capacitor CLI does not have them.

## Error Handling

- **`webDir` mismatch**: If `npx cap sync` copies the wrong files, verify that `webDir` in `capacitor.config.ts` or `capacitor.config.json` matches the Vue build output path. For Vite-based Vue projects, the default output directory is `dist`.
- **Plugin not found at runtime**: Run `npx cap sync` after installing any new plugin. Verify the plugin appears in `package.json` dependencies.
- **Memory leaks from listeners**: Always remove plugin listeners in `onUnmounted`. Store the `PluginListenerHandle` returned by `addListener` and call `handle.remove()` on unmount.
- **Deep links not working**: Verify the app URL scheme or universal links are configured in the native projects (`android/app/src/main/AndroidManifest.xml` for Android, `ios/App/App/Info.plist` and associated domain entitlement for iOS). Verify `useDeepLinks()` is called in `App.vue`. In a Capacitor 9 project, links reach the app through `.onOpenURL` and `.onContinueUserActivity` in `ios/App/App/App.swift`. If `ios/App/App/SceneDelegate.swift` implements `scene(_:openURLContexts:)` or `scene(_:continue:)`, the links do not reach the listener. Move the code of these methods into `App.swift` as the `capacitor-app-upgrades` skill describes.
- **Back button closes app unexpectedly**: Ensure the back button listener checks `canGoBack` before calling `App.exitApp()`. Only exit when there is no navigation history.
- **PWA Elements not rendering on web**: Verify `defineCustomElements(window)` is called in `src/main.ts` before `createApp()`. Verify `@ionic/pwa-elements` is installed.
- **Quasar project — Capacitor not detected**: Use `npx quasar mode add capacitor` instead of manually installing Capacitor. See `references/quasar.md`.
- **Nuxt project — build output not compatible**: Nuxt's default SSR output is not compatible with Capacitor. The project must use `ssr: false` in `nuxt.config.ts` to generate a static SPA. See `references/nuxt.md`.
- **`npx cap run` fails with an unknown option `--livereload` or `--external`**: These are options of the Ionic CLI. Use the commands in the Live Reload section of Step 10.
- **`npx cap run` fails with an unknown option `--live-reload`, `--host`, `--port` or `--url`**: The command does not fit the Capacitor version of the project. Capacitor 9 has only `--url`. Capacitor 6, 7 and 8 have `--live-reload`, `--host` and `--port`. Read the major version of `@capacitor/core` in `package.json` and use the matching commands of the Live Reload section.
- **Live reload not connecting**: Ensure the device and the computer are in the same network. Check that the dev server was started with `--host`, and that the address passed to `npx cap run` is the network address of the dev server, not `localhost`.
- **Live reload shows `net::ERR_LOCAL_NETWORK_PERMISSION_MISSING` on Android 17**: A Capacitor 9 app targets Android 17 and needs the permission `ACCESS_LOCAL_NETWORK` to load the dev server from the local network. Start the app with `npx cap run android --url <dev-server-url> --target <android-target-id>`, as the Live Reload section shows for Capacitor 9. The CLI then adds the permission for this build and grants it with `adb`. It does not change `android/app/src/main/AndroidManifest.xml`. The error stays if the app is started in another way, for example from Android Studio with `server.url` in the Capacitor config file. For a Quasar project, see `references/quasar.md`.
- **`Camera.takePhoto is not a function`**: The installed `@capacitor/camera` is older than 8.1.0. In a Capacitor 9 project, update the plugin with `npm install @capacitor/camera@9` and run `npx cap sync`. In a Capacitor 8 project, use `@capacitor/camera@8`. In a Capacitor 6 or 7 project, use `Camera.getPhoto()`.

## Related Skills

- **`capacitor-app-creation`** — Create a new Capacitor app from scratch.
- **`capacitor-app-development`** — General Capacitor development guidance not specific to Vue.
- **`capacitor-plugins`** — Install and configure Capacitor plugins from official and community sources.
- **`capacitor-angular`**: Angular-specific patterns and best practices for Capacitor app development.
- **`capacitor-react`**: React-specific patterns and best practices for Capacitor app development.
- **`ionic-vue`** — Ionic Framework with Vue (UI components, navigation, theming on top of Capacitor).
- **`capacitor-app-upgrades`** — Upgrade a Capacitor app to a newer major version.
