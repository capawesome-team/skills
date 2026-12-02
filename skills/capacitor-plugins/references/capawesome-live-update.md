# Live Update

Capacitor plugin for Over-the-Air (OTA) updates. Download and apply web asset bundles without app store submissions.

**Package:** `@capawesome/capacitor-live-update`
**Platforms:** Android, iOS, Electron (Capacitor 8 only; `@capawesome/capacitor-electron` >= 0.2.0, plugin >= 8.5.0)
**Documentation:** https://capawesome.io/docs/sdks/capacitor/live-update/

## Installation

```bash
npm install @capawesome/capacitor-live-update
npx cap sync
```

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

Optional variables in `android/variables.gradle`:

- `$ionicLiveUpdateProviderVersion` version of `io.ionic:liveupdateprovider` (default: `1.0.0`)
- `$kotlinxCoroutinesVersion` version of `org.jetbrains.kotlinx:kotlinx-coroutines-android` (default: `1.11.0`)
- `$okhttp3Version` version of `com.squareup.okhttp3:okhttp` and `com.squareup.okhttp3:okhttp-brotli` (default: `5.3.2`)
- `$zip4jVersion` version of `net.lingala.zip4j:zip4j` (default: `2.11.5`)

### iOS

#### Channel (optional)

For versioned channels, add to `ios/App/App/Info.plist`:

```xml
<key>CapawesomeLiveUpdateDefaultChannel</key>
<string>production-$(CURRENT_PROJECT_VERSION)</string>
```

#### Privacy Manifest

Add `NSPrivacyAccessedAPICategoryUserDefaults` with the reason `CA92.1` to the privacy manifest (usually `ios/App/PrivacyInfo.xcprivacy`).

- If the file exists, add only the inner `<dict>` entry to its `NSPrivacyAccessedAPITypes` array.
- If the file does not exist, create `ios/App/PrivacyInfo.xcprivacy` with the content below. The file must also be part of the Xcode project. See https://capacitorjs.com/docs/ios/privacy-manifest and ask the user to add it in Xcode. The Live Update setup of the `capawesome-cloud` skill holds the full step.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>NSPrivacyAccessedAPITypes</key>
    <array>
      <!-- Add this dict entry to the array if the file already exists. -->
      <dict>
        <key>NSPrivacyAccessedAPIType</key>
        <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
        <key>NSPrivacyAccessedAPITypeReasons</key>
        <array>
          <string>CA92.1</string>
        </array>
      </dict>
    </array>
  </dict>
</plist>
```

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

With Swift Package Manager, enable the `IonicProvider` package trait in `capacitor.config.json` (or the same keys in `capacitor.config.ts`). This needs Capacitor CLI 8.3.0 or later and Xcode 16.3 or later:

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

Requires Capacitor 8, `@capawesome/capacitor-electron` >= 0.2.0, and plugin version >= 8.5.0. No additional configuration is required; sync with the full package name (`npx cap sync @capawesome/capacitor-electron`). The app version is `version` in `electron/package.json`, only `zip` bundles are delivered, and the rollback is kill-safe (performed on the next start if the app quits before `ready()`). Bundles and state are stored in the `capawesome-live-update` directory inside the app's `userData` directory.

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

- `fetchLatestBundle()` returns the latest bundle of the channel without downloading it. Compare its `bundleId` with `getCurrentBundle()`.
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
