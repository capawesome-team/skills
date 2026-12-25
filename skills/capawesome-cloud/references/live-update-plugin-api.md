# Live Update Plugin API Reference

The Capacitor and Cordova plugins share the same methods. The runtime access differs:

- **Capacitor** — `import { LiveUpdate } from "@capawesome/capacitor-live-update";` then call `LiveUpdate.<method>()`.
- **Cordova** — access via `cordova.plugins.LiveUpdate.<method>()` after the `deviceready` event has fired. For TypeScript typings: `import type { LiveUpdatePlugin } from "@capawesome/cordova-live-update";`.

The method signatures below use the Capacitor `LiveUpdate` object; for Cordova, replace `LiveUpdate` with `cordova.plugins.LiveUpdate`.

> **"Since" versions:** These markers show when a feature was introduced on the main line of the plugin. They do not say what a Capacitor 6 or 7 release holds. The `v6-lts` and `v7-lts` releases can lack features of the newer lines, for example Electron support. On Capacitor 6 or 7, check the README of the installed version (`node_modules/@capawesome/capacitor-live-update/README.md`) before using a feature whose "Since" version is higher than the installed version, for example a feature marked 8.x. Always install the latest release of the app's dist-tag.

> `getBundles()` is deprecated — use `getDownloadedBundles()` instead.

> All methods work on Android, iOS and Electron (Capacitor) and on Android and iOS (Cordova). They do not work on the web platform.

> The methods below update the main web app. Version 9 of the Capacitor plugin also has the native class `LiveUpdateApp` for Android and iOS. It updates another web app in the same native app from native code. See "Native API" in `references/capawesome-live-update.md` of the `capacitor-plugins` skill.

> The Cordova plugin has the events `downloadBundleProgress` and `nextBundleSet`. It has no `reloaded` event. `downloadLatestBundle()`, the error codes, `customProperties` in the result of `sync()` and `channel` in the result of `fetchLatestBundle()` need version 0.3.0 or newer of the Cordova plugin. Read the installed version with `npm ls @capawesome/cordova-live-update`.

> `downloadLatestBundle()` needs version 9.0.0 or newer of the Capacitor plugin, and that version needs Capacitor 9. A Capacitor 6, 7 or 8 app has version 8.x or older. Never update the Capacitor plugin to 9.x in such an app to get the method.

## Methods

### ready()

```typescript
ready() => Promise<ReadyResult>
```

Notify the plugin that the app is ready. Call as early as possible to prevent rollback. Always call it before `sync()` or any other method that changes the bundle. Returns `{ currentBundleId, previousBundleId, rollback }`.

### sync(options?)

```typescript
sync(options?: { channel?: string }) => Promise<{ nextBundleId: string | null; customProperties?: { [key: string]: string } }>
```

Fetch the latest bundle from Capawesome Cloud, download it, and set it as the next bundle. Call `reload()` or restart the app to apply. `nextBundleId` is `null` if the app is up-to-date. `customProperties` holds the custom properties of the next bundle when it has some. Since 8.9.0 (Capacitor), 0.3.0 (Cordova).

The `channel` option overrides the channel for this single call. It is not persisted. A forced channel of the device in Capawesome Cloud wins over it.

### reload()

```typescript
reload() => Promise<void>
```

Reload the app to apply the next bundle immediately. Only the web view is reloaded. The native process is not restarted and the in-memory state of the app is lost. Web resources that hold an exclusive lock, such as IndexedDB or WebSockets, are not released on their own and can keep the new bundle from starting. Release them before the call, or apply the bundle at the next app start instead.

### reset()

```typescript
reset() => Promise<void>
```

Reset to the default (built-in) bundle. Call `reload()` or restart to apply.

### fetchLatestBundle(options?)

```typescript
fetchLatestBundle(options?: { channel?: string }) => Promise<FetchLatestBundleResult>
```

Fetch metadata about the latest bundle without downloading. Returns `{ bundleId, customProperties, channel }`. `bundleId` is `null` if no bundle available. The latest bundle can be the one that the app already runs, so compare `bundleId` with `getCurrentBundle()`.

The fields `artifactType`, `downloadUrl`, `checksum` and `signature` depend on the plugin version:

- **Capacitor plugin 9.0.0 or newer, Cordova plugin 0.3.0 or newer:** they are only set for a self-hosted bundle. Download the latest bundle of the channel with `downloadLatestBundle()`. It handles self-hosted bundles too.
- **Capacitor plugin 8.x or older, Cordova plugin 0.2.x or older:** `artifactType` and `downloadUrl` are set for every bundle. Pass every field that is set to `downloadBundle()`.

### downloadLatestBundle(options?)

```typescript
downloadLatestBundle(options?: { channel?: string }) => Promise<{ bundleId: string | null; customProperties?: { [key: string]: string } }>
```

Check for the latest bundle, download it and verify it. The bundle is not set as the next bundle. Call `setNextBundle()` with the returned `bundleId` to use it. A bundle that is already on the device is not downloaded again. Since 9.0.0 (Capacitor), 0.3.0 (Cordova). See "Advanced: Manual Fetch + Download" in `update-strategies.md` for the code.

`bundleId` is `null` if no bundle is available, if the latest bundle is blocked or if the app already runs it. Never pass this `null` to `setNextBundle()`, because that resets the app to the built-in bundle.

The call fails with the error code `SYNC_IN_PROGRESS` while a `sync()` or another `downloadLatestBundle()` runs. This includes the sync of the `background` auto update strategy.

If `autoDeleteBundles` (`AUTO_DELETE_BUNDLES` in Cordova) is enabled, call `setNextBundle()` before the next `ready()` call. Otherwise the downloaded bundle is deleted as unused.

### downloadBundle(options)

```typescript
downloadBundle(options: {
  url: string;
  bundleId: string;
  artifactType?: 'zip' | 'manifest';
  checksum?: string;
  signature?: string;
}) => Promise<void>
```

Download a bundle from a URL. Use it when the app passes the URL itself, or with a plugin version that has no `downloadLatestBundle()`. The call fails with the error code `BUNDLE_ALREADY_EXISTS` if a bundle with the same identifier is already on the device. The value `public` is reserved and cannot be used as `bundleId`. `checksum` and `signature` are only supported for the `zip` artifact type. On Electron only `zip` is supported.

### setNextBundle(options)

```typescript
setNextBundle(options: { bundleId: string | null }) => Promise<void>
```

Set the bundle to use after next reload/restart. Pass `null` to use the default bundle.

### deleteBundle(options)

```typescript
deleteBundle(options: { bundleId: string }) => Promise<void>
```

Delete a downloaded bundle.

### getBundles()

```typescript
getBundles() => Promise<{ bundleIds: string[] }>
```

Get all available bundle identifiers.

### getDownloadedBundles()

```typescript
getDownloadedBundles() => Promise<{ bundleIds: string[] }>
```

Get all downloaded bundle identifiers. Since 7.4.0.

### getCurrentBundle()

```typescript
getCurrentBundle() => Promise<{ bundleId: string | null }>
```

Get the current active bundle ID. `null` means default bundle.

### getNextBundle()

```typescript
getNextBundle() => Promise<{ bundleId: string | null }>
```

Get the next bundle ID. `null` means default bundle.

### setChannel(options)

```typescript
setChannel(options: { channel: string | null }) => Promise<void>
```

Set the update channel. Persisted across restarts. Pass `null` to remove.

### getChannel()

```typescript
getChannel() => Promise<{ channel: string | null }>
```

Get the currently resolved channel.

### fetchChannels(options?)

```typescript
fetchChannels(options?: { limit?: number; offset?: number; query?: string }) => Promise<{ channels: Array<{ id: string; name: string }> }>
```

Fetch available channels. Works only when channel discovery is enabled for the app (`npx @capawesome/cli apps:update --app-id <APP_ID> --channel-discovery true`). `limit` defaults to `50`. Meant for development and QA. Since 8.2.0.

### setCustomId(options)

```typescript
setCustomId(options: { customId: string | null }) => Promise<void>
```

Set a custom device identifier.

### getCustomId()

```typescript
getCustomId() => Promise<{ customId: string | null }>
```

### getDeviceId()

```typescript
getDeviceId() => Promise<{ deviceId: string }>
```

Get the unique device identifier.

### getVersionCode()

```typescript
getVersionCode() => Promise<{ versionCode: string }>
```

Get the native version code (`versionCode` on Android, `CFBundleVersion` on iOS, `version` from `electron/package.json` on Electron).

### getVersionName()

```typescript
getVersionName() => Promise<{ versionName: string }>
```

Get the native version name (`versionName` on Android, `CFBundleShortVersionString` on iOS, `version` from `electron/package.json` on Electron).

### isSyncing()

```typescript
isSyncing() => Promise<{ syncing: boolean }>
```

Check if a sync or a download of the latest bundle is in progress. Since 7.4.0.

### setConfig(options)

```typescript
setConfig(options: { appId?: string | null }) => Promise<void>
```

Update plugin config at runtime. Persisted across restarts. Auto-reset on native app update. Since 7.4.0.

### getConfig()

```typescript
getConfig() => Promise<{ appId: string | null; autoUpdateStrategy: 'none' | 'background' }>
```

Get current runtime config. Since 7.4.0.

### resetConfig()

```typescript
resetConfig() => Promise<void>
```

Reset runtime config to Capacitor config values. Since 7.4.0.

### getBlockedBundles()

```typescript
getBlockedBundles() => Promise<{ bundleIds: string[] }>
```

Get blocked bundle IDs. Since 7.4.0.

### clearBlockedBundles()

```typescript
clearBlockedBundles() => Promise<void>
```

Clear all blocked bundles. Since 7.4.0.

## Event Listeners

### downloadBundleProgress

```typescript
LiveUpdate.addListener('downloadBundleProgress', (event) => {
  // event: { bundleId, progress, downloadedBytes, totalBytes }
  console.log(`Download: ${Math.round(event.progress * 100)}%`);
});
```

### nextBundleSet

```typescript
LiveUpdate.addListener('nextBundleSet', (event) => {
  // event: { bundleId: string | null }
  console.log(`Next bundle set: ${event.bundleId}`);
});
```

### reloaded

```typescript
LiveUpdate.addListener('reloaded', () => {
  console.log('App was reloaded');
});
```

### removeAllListeners()

```typescript
LiveUpdate.removeAllListeners() => Promise<void>
```

Notes on the events:

- `downloadBundleProgress`: on Android and iOS the event is only sent if there is something to download and its size is known.
- `nextBundleSet`: sent when a bundle becomes the next bundle, through an automatic update or through `setNextBundle()`. Since 7.3.0.
- `reloaded`: sent after `reload()`. To check whether an update was applied, read the result of `ready()` instead. Since 7.4.0.

## Error Codes

The Capacitor plugin exports the enum `ErrorCode`. A rejected call carries one of these values in `error.code`. Since 8.9.0.

| `ErrorCode` | Value | Meaning |
| --- | --- | --- |
| `BundleAlreadyExists` | `BUNDLE_ALREADY_EXISTS` | A bundle with the given identifier already exists on the device. |
| `BundleNotFound` | `BUNDLE_NOT_FOUND` | No bundle with the given identifier exists on the device. |
| `RequestFailed` | `REQUEST_FAILED` | A request to the server failed: no connection, a timeout, a server error, or a failed download. |
| `SyncInProgress` | `SYNC_IN_PROGRESS` | A sync or a download of the latest bundle is already in progress. |

```typescript
import { ErrorCode, LiveUpdate } from "@capawesome/capacitor-live-update";

const sync = async () => {
  try {
    const result = await LiveUpdate.sync();
    return result.nextBundleId;
  } catch (error) {
    if (error.code === ErrorCode.RequestFailed) {
      return null;
    }
    throw error;
  }
};
```

The Cordova plugin has the same four values since 0.3.0. A rejected call gives an `Error` whose `code` holds the value as a string. The plugin exports no enum, so compare with the string. In TypeScript, read it with `(error as LiveUpdateError).code` and `import type { LiveUpdateError } from "@capawesome/cordova-live-update";`.

```javascript
const sync = async () => {
  try {
    const result = await cordova.plugins.LiveUpdate.sync();
    return result.nextBundleId;
  } catch (error) {
    if (error.code === "REQUEST_FAILED") {
      return null;
    }
    throw error;
  }
};
```

Before 0.3.0, a rejected call of the Cordova plugin gives a plain string and no code, so `error.code` is `undefined`. After an update to 0.3.0, replace every use of the rejected value as a string with `error.message`.

Full reference: https://capawesome.io/docs/sdks/capacitor/live-update.md
