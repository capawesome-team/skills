# Quasar Framework with Capacitor

Quasar has built-in Capacitor integration managed through the Quasar CLI. Do **not** install or configure Capacitor manually in a Quasar project — use the Quasar CLI commands instead.

Run the Quasar CLI as `npx quasar`. The command comes from the dev dependency `@quasar/app-vite` (or `@quasar/app-webpack`) of the project, so a global install is not needed.

## Quasar CLI Versions

Read the version of `@quasar/app-vite` in `devDependencies` of `package.json`. Some names in this file depend on its major version:

| `@quasar/app-vite` | Capacitor config file in `src-capacitor/` | Import for boot files |
| ------------------ | ----------------------------------------- | --------------------- |
| 3 (current) | `capacitor.config.ts` or `capacitor.config.js`. `capacitor.config.json` is no longer supported. | `import { defineBoot } from '#q-app';` |
| 2 | `capacitor.config.json` | `import { defineBoot } from '#q-app/wrappers';` |
| 1 | `capacitor.config.json` | `import { boot } from 'quasar/wrappers';` |

`@quasar/app-vite` 3 supports Capacitor 5 and later. If the project uses `@quasar/app-webpack`, or if the version is unclear, read an existing file in `src/boot/` and use the same import. Always keep the Capacitor config file that already exists in `src-capacitor/`.

The examples in this file use the names of `@quasar/app-vite` 3.

## Project Structure

Quasar places the Capacitor project in `src-capacitor/` instead of the root:

```
my-quasar-app/
├── src/
│   ├── boot/                    # Boot files (initialization logic)
│   ├── components/
│   ├── composables/             # Custom composables for Capacitor plugins
│   ├── layouts/
│   ├── pages/
│   ├── router/
│   │   ├── index.ts
│   │   └── routes.ts
│   ├── App.vue
│   └── ...
├── src-capacitor/               # Capacitor project (managed by Quasar CLI)
│   ├── android/
│   ├── ios/
│   └── capacitor.config.ts      # or capacitor.config.js, see "Quasar CLI Versions"
├── quasar.config.js             # or quasar.config.ts
└── package.json
```

Key differences from plain Vue:
- The Capacitor native projects live under `src-capacitor/android/` and `src-capacitor/ios/`.
- The Capacitor config file is in `src-capacitor/`. Its name depends on the Quasar CLI version (see "Quasar CLI Versions").
- Quasar builds the web files into `src-capacitor/www`. Do not set another `webDir`.
- Build and dev commands use the Quasar CLI, not `npx cap` directly.

With `@quasar/app-vite` 3, the Capacitor config file uses a helper of Quasar:

```typescript
// src-capacitor/capacitor.config.ts
import { defineCapacitorConfig } from '@quasar/app-vite/capacitor';

export default defineCapacitorConfig({
  appId: 'org.example.app',
  appName: 'My App',
});
```

## Adding Capacitor Mode

If the project does not yet have `src-capacitor/`, add the Capacitor mode. Pass the app ID and the app name. Without them the CLI asks for them in the terminal. Ask the user for both values:

```bash
npx quasar mode add capacitor --app-id org.example.app --app-name "My App"
```

This creates the `src-capacitor/` directory and installs the required dependencies. The options `--app-id` and `--app-name` exist in the current Quasar CLI. An older version does not know them and asks for the app ID in the terminal.

The Quasar CLI chooses the Capacitor version itself. This skill cannot pin it in the command. `@quasar/app-vite` 3.10.4 writes the range `^8.0.0` for the Capacitor packages, so the new Capacitor mode starts with Capacitor 8. Check the result before a platform is added, which means before the first `quasar dev` or `quasar build` with `-m capacitor`:

1. Read `src-capacitor/package.json`.
2. If `@capacitor/core`, `@capacitor/cli` and `@capacitor/app` (and `@capacitor/splash-screen`, if listed) all have the same major version, and it is 8 or 9, nothing is to do.
3. If the major versions differ, or the major version is not 8 or 9, tell the user. Then write the same range for each of these packages in `src-capacitor/package.json` and install. Use `^8.0.0` for Capacitor 8, the version of the Quasar template. Use `^9.0.0` only if the user asks for Capacitor 9. Capacitor 9 needs Node.js 24 or later.

   ```bash
   cd src-capacitor && npm install
   ```

If the user asks for Capacitor 9 and the check finds Capacitor 8, change the ranges to `^9.0.0` in the same way. Tell the user first that the Quasar template uses Capacitor 8.

Quasar adds the platform packages `@capacitor/android` and `@capacitor/ios` later, in the major version of the installed `@capacitor/cli`.

## Development

Start the development server with hot reload on a device or emulator:

```bash
npx quasar dev -m capacitor -T android
npx quasar dev -m capacitor -T ios
```

This automatically opens the native IDE (Android Studio or Xcode) where the app can be deployed to a device or emulator. The command keeps running, so start it in a second terminal or as a background process.

In a Capacitor 9 project (`@capacitor/core` 9 in `src-capacitor/package.json`), the web view on a device with Android 17 can show `net::ERR_LOCAL_NETWORK_PERMISSION_MISSING`. A Capacitor 9 app targets Android 17 and needs the permission `ACCESS_LOCAL_NETWORK` to load the dev server from the local network. Quasar sets `server.url` for the dev server and does not run `npx cap run --url`, so the Capacitor CLI does not grant the permission. The official guide [Live Reload on Android 17](https://capacitorjs.com/docs/v9/guides/live-reload#live-reload-on-android-17) has two workarounds. Both need the permission in `src-capacitor/android/app/src/main/AndroidManifest.xml`. Ask the user before this change, because the permission then is part of every build of the app.

## Building for Production

```bash
npx quasar build -m capacitor -T android
npx quasar build -m capacitor -T ios
```

## Using Capacitor Plugins

Capacitor plugins work the same way as in plain Vue — import them and use them with the Composition API. The only difference is initialization patterns.

Install a Capacitor plugin in `src-capacitor/`, not in the root of the project. The Capacitor packages are in `src-capacitor/package.json`. Read the major version of `@capacitor/core` there and name it in the install command, as Step 4 of the main skill says. Run `npx cap sync` in `src-capacitor/` too. The web code in `src/` can import a package that is installed in `src-capacitor/`.

### Boot Files for App-Wide Plugin Initialization

Quasar uses **boot files** for initialization logic that must run before the app starts. Use boot files for app-wide Capacitor plugin setup instead of `App.vue`.

Create a boot file for Capacitor plugin initialization:

```typescript
// src/boot/capacitor.ts
import { defineBoot } from '#q-app';
import { App } from '@capacitor/app';
import { Capacitor } from '@capacitor/core';

export default defineBoot(({ router }) => {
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

With `@quasar/app-vite` 2, the import is `import { defineBoot } from '#q-app/wrappers';`. With `@quasar/app-vite` 1, the import is `import { boot } from 'quasar/wrappers';` and the function is `boot(...)` in place of `defineBoot(...)`.

Register the boot file in `quasar.config.js` or `quasar.config.ts`:

```diff
- boot: [],
+ boot: ['capacitor'],
```

### PWA Elements in Quasar

If the project needs `@ionic/pwa-elements` for web fallback UI:

1. Install the package:

   ```bash
   npm install @ionic/pwa-elements
   ```

2. Create a boot file:

   ```typescript
   // src/boot/pwa-elements.ts
   import { defineBoot } from '#q-app';
   import { defineCustomElements } from '@ionic/pwa-elements/loader';

   export default defineBoot(() => {
     defineCustomElements(window);
   });
   ```

3. Register the boot file in `quasar.config.js` or `quasar.config.ts`:

   ```diff
   - boot: ['capacitor'],
   + boot: ['capacitor', 'pwa-elements'],
   ```

## Quasar-Specific Configuration

### Back Button (Quasar Built-In)

Quasar provides built-in back button handling via `quasar.config.js` or `quasar.config.ts`:

```javascript
// quasar.config.js
framework: {
  config: {
    capacitor: {
      backButton: true,       // Enable Quasar's back button handler
      backButtonExit: true,   // Exit app when no history (can also be an array of routes: ['/login', '/home'])
    }
  }
}
```

When using Quasar's built-in back button handling, do **not** also register a custom `backButton` listener — they will conflict.

### Splash Screen

Quasar auto-hides the splash screen by default. To control this manually:

```javascript
// quasar.config.js
capacitor: {
  hideSplashscreen: false, // Disable auto-hide to control it manually
}
```

Then hide it manually in a boot file or component:

```typescript
import { SplashScreen } from '@capacitor/splash-screen';

await SplashScreen.hide();
```

## Composables in Quasar

All composable patterns from the main skill (e.g., `useCamera`, `useNetwork`, `usePlatform`) work identically in Quasar. Place them in `src/composables/`.

## Running Native Commands

To run Capacitor CLI commands directly (e.g., `npx cap sync`), execute them from inside the `src-capacitor/` directory:

```bash
cd src-capacitor && npx cap sync
```

Or use the Quasar CLI equivalents when available.
