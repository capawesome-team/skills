# Deep Links and Android Back Button in Vue

Both patterns use a composable with a listener of the `@capacitor/app` plugin and Vue Router. Install the plugin if `@capacitor/app` is not in `package.json`. Name the major version of `@capacitor/core` of the project. For a Capacitor 8 project:

```bash
npm install @capacitor/app@8
npx cap sync
```

For a Capacitor 6 or 7 project, use `@capacitor/app@6` or `@capacitor/app@7`. Do not use the `latest` tag and do not leave the version out.

For a Quasar project use a boot file (see `quasar.md`). For a Nuxt project use a client plugin (see `nuxt.md`). The composables below are for plain Vue (Vite) projects.

The samples import with relative paths. A project from `npm create vite` has no `@/` alias.

## Deep Link Routing with Vue Router

Handle deep links by mapping Capacitor's `App.addListener('appUrlOpen', ...)` event to Vue Router navigation. Set this up in `App.vue` or a dedicated composable:

```typescript
// src/composables/useDeepLinks.ts
import { onMounted, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';
import { App } from '@capacitor/app';
import type { PluginListenerHandle } from '@capacitor/core';

export function useDeepLinks() {
  const router = useRouter();
  let listenerHandle: PluginListenerHandle | null = null;

  onMounted(async () => {
    listenerHandle = await App.addListener('appUrlOpen', (event) => {
      const url = new URL(event.url);
      const path = url.pathname;

      // Navigate to the route matching the deep link path.
      // Adjust the path parsing logic to match the app's URL scheme.
      if (path) {
        router.push(path);
      }
    });
  });

  onUnmounted(async () => {
    await listenerHandle?.remove();
  });
}
```

Use the composable in `App.vue`:

```vue
<!-- src/App.vue -->
<script setup lang="ts">
import { useDeepLinks } from './composables/useDeepLinks';

useDeepLinks();
</script>

<template>
  <RouterView />
</template>
```

The URL scheme or the universal links must also be configured in the native projects: `android/app/src/main/AndroidManifest.xml` for Android, `ios/App/App/Info.plist` and the associated domains entitlement for iOS.

## Back Button Handling (Android)

Handle the Android hardware back button using `App.addListener('backButton', ...)` combined with Vue Router:

```typescript
// src/composables/useBackButton.ts
import { onMounted, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';
import { App } from '@capacitor/app';
import { Capacitor } from '@capacitor/core';
import type { PluginListenerHandle } from '@capacitor/core';

export function useBackButton() {
  const router = useRouter();
  let listenerHandle: PluginListenerHandle | null = null;

  onMounted(async () => {
    if (Capacitor.getPlatform() !== 'android') {
      return;
    }

    listenerHandle = await App.addListener('backButton', ({ canGoBack }) => {
      if (canGoBack) {
        router.back();
      } else {
        App.exitApp();
      }
    });
  });

  onUnmounted(async () => {
    await listenerHandle?.remove();
  });
}
```

Use the composable in `App.vue`:

```vue
<!-- src/App.vue -->
<script setup lang="ts">
import { useBackButton } from './composables/useBackButton';

useBackButton();
</script>

<template>
  <RouterView />
</template>
```

Always check `canGoBack` before calling `App.exitApp()`. Only exit when there is no navigation history.

To use both composables, call both in the same `<script setup>` block of `src/App.vue`.
