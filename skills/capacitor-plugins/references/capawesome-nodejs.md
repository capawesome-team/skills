# Node.js

Run a full Node.js runtime inside a Capacitor app and exchange messages with it from the web layer.

**Package:** `@capawesome/capacitor-nodejs`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/nodejs.md

## Installation

```bash
npm install @capawesome/capacitor-nodejs@0.4
npx cap sync
```

This installs version 0.4, the version for Capacitor 9. In a Capacitor 8 project, use `@0.3`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

The plugin embeds the [Node.js for Mobile Apps](https://github.com/nodejs-mobile/nodejs-mobile) runtime binaries. They are **not** part of the npm package: the Android binaries are downloaded by the Gradle build, the iOS binaries during `npm install` (macOS only). Set `CAPACITOR_NODEJS_SKIP_DOWNLOAD=1` to skip the iOS download.

## Configuration

### Android

#### Variables

Optionally define in `android/variables.gradle` to use different runtime binaries:

- `$nodejsMobileAndroidUrl` download URL of the Android runtime binaries (default: GitHub release of `24.5.0-capawesome.1` from https://github.com/capawesome-team/nodejs-mobile/releases)
- `$nodejsMobileAndroidSha256` SHA-256 checksum of that download (default: checksum of the default download)

### iOS

This plugin supports Swift Package Manager only. It does not support CocoaPods. If `ios/App/Podfile` exists, the project must move to Swift Package Manager first. Use the skill `capacitor-app-spm-migration` for that, then install this plugin.

If dependencies were installed with lifecycle scripts disabled (`npm install --ignore-scripts`, or `npm config get ignore-scripts` prints `true`), the iOS runtime binaries are missing. Download them manually before building:

```bash
node node_modules/@capawesome/capacitor-nodejs/scripts/postinstall.js
```

### Plugin Configuration

In `capacitor.config.ts`:

```typescript
/// <reference types="@capawesome/capacitor-nodejs" />

import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    Nodejs: {
      nodeDir: 'custom-nodejs', // Node.js project dir, relative to `webDir` (default: 'nodejs')
      startMode: 'manual', // 'auto' | 'manual' (default: 'auto')
    },
  },
};

export default config;
```

## Usage

### Set up the Node.js project

The plugin runs the Node.js project located in the `nodejs` directory (see `nodeDir`) **inside the Capacitor `webDir`**. Make sure the web build copies it there, e.g. by placing it in the `public` directory of the web project:

```
my-app
├── capacitor.config.json   // webDir: 'dist'
└── src
    └── public
        └── nodejs
            ├── package.json   // "main": "index.js"
            └── index.js
```

The `main` field of the project's `package.json` defines the script that is executed.

### Communicate from Node.js

Inside the Node.js script, the built-in `bridge` module provides the channel to the Capacitor app:

```js
const { app, channel } = require('bridge');

channel.on('my-event', (...args) => {
  channel.post('my-response', 'Hello from Node.js!');
});

// Writable directory for persistent file storage.
const dataDir = app.datadir();

app.on('pause', (pauseLock) => pauseLock.release());
app.on('resume', () => {});
```

### Exchange messages from the Capacitor app

```typescript
import { Nodejs } from '@capawesome/capacitor-nodejs';

await Nodejs.addListener('ready', () => console.log('Runtime is ready.'));
await Nodejs.addListener('message', (event) => {
  console.log('Received:', event.eventName, event.args);
});

const { ready } = await Nodejs.isReady();

await Nodejs.send({
  eventName: 'my-event',
  args: ['Hello from Capacitor!'],
});
```

### Start the runtime manually

```typescript
import { Nodejs } from '@capawesome/capacitor-nodejs';

// Only available if `startMode` is set to 'manual'.
await Nodejs.start({
  args: ['--option', 'value'],
  env: { MY_ENV_VAR: 'value' },
  script: 'custom-main.js',
});
```

## Notes

- The runtime is considered ready as soon as the Node.js project has required the `bridge` module. Wait for `isReady()`/the `ready` event before calling `send(...)`.
- Store persistent data in `app.datadir()`. The Node.js project directory itself may be overwritten during app updates.
- To use npm packages, run `npm install --omit=dev` inside the Node.js project directory before building the web project. Bundling the project into a single file (e.g. with esbuild) improves startup time.
- Message arguments must be JSON-serializable.
- **Single instance**: the runtime can be started only once per app launch — there is no `stop()` and no restart. Send a custom `shutdown` message instead if work must be stopped.
- `child_process` is not supported. `process.exit()` is not allowed by the App Store guidelines.
- On iOS the JS engine runs interpreter-only (no JIT), so execution is slower than on Android.
- Embedding the runtime increases the app size by several tens of megabytes per CPU architecture.
- Native addons work on Android only, and only as prebuilds (see `node-gyp-build`).
- The plugin runs Node.js `24.5.0`. The runtime binaries are built from the Capawesome fork of Node.js for Mobile Apps (https://github.com/capawesome-team/nodejs-mobile).
