# Cordova SDK Migration

Migrate from the legacy Ionic Cordova Live Updates SDK (`cordova-plugin-ionic`).

Pick the section that matches the project:

- **Capacitor app** that still uses `cordova-plugin-ionic` (`@capacitor/core` is in `package.json`): follow [Capacitor Apps](#capacitor-apps). The target is `@capawesome/capacitor-live-update`.
- **Pure Cordova app** (`config.xml` in the project root, no `@capacitor/core`): follow [Pure Cordova Apps](#pure-cordova-apps). The target is `@capawesome/cordova-live-update`.

Both SDKs have the same methods and events. Only the way they are installed, configured, and accessed differs.

## Capacitor Apps

The package swap and the Capacitor config are covered in Steps 9.1 and 9.2 of `SKILL.md`. This section covers the code.

### Import

```diff
-import { Deploy } from 'cordova-plugin-ionic';
+import { LiveUpdate } from '@capawesome/capacitor-live-update';
```

For Angular 15 and below, the import path may be `cordova-plugin-ionic/dist/ngx`.

### Sync and Update

The Cordova SDK uses a granular check-download-extract-reload workflow. The Capawesome SDK consolidates this into a single `sync()` call:

```diff
-const update = await Deploy.checkForUpdate();
-if (update.available) {
-  await Deploy.downloadUpdate((progress) => {
-    console.log(progress);
-  });
-  await Deploy.extractUpdate((progress) => {
-    console.log(progress);
-  });
-  await Deploy.reloadApp();
-}
+const { nextBundleId } = await LiveUpdate.sync();
+if (nextBundleId) {
+  await LiveUpdate.reload();
+}
```

To track download progress with the Capawesome SDK, use the `downloadBundleProgress` event listener. `progress` is a value between `0` and `1`:

```typescript
LiveUpdate.addListener('downloadBundleProgress', (event) => {
  console.log(`${Math.round(event.progress * 100)}%`);
});
```

The Cordova `Deploy.sync()` method (automatic variant) maps directly:

```diff
-await Deploy.sync({ updateMethod: 'auto' });
+const { nextBundleId } = await LiveUpdate.sync();
+if (nextBundleId) {
+  await LiveUpdate.reload();
+}
```

Call `LiveUpdate.ready()` at app start, before the first `sync()` (see section 3 of `live-update-sdk-migration.md`).

### Bundle Management

| Cordova SDK (`Deploy`) | Capawesome SDK (`LiveUpdate`) |
|---|---|
| `getCurrentVersion()` | `getCurrentBundle()` → `{ bundleId }` (`null` means the built-in bundle) |
| `getAvailableVersions()` | `getBundles()` → `{ bundleIds }` |
| `getVersionById(versionId)` | `getCurrentBundle()` or `getNextBundle()` |
| `deleteVersionById(versionId)` | `deleteBundle({ bundleId })` |
| `reloadApp()` | `reload()` |

### Configuration

| Cordova SDK (`Deploy`) | Capawesome SDK (`LiveUpdate`) |
|---|---|
| `configure({ appId, channel })` | `setConfig({ appId })`; pass the channel directly to `sync({ channel })` or `fetchLatestBundle({ channel })` (preferred). Use `setChannel({ channel })` only for a persistent channel subscription |
| `configure({ maxVersions })` | No runtime equivalent. Use `autoDeleteBundles: true` in static config |
| `configure({ minBackgroundDuration })` | No equivalent. Removed in Capacitor SDK |
| `configure({ updateMethod })` | No runtime equivalent. Use `autoUpdateStrategy` in static config |
| `getConfiguration()` | `getConfig()` + `getChannel()` |

### Return Type Differences

**`CheckForUpdateResponse`** has no equivalent. Use `fetchLatestBundle()` to check for available updates without downloading:

```typescript
const result = await LiveUpdate.fetchLatestBundle();
if (result.bundleId) {
  console.log(`Update available: ${result.bundleId}`);
}
```

**`ISnapshotInfo`** fields like `binaryVersion`, `binaryVersionCode`, `binaryVersionName` are available via separate methods:

```typescript
const { versionCode } = await LiveUpdate.getVersionCode();
const { versionName } = await LiveUpdate.getVersionName();
```

### Native Configuration Cleanup

Remove leftover Cordova configuration from native projects:

#### iOS (`ios/App/App/Info.plist`)

Delete these keys if present:
- `IonAppId`
- `IonChannelName`
- `IonUpdateMethod`
- `IonMaxVersions`
- `IonMinBackgroundDuration`
- `IonApi`

#### Android (`android/app/src/main/res/values/strings.xml`)

Delete these entries if present:
- `ionic_app_id`
- `ionic_channel_name`
- `ionic_update_method`
- `ionic_max_versions`
- `ionic_min_background_duration`
- `ionic_update_api`

#### Capacitor Config

Remove any `cordova.preferences.DisableDeploy` entry from `capacitor.config.ts` or `capacitor.config.json`.

Then continue with sections 2 to 7 of `live-update-sdk-migration.md`.

## Pure Cordova Apps

The official setup is described in [Getting Started with Live Updates](https://capawesome.io/docs/cloud/live-updates/setup.md) (Cordova tab) and in the `capawesome-cloud` skill's `references/live-updates-cordova.md`. Where they differ from this section, follow them.

### 1. Check the WebView Scheme

The plugin needs the default custom WebView scheme. It does not work if `config.xml` sets `Scheme=file` or `AndroidInsecureFileModeEnabled=true`. If one of these preferences is set, stop and tell the user.

### 2. Replace the Plugin

Use the **Capawesome Cloud app ID** from the import summary:

```bash
cordova plugin remove cordova-plugin-ionic
cordova plugin add @capawesome/cordova-live-update --variable APP_ID=<CAPAWESOME_APP_ID>
```

### 3. Configure the Plugin in `config.xml`

Check `config.xml` and the `cordova` section of `package.json` for a leftover `cordova-plugin-ionic` entry and remove it. Then add these preferences to `config.xml`. Use the channel name that the Appflow configuration used:

```xml
<preference name="APP_ID" value="<CAPAWESOME_APP_ID>" />
<preference name="DEFAULT_CHANNEL" value="production" />
<preference name="AUTO_UPDATE_STRATEGY" value="background" />
<preference name="AUTO_BLOCK_ROLLED_BACK_BUNDLES" value="true" />
<preference name="READY_TIMEOUT" value="10000" />
```

The preferences map to the Capacitor options of Step 9.2 of `SKILL.md`: `APP_ID` is `appId`, `DEFAULT_CHANNEL` is `defaultChannel`, `AUTO_UPDATE_STRATEGY` is `autoUpdateStrategy`, `AUTO_BLOCK_ROLLED_BACK_BUNDLES` is `autoBlockRolledBackBundles`, `READY_TIMEOUT` is `readyTimeout`, `PUBLIC_KEY` is `publicKey`, and `SERVER_DOMAIN` is `serverDomain`.

Cordova reads these preferences only when a platform is added. After every change, remove and add the platforms again:

```bash
cordova platform rm android ios
cordova platform add android ios
```

### 4. Update the Source Code

There are no imports. The plugin is available as `cordova.plugins.LiveUpdate` after the `deviceready` event. Apply the method mapping of [Capacitor Apps](#capacitor-apps) with `cordova.plugins.LiveUpdate` in place of `LiveUpdate`.

Call `ready()` at app start, so that the automatic rollback works:

```javascript
document.addEventListener('deviceready', async () => {
  await cordova.plugins.LiveUpdate.ready();
});
```

With `AUTO_UPDATE_STRATEGY` set to `background`, no sync code is needed. To prompt the user as soon as an update is downloaded:

```javascript
cordova.plugins.LiveUpdate.addListener('nextBundleSet', async ({ bundleId }) => {
  if (!bundleId) return;
  if (confirm('A new version is available. Install it now?')) {
    await cordova.plugins.LiveUpdate.reload();
  }
});
```

### 5. Make Updates Version-Compatible

Pin each native release to its own channel. On Android, add a `build-extras.gradle` file that is included through `config.xml`:

```groovy
android {
    applicationVariants.all { variant ->
        variant.resValue "string", "capawesome_live_update_default_channel",
                         "production-" + variant.versionName
    }
}
```

On iOS, add this to `config.xml`:

```xml
<platform name="ios">
  <config-file target="*-Info.plist" parent="CapawesomeLiveUpdateDefaultChannel">
    <string>production-$(MARKETING_VERSION)</string>
  </config-file>
</platform>
```

The iOS key needs Cordova iOS 8 or later. Cordova iOS 7 defines neither `MARKETING_VERSION` nor `CURRENT_PROJECT_VERSION`, and the channel would be `production-` without a version. Read the installed version with `grep -m1 '"version"' node_modules/cordova-ios/package.json`. With Cordova iOS 7, tell the user, skip this step and keep limits per bundle instead: pass `--android-min` and `--ios-min` with the version name on `apps:liveupdates:upload`.

Then upload each bundle to the matching `production-<version>` channel.

### 6. Continue

Continue with Step 10 of `SKILL.md`. In Step 11.1, build the app with `cordova build` in place of `npx cap sync`.
