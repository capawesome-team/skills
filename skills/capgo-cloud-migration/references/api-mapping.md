# Capgo → Capawesome API Mapping

Complete mapping from `@capgo/capacitor-updater` (the `CapacitorUpdater` class) to `@capawesome/capacitor-live-update` (the `LiveUpdate` class). The Capgo side was checked against `@capgo/capacitor-updater` v8.50.2. The Capawesome side was checked against `@capawesome/capacitor-live-update` 8.10.0 and its [API reference](https://capawesome.io/docs/sdks/capacitor/live-update.md).

All `LiveUpdate` methods are available on Android, iOS, and Electron. They are not available on the web.

## Methods

| Capgo (`CapacitorUpdater`) | Capawesome (`LiveUpdate`) | Notes |
|---|---|---|
| `notifyAppReady()` | `ready()` | Call it as early as possible at app start, and always before `sync()` or any other method that changes the bundle. Returns `{ currentBundleId, previousBundleId, rollback }` instead of `{ bundle }`. The automatic rollback only works if `readyTimeout` is above `0` |
| `getLatest(options?)` | `fetchLatestBundle(options?)` | Both accept `{ channel }`. Result fields: `version` → `bundleId` (`null` if there is no bundle), `url` → `downloadUrl`. Also returns `artifactType`, `channel`, `checksum`, `signature`, `customProperties`. With version 9 or newer of the plugin, `artifactType`, `checksum`, `downloadUrl` and `signature` are only set for a self-hosted bundle. For a bundle on Capawesome Cloud, use `downloadLatestBundle()` in place of `getLatest()` and `download()` |
| `download({ url, version, checksum?, sessionKey? })` | `downloadBundle({ url, bundleId, artifactType?, checksum?, signature? })` | Pass the values returned by `fetchLatestBundle()`, including `artifactType`. Rejects with `BUNDLE_ALREADY_EXISTS` if the bundle is already on the device |
| `next({ id })` | `setNextBundle({ bundleId })` | Applied on the next reload or app start. `bundleId: null` selects the built-in bundle |
| `set({ id })` | `setNextBundle({ bundleId })` + `reload()` | Capgo's `set()` reloads at once. Use two calls |
| `reload()` | `reload()` | Reloads the web view only. The in-memory state of the app is lost |
| `reset(options?)` | `reset()` + `reload()` | Capawesome resets to the built-in bundle and needs a `reload()` call (or an app restart) to apply it. No `toLastSuccessful` / `usePendingBundle` equivalent |
| `list(options?)` | `getBundles()` | Returns `{ bundleIds: string[] }` instead of `BundleInfo[]` objects. `getDownloadedBundles()` returns the same and exists from version 7.4.0 |
| `delete({ id })` | `deleteBundle({ bundleId })` | |
| `current()` | `getCurrentBundle()` | Returns `{ bundleId }` (`null` = built-in bundle). For the native version, use `getVersionName()` / `getVersionCode()` |
| `getNextBundle()` | `getNextBundle()` | Returns `{ bundleId: string \| null }` instead of `BundleInfo \| null` |
| `setChannel({ channel, triggerAutoUpdate? })` | Prefer `sync({ channel })` or `fetchLatestBundle({ channel })`. Use `setChannel({ channel })` only for a channel that must be kept across app restarts | No "self-assign" setting on the server is needed. `sync({ channel })` also covers `triggerAutoUpdate: true` |
| `unsetChannel(options?)` | `setChannel({ channel: null })` | |
| `getChannel()` | `getChannel()` | Returns `{ channel }` only (no `status`/`allowSet`). The value is `null` if no channel is set |
| `listChannels()` | `fetchChannels(options?)` | Needs channel discovery, turned on with `npx @capawesome/cli apps:update --app-id <APP_ID> --channel-discovery true`. Returns `{ channels: { id, name }[] }`. Exists from version 8.2.0 |
| `setCustomId({ customId })` | `setCustomId({ customId })` | Capawesome also accepts `null` to remove the custom ID. `getCustomId()` reads it |
| `getDeviceId()` | `getDeviceId()` | Same purpose |
| `getBuiltinVersion()` | `getVersionName()` | Native version name. Use `getVersionCode()` for the version code |
| `getAppId()` / `setAppId({ appId })` | `getConfig()` / `setConfig({ appId })` | Kept across restarts and reset when the native app is updated. `resetConfig()` restores the Capacitor config values |
| `isAutoUpdateEnabled()` / `isAutoUpdateAvailable()` | `getConfig()` | Read the returned `autoUpdateStrategy` (`'none'` or `'background'`) |
| `triggerUpdateCheck()` | `sync(options?)` | `sync()` fetches, downloads, and sets the next bundle in one call. Returns `{ nextBundleId }`. `isSyncing()` tells whether a sync is running |
| `getFailedUpdate()` | `getBlockedBundles()` | Approximate: with `autoBlockRolledBackBundles: true`, bundles that caused a rollback are blocked and listed. `clearBlockedBundles()` unblocks them |
| `setBundleError({ id })` | No equivalent | Bundle blocking is automatic via `autoBlockRolledBackBundles` |
| `setMultiDelay(...)` / `cancelDelay()` | No equivalent | Write the delay condition in JavaScript before calling `setNextBundle()` / `reload()` |
| `setUpdateUrl(...)` / `setStatsUrl(...)` / `setChannelUrl(...)` | No runtime equivalent | Use the static `serverDomain` config option. It is only for a reverse proxy that the user runs in front of the Capawesome Cloud API |
| `getPluginVersion()` | No equivalent | |
| `getMissingBundleFiles(...)` / `getBundleDownloadSize(...)` | No equivalent | Delta downloads are handled inside the plugin with `artifactType: 'manifest'` |
| `startPreviewSession(...)`, `listPreviews()`, `setPreview(...)`, `resetPreview()`, `deletePreview(...)`, `checkPreviewUpdate(...)`, `updatePreview(...)` | No equivalent | Preview sessions are Capgo-specific. Use a test channel instead |
| `setShakeMenu(...)` / `isShakeMenuEnabled()` / `setShakeChannelSelector(...)` / `isShakeChannelSelectorEnabled()` | No equivalent | The shake menu is Capgo-specific |

## Event Listeners

| Capgo event | Capawesome event | Notes |
|---|---|---|
| `download` | `downloadBundleProgress` | Payload: `{ bundleId, progress, downloadedBytes, totalBytes }` (`progress` is a value from 0 to 1, not a percent value) |
| `setNext` | `nextBundleSet` | Payload: `{ bundleId: string \| null }` |
| `appReloaded` | `reloaded` | No payload |
| `noNeedUpdate`, `updateAvailable`, `updateCheckResult`, `downloadComplete` | No equivalent | Use the return values of `sync()` / `fetchLatestBundle()` instead |
| `updateFailed`, `downloadFailed` | No equivalent | Handle the rejected promise of `sync()` / `downloadBundle()` |
| `breakingAvailable`, `majorAvailable` | No equivalent | Use native version limits on the upload (`--android-min` / `--ios-min`) or versioned channels to keep an update away from devices that cannot run it |
| `set`, `appReady`, `channelPrivate`, `onFlexibleUpdateStateChange` | No equivalent | |

`removeAllListeners()` exists in both plugins.

## Result Type Changes

- Capgo identifies bundles by an internal `id` plus a semver `version`. Capawesome uses a single `bundleId` string (assigned by Capawesome Cloud on upload) — there is no separate semver bundle version.
- Capgo's `BundleInfo` objects (`{ id, version, downloaded, checksum, status }`) have no equivalent; Capawesome methods return plain `bundleId` strings.
- `sync()` (Capawesome only) returns `{ nextBundleId: string | null }` — `null` means the app is up to date.
- A version number or other metadata of a bundle is set with `--custom-property key=value` on the upload and read from `customProperties` in the result of `fetchLatestBundle()`.
