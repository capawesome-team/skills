# Live Update Plugin API Reference

The Capacitor and Cordova plugins share the same methods. The runtime access differs:

- **Capacitor** — `import { LiveUpdate } from "@capawesome/capacitor-live-update";` then call `LiveUpdate.<method>()`.
- **Cordova** — access via `cordova.plugins.LiveUpdate.<method>()` after the `deviceready` event has fired. For TypeScript typings: `import type { LiveUpdatePlugin } from "@capawesome/cordova-live-update";`.

The method signatures below use the Capacitor `LiveUpdate` object; for Cordova, replace `LiveUpdate` with `cordova.plugins.LiveUpdate`.

> **"Since" versions:** These markers show when a feature was introduced on the main line of the plugin. They do not say what a Capacitor 6 or 7 release holds. The `v6-lts` and `v7-lts` releases can lack features of the v8 line, for example Electron support. On Capacitor 6 or 7, check the README of the installed version (`node_modules/@capawesome/capacitor-live-update/README.md`) before using a feature whose "Since" version is higher than the installed version, for example a feature marked 8.x. Always install the latest release of the app's dist-tag.

> `getBundles()` is deprecated — use `getDownloadedBundles()` instead.

> All methods work on Android, iOS and Electron (Capacitor) and on Android and iOS (Cordova). They do not work on the web platform.

> The Cordova plugin documents the events `downloadBundleProgress` and `nextBundleSet`. Before using the `reloaded` event, the `ErrorCode` values, or result fields marked with a version of 8.3.0 or higher in a Cordova app, check https://capawesome.io/docs/sdks/cordova/live-update/.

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

Fetch the latest bundle from Capawesome Cloud, download it, and set it as the next bundle. Call `reload()` or restart the app to apply. `nextBundleId` is `null` if the app is up-to-date. `customProperties` holds the custom properties of the next bundle when it has some. Since 8.9.0.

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

Fetch metadata about the latest bundle without downloading. Returns `{ bundleId, artifactType, downloadUrl, customProperties, channel, checksum, signature }`. `bundleId` is `null` if no bundle available.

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

Download a bundle from a URL. The call fails with the error code `BUNDLE_ALREADY_EXISTS` if a bundle with the same identifier is already on the device. The value `public` is reserved and cannot be used as `bundleId`. `checksum` and `signature` are only supported for the `zip` artifact type. On Electron only `zip` is supported.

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

Check if a sync is in progress. Since 7.4.0.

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
| `SyncInProgress` | `SYNC_IN_PROGRESS` | A sync is already in progress. |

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

Full reference: https://capawesome.io/docs/sdks/capacitor/live-update/
