# Live Update SDK Migration

Replace the Ionic Appflow Live Updates SDK with the Capawesome Live Update SDK in the source code of the app.

This guide covers the Capacitor plugin (`@capawesome/capacitor-live-update`) only. For a **pure Cordova app** (without Capacitor), do not apply the code changes below. Read `cordova-sdk-migration.md` and follow its section "Pure Cordova Apps". For a **Capacitor app that still ships the legacy Cordova SDK** (`cordova-plugin-ionic`), read `cordova-sdk-migration.md` for the `Deploy` → `LiveUpdate` method mapping and the native configuration cleanup, then come back to sections 2 to 7 of this file.

All methods of the plugin are available on Android, iOS, and Electron. They are not available on the web.

## 1. Update Import Statements and API Calls

Search all TypeScript/JavaScript files for imports of `@capacitor/live-updates` (or `cordova-plugin-ionic`) and replace them. The Ionic SDK uses two import styles — replace both:

```diff
-import * as LiveUpdates from '@capacitor/live-updates';
+import { LiveUpdate } from '@capawesome/capacitor-live-update';
```

```diff
-import { LiveUpdates } from '@capacitor/live-updates';
+import { LiveUpdate } from '@capawesome/capacitor-live-update';
```

Replace **all** references to the `LiveUpdates` class (or `Deploy` class) with `LiveUpdate` (singular).

**`sync()` return value has changed.** The Ionic Capacitor SDK returns `{ activeApplicationPathChanged: boolean }`. The Capawesome SDK returns `{ nextBundleId: string | null }`. A value of `null` means the app is up to date. Update all code that checks the sync result:

```diff
 const result = await LiveUpdate.sync();
-if (result.activeApplicationPathChanged) {
+if (result.nextBundleId) {
   await LiveUpdate.reload();
 }
```

**`reload()` has the same signature.** No changes are needed beyond the class name. It reloads the web view only. The in-memory state of the app is lost.

**`setConfig()`, `getConfig()`, and `resetConfig()` exist but have different signatures.** The Capawesome SDK splits config and channel management. For the channel, prefer passing it directly to `sync()` (or `fetchLatestBundle()`) — this keeps the selected channel explicit at the call site instead of relying on hidden, persisted state:

```diff
 // Setting config at runtime
-await LiveUpdates.setConfig({ appId: '456', channel: 'staging', maxVersions: 5 });
+await LiveUpdate.setConfig({ appId: '456' });
+// Pass the channel directly when fetching updates:
+await LiveUpdate.sync({ channel: 'staging' });
```

Only use `setChannel({ channel })` if the app needs a persistent channel subscription that applies to all subsequent update checks without passing the channel each time.

```diff
 // Getting config at runtime
-const config = await LiveUpdates.getConfig();
-console.log(config.channel);
+const config = await LiveUpdate.getConfig();   // { appId, autoUpdateStrategy }
+const { channel } = await LiveUpdate.getChannel(); // { channel }
```

```diff
 // Resetting config
-await LiveUpdates.resetConfig();
+await LiveUpdate.resetConfig();
```

`maxVersions` has no runtime equivalent — use `autoDeleteBundles: true` in the static Capacitor config instead.

## 2. Migrate the Update Strategy

Apply the section that matches the app's previous `autoUpdateMethod`.

One rule holds for every strategy: call `LiveUpdate.ready()` as early as possible at app start, and always before `sync()` or any other method that changes the bundle.

### `autoUpdateMethod: 'background'`

No sync code is required. Set `autoUpdateStrategy: 'background'` in the Capacitor config. The plugin checks for an update at app start and on resume (on resume only if the last check is more than 15 minutes old), downloads it in the background, and applies it on the next app start. Add only the `ready()` call from section 3.

### `autoUpdateMethod: 'always'`

Set `autoUpdateStrategy: 'background'` and add a `nextBundleSet` listener to prompt the user when an update is ready. Add this code early in the app's initialization:

```typescript
import { LiveUpdate } from '@capawesome/capacitor-live-update';

LiveUpdate.addListener('nextBundleSet', async (event) => {
  if (event.bundleId) {
    const shouldReload = confirm('A new update is available. Install now?');
    if (shouldReload) {
      await LiveUpdate.reload();
    }
  }
});
```

Copy this snippet exactly. Do not simplify or omit the `confirm()` dialog.

### `autoUpdateMethod: 'none'`

Keep `autoUpdateStrategy` unset and add manual sync logic:

```typescript
import { App } from '@capacitor/app';
import { LiveUpdate } from '@capawesome/capacitor-live-update';

void LiveUpdate.ready();

App.addListener('resume', async () => {
  const { nextBundleId } = await LiveUpdate.sync();
  if (nextBundleId) {
    const shouldReload = confirm('A new update is available. Install now?');
    if (shouldReload) {
      await LiveUpdate.reload();
    }
  }
});
```

### Force Update Pattern (If Applicable)

If the project keeps the splash screen visible until the update is applied, migrate it as follows. Keep `autoUpdateStrategy` unset, so that only one update mechanism runs:

```diff
 import { SplashScreen } from '@capacitor/splash-screen';
-import * as LiveUpdates from '@capacitor/live-updates';
+import { LiveUpdate } from '@capawesome/capacitor-live-update';

 const initializeApp = async () => {
-  const result = await LiveUpdates.sync();
-  if (result.activeApplicationPathChanged) {
-    await LiveUpdates.reload();
+  await LiveUpdate.ready();
+  const { nextBundleId } = await LiveUpdate.sync();
+  if (nextBundleId) {
+    await LiveUpdate.reload();
   } else {
     await SplashScreen.hide();
   }
 };
```

This pattern needs `launchAutoHide: false` in the `SplashScreen` config of `capacitor.config`. It makes the user wait on a slow connection. Consider the background strategy instead.

## 3. Add Rollback Protection (Recommended)

Add `readyTimeout` and `autoBlockRolledBackBundles` to the `LiveUpdate` config:

```typescript
LiveUpdate: {
  appId: '<CAPAWESOME_APP_ID>',
  autoUpdateStrategy: 'background',
  readyTimeout: 10000,
  autoBlockRolledBackBundles: true,
}
```

Call `ready()` as early as possible at app start. If the app does not call it within `readyTimeout` milliseconds, the plugin goes back to the built-in bundle. `autoBlockRolledBackBundles` then blocks the bundle that caused the rollback, so it is not downloaded again. It has no effect while `readyTimeout` is `0`.

```typescript
import { LiveUpdate } from '@capawesome/capacitor-live-update';

void LiveUpdate.ready();
```

See [Rollbacks](https://capawesome.io/docs/cloud/live-updates/rollbacks.md) for details.

## 4. Make Updates Version-Compatible (Do This Before Shipping to Production)

A live update can only change the web layer. It must stay compatible with the native binary already installed on the device. In Appflow this was handled with "minimum native version" semantics (`appflow live-update set-native-versions`). In Capawesome Cloud, the recommended approach is **versioned channels**: pin each native release to its own channel, derived from the version name, so a bundle only ever reaches compatible devices.

Configure the channel natively at build time. On Android, add to `android/app/build.gradle`, below the `versionName` line:

```groovy
android {
    defaultConfig {
        resValue "string", "capawesome_live_update_default_channel",
                 "production-" + defaultConfig.versionName
    }
}
```

On iOS, add to `ios/App/App/Info.plist`:

```xml
<key>CapawesomeLiveUpdateDefaultChannel</key>
<string>production-$(MARKETING_VERSION)</string>
```

The native channel has priority over `defaultChannel` in the Capacitor config. Then upload each bundle to the matching `production-<versionName>` channel.

Alternatively, keep limits per bundle as in Appflow. Pass them on `apps:liveupdates:upload`, or set them after the upload with `apps:liveupdates:setnativeversions` (see `ci-cd-migration.md`):

| Option | Meaning |
|---|---|
| `--android-min`, `--android-max` | Lowest and highest Android version name (`versionName`) that the bundle supports, such as `1.2.0` |
| `--ios-min`, `--ios-max` | Lowest and highest iOS version name (`CFBundleShortVersionString`) that the bundle supports, such as `1.2.0` |
| `--android-eq`, `--ios-eq` | The exact version of the native binary that already includes this bundle. Devices on that version do not download it while they run their built-in bundle. |

## 5. Set Up Code Signing (If the Appflow Updates Were Signed)

Apply this section if the Appflow pipelines signed live updates (`--signing-key`). This skill does not cover reusing the Appflow key. Generate a new key pair with the Capawesome CLI. Write the private key to a path **outside the repository**:

```bash
npx @capawesome/cli apps:liveupdates:generatesigningkey --app-type capacitor --public-key-path public.pem --private-key-path <PRIVATE_KEY_PATH>
```

The command prints a `publicKey` snippet without line breaks. Add it to the `LiveUpdate` config in `capacitor.config`:

```diff
     LiveUpdate: {
       appId: '<CAPAWESOME_APP_ID>',
+      publicKey: '-----BEGIN PUBLIC KEY-----...-----END PUBLIC KEY-----',
     }
```

Never open, print, or commit the private key file. If it lies inside the repository, add its name to `.gitignore`. Sign every upload with `--private-key <PRIVATE_KEY_PATH>` (see `ci-cd-migration.md`). The path must end in `.pem`. From then on the app only applies bundles that are signed with this key. See [Code Signing](https://capawesome.io/docs/cloud/live-updates/code-signing.md).

## 6. Configure the iOS Privacy Manifest (Only With Version 8 or Older of the Plugin)

Skip this section if the installed plugin has version 9 or newer. That version ships its own privacy manifest with this entry. Read the version with `npm ls @capawesome/capacitor-live-update`.

The plugin uses the `UserDefaults` API. Find the privacy manifest of the app: search `ios/App` for a file named `PrivacyInfo.xcprivacy`. It is usually `ios/App/PrivacyInfo.xcprivacy`.

**If the file exists**, add this entry inside the `NSPrivacyAccessedAPITypes` array, unless an entry for `NSPrivacyAccessedAPICategoryUserDefaults` is already there:

```xml
<dict>
  <key>NSPrivacyAccessedAPIType</key>
  <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
  <key>NSPrivacyAccessedAPITypeReasons</key>
  <array>
    <string>CA92.1</string>
  </array>
</dict>
```

**If the file does not exist**, do not just create it on disk. A new file must also be part of the app target in the Xcode project. Ask the user to create it in Xcode (**File > New File > App Privacy**, target `App`), as described in the [Capacitor documentation](https://capacitorjs.com/docs/ios/privacy-manifest). Then replace its content with:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>NSPrivacyAccessedAPITypes</key>
    <array>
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

The app builds and runs without this file. Apple checks the manifest when the app is uploaded to App Store Connect.

## 7. Sync the Capacitor Project

```bash
npx cap sync
```

These changes touch native code and native configuration. They reach users with the next native build of the app, not with a live update.
