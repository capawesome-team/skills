# Nuxt with Capacitor

Nuxt can be used with Capacitor, but requires specific configuration since Capacitor needs a static SPA build output, not Nuxt's default SSR output.

The current major version is Nuxt 4. This file shows the Nuxt 4 layout and names the differences for Nuxt 3.

## Critical Requirement: Disable SSR

Capacitor loads a local `index.html` file on the device. Nuxt's default SSR mode generates server-rendered output that cannot run inside Capacitor's WebView. The project **must** be configured for static SPA generation.

In `nuxt.config.ts`, set:

```typescript
export default defineNuxtConfig({
  ssr: false,
});
```

This configures Nuxt to generate a client-side SPA in the `.output/public/` directory.

## Project Structure

In Nuxt 4, the application code lives in the `app/` directory:

```
my-nuxt-app/
├── android/                     # Android native project
├── ios/                         # iOS native project
├── .output/
│   └── public/                  # SPA build output (webDir target)
├── app/
│   ├── components/
│   ├── composables/             # Custom composables for Capacitor plugins
│   ├── layouts/
│   ├── pages/
│   ├── plugins/                 # Nuxt plugins for initialization
│   └── app.vue
├── public/
├── capacitor.config.ts          # or capacitor.config.json
├── nuxt.config.ts
└── package.json
```

In a Nuxt 3 project, the folders `components/`, `composables/`, `layouts/`, `pages/`, `plugins/` and the file `app.vue` are in the project root. Check where they are before creating a file. Use the existing location. In all paths below, leave out the prefix `app/` for a Nuxt 3 project with the old layout.

## Adding Capacitor

1. Install Capacitor core and CLI in version 9:

   ```bash
   npm install @capacitor/core@9
   npm install -D @capacitor/cli@9
   ```

   This installs Capacitor 9. Capacitor 9 needs Node.js 24 or later. Check with `node --version` before the install and tell the user if Node.js is older. Always name the major version. Do not use the `latest` tag and do not leave the version out. Both can install a newer major version than this skill covers. If the user asks for an older version, use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

2. Initialize Capacitor with the correct web directory. Pass the app name, the app ID and the web directory. Without them the CLI asks for them in the terminal. Ask the user for the app name and the app ID (reverse-domain format, e.g. `com.example.app`):

   ```bash
   npx cap init "<appName>" <appId> --web-dir .output/public
   ```

3. Verify the Capacitor config:

   **`capacitor.config.ts`:**
   ```typescript
   import type { CapacitorConfig } from '@capacitor/cli';

   const config: CapacitorConfig = {
     appId: 'com.example.app',
     appName: 'my-nuxt-app',
     webDir: '.output/public',
   };

   export default config;
   ```

   **`capacitor.config.json`:**
   ```json
   {
     "appId": "com.example.app",
     "appName": "my-nuxt-app",
     "webDir": ".output/public"
   }
   ```

4. Build and add platforms:

   ```bash
   npx nuxt generate
   npm install @capacitor/android@9 @capacitor/ios@9
   npx cap add android
   npx cap add ios
   npx cap sync
   ```

   The platform packages must have the major version of `@capacitor/core` in `package.json`. Use `@8`, `@7` or `@6` if the project has an older Capacitor version.

   Use `npx nuxt generate` (not `npx nuxt build`) to produce the static SPA output. Older guides write `npx nuxi generate`. It is the same command.

## Build and Sync Workflow

```bash
npx nuxt generate
npx cap sync
```

To run on a device or emulator, list the targets first and pass one ID. Without `--target` the CLI asks for a device in the terminal when more than one is available:

```bash
npx cap run android --list
npx cap run android --target <android-target-id>
npx cap run ios --list
npx cap run ios --target <ios-target-id>
```

## Nuxt Plugins for Capacitor Initialization

Use Nuxt plugins for app-wide Capacitor initialization instead of modifying `app.vue` directly:

```typescript
// app/plugins/capacitor.client.ts
import { App } from '@capacitor/app';
import { Capacitor } from '@capacitor/core';

export default defineNuxtPlugin((nuxtApp) => {
  const router = useRouter();

  // Deep link handling
  App.addListener('appUrlOpen', (event) => {
    const url = new URL(event.url);
    const path = url.pathname;
    if (path) {
      router.push(path);
    }
  });

  // Android back button handling
  if (Capacitor.getPlatform() === 'android') {
    App.addListener('backButton', ({ canGoBack }) => {
      if (canGoBack) {
        router.back();
      } else {
        App.exitApp();
      }
    });
  }
});
```

The `.client.ts` suffix ensures this plugin only runs on the client side.

## PWA Elements in Nuxt

If the project needs `@ionic/pwa-elements`:

1. Install the package:

   ```bash
   npm install @ionic/pwa-elements
   ```

2. Create a client-side Nuxt plugin:

   ```typescript
   // app/plugins/pwa-elements.client.ts
   import { defineCustomElements } from '@ionic/pwa-elements/loader';

   export default defineNuxtPlugin(() => {
     defineCustomElements(window);
   });
   ```

## Composables in Nuxt

All composable patterns from the main skill (e.g., `useCamera`, `useNetwork`, `usePlatform`) work identically in Nuxt. Place them in the `app/composables/` directory — Nuxt auto-imports composables from this directory.

One difference: in Nuxt, composables in the `app/composables/` directory are auto-imported. There is no need to import them manually in components:

```vue
<script setup lang="ts">
// No import needed — Nuxt auto-imports from app/composables/
const { status } = useNetwork();
</script>

<template>
  <p v-if="status">Network: {{ status.connected ? 'Online' : 'Offline' }}</p>
</template>
```

## Nuxt-Specific Caveats

- **Always use `ssr: false`** in `nuxt.config.ts`. Without this, the build output is not compatible with Capacitor.
- **Use `npx nuxt generate`** for builds, not `npx nuxt build`. The `generate` command produces static files; `build` produces a server bundle.
- **The `webDir` is `.output/public`**, not `dist`. This is Nuxt's default static output directory when using `ssr: false` and `npx nuxt generate`.
- **Client-only plugins**: Use the `.client.ts` suffix for all Capacitor-related Nuxt plugins to prevent server-side execution during development.
- **`import.meta.client` guard**: If Capacitor code runs outside a `.client.ts` plugin, wrap it in an `if (import.meta.client) { ... }` check to prevent SSR errors during development with `ssr: true` accidentally enabled. Do not use `process.client` in new code. `import.meta.client` is the current form.
