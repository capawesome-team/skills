# Live Update

Capacitor plugin for Over-the-Air (OTA) updates. Download and apply web asset bundles without app store submissions.

**Package:** `@capawesome/capacitor-live-update`
**Platforms:** Android, iOS, Electron (`@capawesome/capacitor-electron` >= 0.2.0)
**Documentation:** https://capawesome.io/docs/sdks/capacitor/live-update/

## Installation

```bash
npm install @capawesome/capacitor-live-update@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

### Android

#### Channel (optional)

For versioned channels, add to `android/app/build.gradle`:

```groovy
android {
    defaultConfig {
        resValue "string", "capawesome_live_update_default_channel", "production-" + defaultConfig.versionCode
    }
}
```

#### Variables

Optional variable in `android/variables.gradle`:

- `$kotlinxCoroutinesVersion` version of `org.jetbrains.kotlinx:kotlinx-coroutines-android` (default: `1.11.0`)

### iOS

#### Channel (optional)

For versioned channels, add to `ios/App/App/Info.plist`:

```xml
<key>CapawesomeLiveUpdateDefaultChannel</key>
<string>production-$(CURRENT_PROJECT_VERSION)</string>
```

#### Privacy Manifest

The plugin ships its own privacy manifest. Do not add an entry for the plugin to the privacy manifest of the app.

#### Ionic Live Update Provider SDK (optional)

Skip this unless the plugin is the live update provider of an Ionic Portals or Federated Capacitor app. The Ionic Live Update Provider SDK is not linked on iOS by default. Android needs no extra step.

If `ios/App/Podfile` exists (CocoaPods), add the `IonicProvider` subspec outside the `capacitor_pods` function:

```diff
 target 'App' do
   capacitor_pods
   # Add your Pods here
+  pod 'CapawesomeCapacitorLiveUpdate/IonicProvider', :path => '../../node_modules/@capawesome/capacitor-live-update'
 end
```

With Swift Package Manager, enable the `IonicProvider` package trait in `capacitor.config.json` (or the same keys in `capacitor.config.ts`):

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "swiftToolsVersion": "6.1",
        "packageTraits": {
          "@capawesome/capacitor-live-update": ["IonicProvider"]
        }
      }
    }
  }
}
```

Full guide, including native Ionic Portals hosts: https://github.com/capawesome-team/capacitor-plugins/blob/main/packages/live-update/docs/ionic-live-update-provider-sdk-integration.md

### Electron

Requires `@capawesome/capacitor-electron` >= 0.2.0. No additional configuration is required; sync with the full package name (`npx cap sync @capawesome/capacitor-electron`). The app version is `version` in `electron/package.json`, only `zip` bundles are delivered, and the rollback is kill-safe (performed on the next start if the app quits before `ready()`). Bundles and state are stored in the `capawesome-live-update` directory inside the app's `userData` directory.

#### Channel (optional)

For versioned channels, add to `electron/capacitor.electron.config.ts` (takes precedence over `defaultChannel` in the Capacitor config):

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

## Configuration

In `capacitor.config.ts`:

```typescript
/// <reference types="@capawesome/capacitor-live-update" />

import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    LiveUpdate: {
      appId: '6e351b4f-69a7-415e-a057-4567df7ffe94',
      autoDeleteBundles: true,
      autoUpdateStrategy: 'background',
      defaultChannel: 'production',
      readyTimeout: 10000,
    },
  },
};

export default config;
```

Key config options:

- `appId`: Capawesome Cloud app ID (a UUID). This is not the app identifier such as `com.example.app`.
- `autoUpdateStrategy`: `'none'` (default) or `'background'`. With `'background'` the plugin downloads and applies updates at app start and when the app resumes, if the last check was more than 15 minutes ago.
- `defaultChannel`: Default update channel.
- `readyTimeout`: Milliseconds to wait for `ready()` before rollback (default: `0` = disabled). Recommended: `10000`.
- `autoDeleteBundles`: Auto-delete unused bundles after `ready()` (default: `false`).
- `autoBlockRolledBackBundles`: Block bundles that caused rollbacks, up to 100 bundles (default: `false`). Has no effect if `readyTimeout` is `0`.
- `publicKey`: PEM-encoded RSA public key for bundle integrity verification.
- `httpTimeout`: HTTP request timeout in ms (default: `60000`).
- `serverDomain`: API domain of the Capawesome Cloud server without scheme or path (default: `'api.cloud.capawesome.io'`). Only set it for a self-hosted reverse proxy.

## Usage

### Sync with Capawesome Cloud

```typescript
import { LiveUpdate } from '@capawesome/capacitor-live-update';

const sync = async () => {
  const result = await LiveUpdate.sync({ channel: 'production-5' });
  if (result.nextBundleId) {
    await LiveUpdate.reload();
  }
};
```

### Download the latest bundle without applying it

`downloadLatestBundle()` downloads and verifies the latest bundle from Capawesome Cloud without setting it as the next bundle. Use it instead of `sync()` if the app decides on its own when a bundle is used, for example after the user has confirmed the update.

```typescript
import { LiveUpdate } from '@capawesome/capacitor-live-update';

const downloadLatestBundle = async () => {
  const result = await LiveUpdate.downloadLatestBundle({ channel: 'production-5' });
  if (result.bundleId) {
    await LiveUpdate.setNextBundle({ bundleId: result.bundleId });
  }
};
```

`bundleId` is `null` if no bundle is available, the latest bundle is blocked or the app already runs it. A bundle that is already on the device is not downloaded again. The call rejects with `SYNC_IN_PROGRESS` while a sync or another download of the latest bundle runs. If `autoDeleteBundles` is enabled, call `setNextBundle(...)` before the next `ready()` call. Otherwise the downloaded bundle is deleted as unused.

### Manual Bundle Management

```typescript
// Download a self-hosted bundle
await LiveUpdate.downloadBundle({
  url: 'https://example.com/1.0.0.zip',
  bundleId: '1.0.0',
});

// Set the next bundle
await LiveUpdate.setNextBundle({ bundleId: '1.0.0' });

// Reload to apply
await LiveUpdate.reload();

// Reset to default bundle
await LiveUpdate.reset();
```

### Ready Signal

```typescript
const ready = async () => {
  const result = await LiveUpdate.ready();
  if (result.rollback) {
    console.log('App was reset to default bundle.');
  }
};
```

### Other methods

- `fetchLatestBundle()` returns the latest bundle of the channel without downloading it. Compare its `bundleId` with the `bundleId` of `getCurrentBundle()` and of `getNextBundle()`. Its `artifactType`, `checksum`, `downloadUrl` and `signature` are only set for a self-hosted bundle. Pass them to `downloadBundle()`. For a bundle hosted on Capawesome Cloud they are not set. Use `downloadLatestBundle()` to download such a bundle.
- `getChannel()`, `setChannel()`, `fetchChannels()`: read, persist and list channels. `fetchChannels()` only works for apps with public channels enabled.
- `getConfig()`, `setConfig()`, `resetConfig()`: runtime configuration. It persists across app restarts and is reset when the native app is updated.
- `getBlockedBundles()`, `clearBlockedBundles()`: bundles blocked by `autoBlockRolledBackBundles`.
- `isSyncing()`, `getDownloadedBundles()`, `deleteBundle()`, `getDeviceId()`, `setCustomId()`, `getVersionCode()`, `getVersionName()`. `getBundles()` is deprecated. Use `getDownloadedBundles()`.
- Events: `downloadBundleProgress`, `nextBundleSet`, `reloaded`.

## Notes

- This file covers the plugin only. To create the app in Capawesome Cloud, set up channels and upload bundles, use the `capawesome-cloud` skill.
- The Android and iOS channel settings are native changes. They reach users with the next native build, not with a live update.
- Call `ready()` as soon as the app is usable to prevent rollback when `readyTimeout` is configured.
- Live updates only work for binary-compatible changes (HTML, CSS, JS). Native code changes require an app store submission.
- Do not use Live Reload during testing; it bypasses the local file system.
- Channel priority (lowest to highest): Capacitor config `defaultChannel`, native config, `setChannel()`, `sync()` channel parameter.
- Capawesome Cloud forced channel assignments override all other channel settings.
- The Live Update plugin is **not compatible with service workers**. Service workers cache web assets and intercept network requests, which prevents live updates from being applied correctly. Disable service worker registration on native platforms (Android and iOS).

  **Angular:** When using `provideServiceWorker`, set `enabled` to `Capacitor.getPlatform() === 'web'`:

  ```typescript
  import { Capacitor } from '@capacitor/core';
  import { provideServiceWorker } from '@angular/service-worker';

  provideServiceWorker('ngsw-worker.js', {
    enabled: Capacitor.getPlatform() === 'web',
  }),
  ```

  **Other frameworks:** If the service worker cannot be disabled at registration time, unregister it on native platforms:

  ```typescript
  import { Capacitor } from '@capacitor/core';

  if (Capacitor.isNativePlatform() && 'serviceWorker' in navigator) {
    navigator.serviceWorker.getRegistrations().then((registrations) => {
      for (const registration of registrations) {
        registration.unregister();
      }
    });
  }
  ```
