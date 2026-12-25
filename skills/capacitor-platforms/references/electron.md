# Electron Platform Reference

Package: [`@capawesome/capacitor-electron`](https://capawesome.io/docs/sdks/capacitor/electron.md) (MIT). Maximum plugin compatibility and web-bundle update support, at the cost of larger binaries (bundled Chromium).

## Compatibility

| Platform version | Capacitor version | Electron version | Status |
| ---------------- | ----------------- | ---------------- | ------ |
| 0.x | 6 and later | 28 and later | Active support |

There is no upper Electron bound. To update Electron, change the `electron` version in `electron/package.json` and run `npm install` in `electron/`.

On Capacitor 6 and 7, the Capacitor CLI ignores the exit code of platform hooks, so a failing `npx cap sync` still reports success — check the log output for `[capacitor-electron]` errors. Capacitor 8 fails the command properly.

## Scaffold Layout

`npx cap add @capawesome/capacitor-electron` creates an `electron/` directory containing only user-owned files:

| File | Purpose |
| --- | --- |
| `main.ts` | ~5 lines: imports the runtime and starts the app |
| `capacitor.electron.config.ts` | Typed platform options (window, CSP, deep links, hooks) |
| `electron-builder.config.js` | Packaging configuration |
| `package.json` | Electron/electron-builder/TypeScript devDependencies, the `build`/`start`/`pack` scripts, and the app `version` and `productName` |
| `tsconfig.json` | TypeScript configuration for `main.ts` and the platform config |
| `assets/` | App icons and the splash screen |

All runtime logic lives in the npm package and updates via `npm update`.

After `cap add`, install the Electron dependencies once (`cd electron && npm install && cd ..`). This generates `electron/package-lock.json`. Commit it. Then add a `postinstall` script to the app's root `package.json` so the dependencies stay in sync with the main app dependencies:

```json
{
  "scripts": {
    "postinstall": "cd electron && npm ci && cd .."
  }
}
```

## Commands

Always pass the full package name:

```bash
# Copy web assets and regenerate the plugin manifest
npx cap sync @capawesome/capacitor-electron

# Run the app (uses server.url for live reload when configured)
npx cap run @capawesome/capacitor-electron

# Open the built app
npx cap open @capawesome/capacitor-electron
```

## Monorepos

The platform works in a monorepo, for example with npm, pnpm or Yarn workspaces or with Nx. The dependencies of the app are read from the nearest `package.json` in the Capacitor project or above it. Plugins are also found in a `node_modules` folder above the Capacitor project.

In an **Nx workspace**, the Capacitor CLI reads the scripts of a platform from the `package.json` in the workspace root. Add these scripts to it. Without them, Capacitor CLI commands such as `npx cap add @capawesome/capacitor-electron` do nothing:

```diff
 {
   "scripts": {
+    "capacitor:add": "node ./dist/cli/index.js add",
+    "capacitor:copy": "node ./dist/cli/index.js copy",
+    "capacitor:update": "node ./dist/cli/index.js update",
+    "capacitor:open": "node ./dist/cli/index.js open",
+    "capacitor:run": "node ./dist/cli/index.js run"
   }
 }
```

The Capacitor CLI runs these scripts inside the platform package, so use the paths exactly as shown.

If the `postinstall` script is used in the workspace root, point it to the `electron` folder of the app, for example `cd apps/my-app/electron && npm ci && cd ../../..`.

## Configuration

Typed options in `electron/capacitor.electron.config.ts`:

```typescript
import { defineConfig } from '@capawesome/capacitor-electron/config';

export default defineConfig({
  window: {
    width: 1200,
    height: 800,
    minWidth: 800,
    minHeight: 600,
  },
  deepLinks: {
    scheme: 'myapp',
  },
});
```

Available top-level options: `scheme` (default `'capacitor-electron'`), `hostname` (default `'localhost'`), `window` (size/min/max, `backgroundColor`, `fullscreen`, `statePersistence`, `titleBarStyle`, `showOnLaunch`), `csp` (`policy` and `devPolicy` overrides), `deepLinks` (`scheme`), `splashScreen`, `plugins`, `singleInstance` (default `true`), and `hooks`.

Extension happens through typed options and the hooks nested under the `hooks` key (`beforeReady`, `windowFactory`, `onWindowCreated`) — never by owning runtime code. The security defaults (sandboxed renderer, context isolation, strict Content-Security-Policy, validated IPC) are not configurable; `windowFactory` must not weaken the mandatory security window options.

The app is served from `capacitor-electron://localhost`. Web storage such as `localStorage` and IndexedDB is tied to this origin, so changing `scheme` or `hostname` of a released app makes existing web storage unreachable.

### Plugin Configuration

The `plugins` section of `electron/capacitor.electron.config.ts` holds plugin configuration that is specific to Electron. It plays the role that an Android string resource or an iOS `Info.plist` key plays on mobile. The file is executable TypeScript, so values can be computed in code.

It is merged over the `plugins` section of the Capacitor config **shallowly, per plugin key, and this section wins**. Keys set here override the same keys in `capacitor.config.ts`. Keys that are not mentioned are kept. Everything outside `plugins` is untouched.

```typescript
import { defineConfig } from '@capawesome/capacitor-electron/config';
import packageJson from './package.json';

export default defineConfig({
  plugins: {
    LiveUpdate: {
      defaultChannel: `production-${packageJson.version}`,
    },
  },
});
```

Importing `./package.json` requires `resolveJsonModule` in `electron/tsconfig.json`. The scaffold already enables it.

## Live Reload

Set `server.url` in the Capacitor config to the dev server and run the platform:

```typescript
// capacitor.config.ts
const config: CapacitorConfig = {
  server: {
    url: 'http://localhost:5173',
  },
};
```

```bash
npx vite &
npx cap run @capawesome/capacitor-electron
```

Dev mode applies a documented, dev-only CSP relaxation (inline scripts, eval, websockets) and reconnects automatically when the dev server restarts. Remove `server.url` to serve built web assets again.

## Deep Links

Declare the scheme in the platform configuration (see above) and listen with the standard `@capacitor/app` plugin:

```typescript
import { App } from '@capacitor/app';

await App.addListener('appUrlOpen', ({ url }) => {
  console.log('App opened with URL:', url);
});
```

Deep links opened while the app runs are routed to the running instance (single instance is enforced by default); the launch URL is available via `App.getLaunchUrl()`.

The platform also emits the `appStateChange`, `pause` and `resume` events of `@capacitor/app`, like on mobile.

## Splash Screen

The platform runs the `load()` hook of every plugin before the main window is shown. A splash screen covers that gap.

A splash screen is shown automatically when a splash file exists in the `electron/` directory. Two files are looked up, in this order:

1. `electron/assets/splash.html`
2. `electron/assets/splash.png`

The scaffold ships a neutral `assets/splash.html` by default. To change the behavior, add `splashScreen` to `electron/capacitor.electron.config.ts`:

```typescript
import { defineConfig } from '@capawesome/capacitor-electron/config';

export default defineConfig({
  splashScreen: {
    path: 'assets/splash.html',
    width: 400,
    height: 300,
    backgroundColor: '#ffffff',
    minimumDurationMs: 0,
  },
});
```

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `enabled` | `boolean` | shown when a splash file exists | `false` disables the splash screen. `true` requires a splash file, and boot fails if none is found. |
| `path` | `string` | `assets/splash.html`, `assets/splash.png` | Splash file relative to the `electron/` directory. Either an `.html` file or an image (`.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.webp`). |
| `width` | `number` | `400` | Window width in pixels. |
| `height` | `number` | `300` | Window height in pixels. |
| `backgroundColor` | `string` | `'#ffffff'` | Window background and the canvas behind an image splash. |
| `minimumDurationMs` | `number` | `0` | Minimum time the splash stays visible. |

The splash files live under `assets/`. The scaffolded `electron-builder.config.js` includes `assets/**/*` in `files`, so the splash ships inside the packaged app. Keep that entry when changing the config. Without it the splash works in development but is missing from packaged binaries.

## Debugging

The platform keeps Electron's default application menu. The user opens the Chromium DevTools via **View > Toggle Developer Tools**, or with Cmd+Option+I on macOS and Ctrl+Shift+I on Windows and Linux.

To open the DevTools automatically on launch, use the `onWindowCreated` hook:

```typescript
import { defineConfig } from '@capawesome/capacitor-electron/config';

export default defineConfig({
  hooks: {
    onWindowCreated: (window) => {
      window.webContents.openDevTools();
    },
  },
});
```

Output of the main process, including plugin logs, appears in the terminal that started `npx cap run @capawesome/capacitor-electron`.

## Tray Icon

Use the `onWindowCreated` hook together with Electron's `Tray` and `Menu` APIs:

```typescript
import { defineConfig } from '@capawesome/capacitor-electron/config';
import { app, Menu, Tray } from 'electron';
import { join } from 'path';

export default defineConfig({
  hooks: {
    onWindowCreated: (window) => {
      const tray = new Tray(join(app.getAppPath(), 'assets', 'tray-icon.png'));
      tray.setContextMenu(
        Menu.buildFromTemplate([
          { label: 'Show', click: () => window.show() },
          { label: 'Hide', click: () => window.hide() },
          { type: 'separator' },
          { label: 'Quit', click: () => app.quit() },
        ]),
      );
    },
  },
});
```

Place the tray icon under `electron/assets/`. To start the app minimized to the tray, set `window.showOnLaunch: false`, so the main window is created hidden.

## Plugin Support

- Plugins with a **web implementation** work unchanged via automatic fallback.
- Plugins with a dedicated **electron implementation** get native (Node) capability.
- Plugins that only ship iOS and Android native code do **not** work.

Capawesome plugins with an Electron implementation include the Live Update plugin (`@capawesome/capacitor-live-update`) and the SQLite plugin (`@capawesome-team/capacitor-sqlite`).

### Plugin Development Contract

Plugins declare their electron implementation via `package.json`. `src` is optional and defaults to `electron`:

```json
{
  "capacitor": {
    "electron": { "src": "electron" }
  }
}
```

The implementation is an ES module at `<src>/dist/plugin.mjs` exporting plugin classes. The static `__capacitorElectronPlugin` property (`{ name: string; methods: string[] }`) is the contract, so plugins need no build-time dependency on the platform package.

Recommended way: extend the `ElectronPlugin` base class. Add `@capawesome/capacitor-electron` to the plugin as a **devDependency** (for the types) and as an **optional peerDependency** (for the runtime value):

```typescript
import { ElectronPlugin, defineElectronPlugin } from '@capawesome/capacitor-electron/plugin';

class SqliteImpl extends ElectronPlugin {
  // Optional lifecycle hook. Awaited by the platform before the first window loads.
  async load() {}

  async open(options) {}
  async query(options) {}
}

export const Sqlite = defineElectronPlugin(
  { name: 'Sqlite', methods: ['open', 'query'] },
  SqliteImpl,
);
```

Without any dependency on the platform package, set the static property by hand:

```typescript
class SqliteImpl {
  constructor({ config, services, notifyListeners }) {}
  async load() {}
  async open(options) {}
  async query(options) {}
}

SqliteImpl.__capacitorElectronPlugin = {
  name: 'Sqlite',
  methods: ['open', 'query'],
};

export { SqliteImpl as Sqlite };
```

Rules of the contract:

- The `methods` array is the entire bridged surface. Anything not listed stays internal to the main process. A declared method that is missing on the class fails loudly at boot.
- `load()` runs once after construction and is awaited before the first application window loads. It is a lifecycle hook and must **not** be listed in `methods`. Listing it is rejected at boot. A rejected or thrown `load()` fails the app boot.
- The constructor context provides `config` (the Capacitor configuration of the app), `notifyListeners(eventName, data)` and `services` (currently `services.bundles`).
- On the web side, `registerPlugin('Sqlite', { web: ... })` works without an `electron` key. The web implementation is the fallback for platforms the plugin does not cover.
- Implementations written for the old `@capacitor-community/electron` platform are **not** loaded.

## Packaging

```bash
cd electron && npm run pack
```

The `pack` script runs compile (`tsc`), **vendor** (`capacitor-electron vendor` — copies the platform runtime, every plugin's electron implementation, and their dependency closure into `electron/vendor/`, mapped to `node_modules` inside the packaged app), and `electron-builder`. Code signing, notarization, and targets (dmg/msi/nsis/AppImage/deb) are standard electron-builder configuration in the user-owned `electron-builder.config.js`. Electron Forge is a supported alternative: run `capacitor-electron vendor` before packaging and include `vendor/node_modules` as the app's `node_modules`.

Native Node addons are **not** rebuilt automatically — the vendor step detects and reports them, but they must be rebuilt against Electron's ABI (e.g. with `@electron/rebuild`).

## App Updates

Two independent layers:

- **Binary updates** (Electron, runtime, native modules): use [`electron-updater`](https://www.electron.build/auto-update), wired in the user-owned `main.ts`.
- **Web-bundle updates (Live Updates)**: supported via Capawesome Cloud and `@capawesome/capacitor-live-update` **>= 8.5.0** on **Capacitor 8 or later** with platform version **>= 0.2.0**. Install version 9 of the plugin in a Capacitor 9 project and version 8 in a Capacitor 8 project. The Capacitor 6 and 7 LTS releases of the Live Update plugin do not include the Electron implementation.
- **Bundle-serving primitive**: plugin implementations can access `services.bundles` (`getActiveBundlePath()`, `setActiveBundle(dir | null)`), an in-memory switch of the served directory that reloads the app windows. The platform persists nothing and never rolls back; download, persistence, rollback, channels, and verification are provided by the Live Update plugin.

### Live Updates on Electron

The desktop app uses the **same Capawesome Cloud app and app ID** as the mobile app. The plugin reads the same `LiveUpdate` section of the Capacitor configuration. `npx cap sync @capawesome/capacitor-electron` registers the Electron implementation automatically. Follow the `capawesome-cloud` skill for the general setup (create the app, install and configure the plugin, publish a bundle). These points are specific to Electron:

- **App version**: The app version is `version` in `electron/package.json`. The plugin reports it as `versionCode` and as `versionName`. The scaffold starts at `0.0.0`. Bump it for every desktop release, or version constraints and versioned channels cannot tell the releases apart.
- **Versioned channel**: Set `defaultChannel` under `plugins.LiveUpdate` in `electron/capacitor.electron.config.ts`, as shown in "Plugin Configuration" above.
- **Artifact type**: Electron devices only receive `zip` bundles. Delta updates (`manifest` artifact type) are not available.
- **Version constraints**: Restrict a bundle to Electron app versions with `--electron-min`, `--electron-max` and `--electron-eq` of `apps:liveupdates:upload`. The value has the format `major[.minor[.patch]]`. Prerelease suffixes are not supported in the flags. `--electron-eq` marks the app version whose binary already includes the bundle. The Electron flags are independent of the `--android-*` and `--ios-*` flags.
- **Storage**: Bundles and state live in the `capawesome-live-update` directory inside the app's `userData` directory.
- **Binary changes**: Changes to the `electron/` project, to Electron itself or to a plugin's Electron implementation need a new desktop release.

Publish a bundle. Pass all values as options, so the CLI asks no questions. `<WEB_ASSETS_DIR>` is the `webDir` of `capacitor.config`, for example `dist`, `www` or `dist/<project-name>/browser`:

```bash
npm run build
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel production-1.2.0 --yes
```

Troubleshooting:

- **Every desktop release reports version `0.0.0`**: The `version` in `electron/package.json` was never changed. Bump it for every release.
- **A `manifest` bundle is not delivered**: Upload with the default `zip` artifact type.
- **The app runs an old bundle after a desktop update**: This is expected. The plugin resets to the packaged bundle when the app version changes and picks up the next matching bundle on the following check.
- **Reading the plugin logs**: The plugin logs with a `[LiveUpdate]` prefix to the main process output, which is the terminal that started `npx cap run @capawesome/capacitor-electron`.
- **Resetting the plugin state**: Quit the app and delete the `capawesome-live-update` directory inside the app's `userData` directory.

Docs: https://capawesome.io/docs/cloud/live-updates/electron.md

## Migration from `@capacitor-community/electron`

The platform replaces `@capacitor-community/electron`. The scaffold is minimal and user-owned, and plugin implementations use the contract above.

1. Inventory what the user customized in the existing `electron/` directory before touching it: icons, the electron-builder configuration, the `name` and `productName` in `electron/package.json`, and any code added to the generated runtime files (window options, deep links, tray, menus, splash screen). Copy `electron/` to a backup folder outside the project tree or commit the current state first.
2. Remove the old platform and its `electron/` directory. Ask the user to confirm before deleting:
   ```bash
   npm uninstall @capacitor-community/electron
   rm -rf electron
   ```
3. Add this platform:
   ```bash
   npm install @capawesome/capacitor-electron
   npx cap add @capawesome/capacitor-electron
   cd electron && npm install && cd ..
   ```
4. Re-apply the customizations through the typed options in `electron/capacitor.electron.config.ts` (window options, deep-link scheme, CSP overrides, tray and menu via hooks). Do not edit runtime code. Restore the icons to `electron/assets/` and the electron-builder settings to `electron/electron-builder.config.js`.
5. Sync and run, always with the full package name:
   ```bash
   npx cap sync @capawesome/capacitor-electron
   npx cap run @capawesome/capacitor-electron
   ```

Points that decide whether existing users keep their data:

- **Files in `userData`** (for example SQLite databases) are stored in a directory named after `productName` in `electron/package.json`, or after `name` if `productName` is missing. The new `electron/package.json` sets `productName` to the `appName`, which the old platform used as `name` by default. If the old `electron/package.json` used another `productName` or `name`, set `productName` in the new `electron/package.json` to that value.
- **Web storage** (`localStorage`, IndexedDB) is tied to the origin. The old platform served the app from `capacitor-electron://-`. This platform serves it from `capacitor-electron://localhost`. To keep existing web storage, set `hostname: '-'` in `electron/capacitor.electron.config.ts`.

Other differences:

- **Deep links** need no hand-written runtime code. Declare the scheme in the platform config and listen to the `appUrlOpen` event of `@capacitor/app`.
- **Splash screen**: `assets/splash.png` is picked up unchanged. For a custom `splashScreenImageName` such as `x.gif`, rename the file to `assets/splash.png` or set `splashScreen: { path: 'assets/x.gif' }`.
- **Tray**: The options `trayIconAndMenuEnabled` and `hideMainWindowOnLaunch` no longer exist. Build the tray with the `onWindowCreated` hook and use `window.showOnLaunch: false` (see "Tray Icon").
- **Plugins** must provide an electron implementation for the contract of this platform. Implementations written for the old platform are not loaded. Plugins whose web implementation is sufficient keep working through the fallback. List the plugins of the app and tell the user which ones lose their Electron implementation.

## Limitations

Inherent trade-offs, not bugs. Tell the user before they commit:

- **Binary size and memory.** Every app ships its own Chromium and Node: roughly 80 to 150 MB installed and a matching memory footprint.
- **Plugins need an electron implementation** or a sufficient web implementation. iOS and Android native code does not translate.
- **Native Node addons are not rebuilt automatically.**
- **Always pass the platform name to the Capacitor CLI.** A bare `npx cap sync` only processes iOS, Android and web.
- **Desktop is not mobile.** APIs like geolocation permission prompts, status bars, or app-store review flows have no desktop equivalent.
