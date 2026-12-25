# Advanced Topics

All commands need `--app-id <APP_ID>`. Without it the CLI asks for the app or fails. Read `cli-commands.md` for every option.

## Contents

- Channels
- Versioned Channels
- Versioned Bundles
- Build the Bundle in the Cloud
- Custom Properties
- Rollbacks
- Gradual Rollouts
- Code Signing
- Self-Hosting
- Delta Updates
- Devices
- Analytics
- Debugging
- CI/CD Integration
- Limits

## Channels

A channel is a named stream of bundles. Each device gets updates from exactly one channel. Use channels for groups of users (`production`, `staging`, `beta`) or for native versions (`production-<VERSION_NAME>`).

Every new app has a channel named `default`. It is the default channel of the app: a bundle that is uploaded without `--channel` goes there, and a device that asks for no channel gets its bundle.

List, create, and read channels:

```bash
npx @capawesome/cli apps:channels:list --app-id <APP_ID> --json
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL_NAME> --json
npx @capawesome/cli apps:channels:get --app-id <APP_ID> --name <CHANNEL_NAME> --json
```

In a pipeline add `--ignore-errors` to `apps:channels:create`. The command then exits with `0` when the channel already exists.

Make another channel the default channel of the app:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --channel <CHANNEL_NAME>
```

Pause and resume a channel. Devices of a paused channel get no update:

```bash
npx @capawesome/cli apps:channels:pause --app-id <APP_ID> --channel <CHANNEL_NAME>
npx @capawesome/cli apps:channels:resume --app-id <APP_ID> --channel <CHANNEL_NAME>
```

Delete a channel. Ask the user first. Only the channel is removed. Its bundles and deployments stay, and devices keep the bundle they already downloaded:

```bash
npx @capawesome/cli apps:channels:delete --app-id <APP_ID> --name <CHANNEL_NAME> --yes
```

### Protected Channels

A protected channel only distributes signed bundles. Use it for production together with code signing:

```bash
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL_NAME> --protected --json
```

### Select the Channel in the App

The recommended way is the native default channel (see "Versioned Channels"). To select a channel at runtime, pass it directly to `sync()` (or to `fetchLatestBundle()` and `downloadLatestBundle()` for manual update flows). This keeps the selected channel explicit at the call site:

```typescript
await LiveUpdate.sync({ channel: "production" });
```

Alternatively, persist the channel with `setChannel()`. This is not recommended, because it relies on hidden, persisted state:

```typescript
await LiveUpdate.setChannel({ channel: "beta" });
```

A common pattern builds the channel from the native version name:

```typescript
const { versionName } = await LiveUpdate.getVersionName();
await LiveUpdate.sync({ channel: `production-${versionName}` });
```

### Channel Discovery

Channel discovery lets the SDK list the channels of the app with `fetchChannels()`, for example for a channel picker in a QA build. Turn it on or off:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --channel-discovery true
```

## Versioned Channels

Restrict bundles to specific native versions by tying channel names to the version name of the app, such as `production-1.2.3`. The version name is `versionName` on Android and `CFBundleShortVersionString` on iOS. Android and iOS usually share it, so both platforms use one channel.

- A channel name may only contain letters, numbers, dots, hyphens and underscores. A version name such as `1.2.3` works. A version name with other characters, such as `1.2.3 staging` or `1.2.3+45`, gives a channel name that cannot be created. Tell the user in that case and use the version code (see "Version Code Instead of Version Name").
- All builds with the same version name share one channel. Tell the user to raise the version name with every native release.

### Capacitor

**Android** (`android/app/build.gradle`, below the `versionName` line):

```groovy
android {
    defaultConfig {
        resValue "string", "capawesome_live_update_default_channel", "production-" + defaultConfig.versionName
    }
}
```

**iOS** (`ios/App/App/Info.plist`):

```xml
<key>CapawesomeLiveUpdateDefaultChannel</key>
<string>production-$(MARKETING_VERSION)</string>
```

**Electron** (`electron/capacitor.electron.config.ts`). The value overrides `defaultChannel` from `capacitor.config.ts`. The version is `version` from `electron/package.json`:

```typescript
import { defineConfig } from "@capawesome/capacitor-electron/config";
import packageJson from "./package.json";

export default defineConfig({
  plugins: {
    LiveUpdate: {
      defaultChannel: `production-${packageJson.version}`,
    },
  },
});
```

### Cordova

**Android**: create `build-extras.gradle` next to `config.xml` and include it via `config.xml`:

```groovy
// build-extras.gradle
android {
    applicationVariants.all { variant ->
        variant.resValue "string", "capawesome_live_update_default_channel",
                         "production-" + variant.versionName
    }
}
```

```xml
<!-- config.xml -->
<platform name="android">
  <resource-file src="build-extras.gradle" target="app/build-extras.gradle" />
</platform>
```

**iOS** (`config.xml`):

```xml
<platform name="ios">
  <config-file target="*-Info.plist" parent="CapawesomeLiveUpdateDefaultChannel">
    <string>production-$(MARKETING_VERSION)</string>
  </config-file>
</platform>
```

The iOS key needs Cordova iOS 8 or later. Cordova iOS 7 defines neither `MARKETING_VERSION` nor `CURRENT_PROJECT_VERSION`, and the channel would be `production-` without a version. Read the installed version with `grep -m1 '"version"' node_modules/cordova-ios/package.json`. With Cordova iOS 7, tell the user and use versioned bundles instead (see "Versioned Bundles").

### Version Code Instead of Version Name

The channel can also be built from the version code (`versionCode` on Android, `CFBundleVersion` on iOS). Both ways are supported. Use the version name unless the user asks for the version code, the app already uses it, or the app ships native changes under the same version name. With the version code, Android and iOS usually have different channels, and every new version code starts a new channel. Tell the user never to use the same version code for two releases. On iOS the build number often starts again with each release, and then a bundle for the new release also reaches the old one.

In the file of each snippet above, replace the version name value with the version code value:

| File | Version name | Version code |
| --- | --- | --- |
| `android/app/build.gradle` (Capacitor) | `defaultConfig.versionName` | `defaultConfig.versionCode` |
| `build-extras.gradle` (Cordova) | `variant.versionName` | `variant.versionCode` |
| `ios/App/App/Info.plist` (Capacitor), `config.xml` (Cordova) | `$(MARKETING_VERSION)` | `$(CURRENT_PROJECT_VERSION)` |

### Publish With Versioned Channels

Create the channel of a native version once, then upload to it:

```bash
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name production-<VERSION_NAME> --json
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel production-<VERSION_NAME> --yes --json
```

To put the same bundle on a second channel, deploy the build of the upload again. `<BUILD_ID>` is `appBuildId` from the JSON output of the upload:

```bash
npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --channel production-<OTHER_VERSION_NAME> --json
```

## Versioned Bundles

Keep one channel and attach a range of native versions to each upload:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel production --android-min 1.2.0 --android-max 1.4.0 --ios-min 1.2.0 --ios-max 1.4.0 --yes --json
```

- `--android-min` / `--android-max`: the minimum and maximum Android version name (`versionName`) that the bundle supports, such as `1.2.0`.
- `--ios-min` / `--ios-max`: the minimum and maximum iOS version name (`CFBundleShortVersionString`) that the bundle supports, such as `1.2.0`.
- `--android-eq` / `--ios-eq`: the exact version name of the native binary that already includes this bundle. Devices on that version do not download it while they run their built-in bundle. A device on that version still gets the bundle when it runs another bundle, for example after a rollback of the channel to this bundle.
- An app that still uses version codes passes version codes (`versionCode`, `CFBundleVersion`) for these options. Read the version type of the app with `npx @capawesome/cli api /v1/apps/<APP_ID>` (field `liveUpdateNativeVersionType`). See [Migrate from version codes](https://capawesome.io/docs/cloud/live-updates/bundles.md#migrate-from-version-codes).

For Electron (Capacitor only), use `--electron-min`, `--electron-max`, and `--electron-eq`. The value is the `version` from `electron/package.json` in the format `major[.minor[.patch]]`. Omitted components count as `0`. Prerelease suffixes are not supported. The Electron options are independent of the Android and iOS options. A bundle without Electron constraints is delivered to every Electron version:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel production --electron-min 1.2 --electron-max 1.3.5 --yes --json
```

Change the constraints of an existing web build:

```bash
npx @capawesome/cli apps:liveupdates:setnativeversions --app-id <APP_ID> --build-id <BUILD_ID> --android-min 1.2.0 --ios-min 1.2.0
```

With versioned bundles a rollout percentage counts all devices of the channel, also the ones that cannot get the bundle. Versioned channels do not have this effect.

## Build the Bundle in the Cloud

Instead of building locally, let Capawesome Cloud build the web assets and deploy the result. This uses build minutes. An upload from the local machine uses none. The command waits until the build ends.

From the connected Git repository:

```bash
npx @capawesome/cli apps:liveupdates:create --app-id <APP_ID> --git-ref <GIT_REF> --channel <CHANNEL_NAME> --yes --json
```

From the local folder (experimental):

```bash
npx @capawesome/cli apps:liveupdates:create --app-id <APP_ID> --path . --channel <CHANNEL_NAME> --yes --json
```

Repeat `--channel` to deploy to more than one channel. Add `--environment <ENVIRONMENT_NAME>` to use the variables and secrets of an environment. A Git build uses the pushed code, not the local folder. The Git repository must be connected first (Step 2 of `native-builds.md`).

## Custom Properties

Attach key-value pairs to a bundle and read them in the app. At most 10 properties per bundle:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --custom-property version=1.2.3 --custom-property mandatory=true --yes --json
```

```typescript
const { customProperties } = await LiveUpdate.fetchLatestBundle();
```

## Rollbacks

Roll a channel back to an earlier deployment. `--steps` is the number of deployments to go back (1 to 5). The command creates a new deployment with the older bundle:

```bash
npx @capawesome/cli apps:liveupdates:rollback --app-id <APP_ID> --channel <CHANNEL_NAME> --steps 1
```

Automatic rollback on the device needs `readyTimeout` and a call of `ready()`. `autoBlockRolledBackBundles` keeps a device from downloading a bundle again that it rolled back:

```typescript
LiveUpdate: {
  autoBlockRolledBackBundles: true,
  readyTimeout: 10000,
}
```

## Gradual Rollouts

Upload a bundle for a share of the devices:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --rollout-percentage 10 --yes --json
```

Change the share for the active bundle of the channel. Use `100` to finish the rollout:

```bash
npx @capawesome/cli apps:liveupdates:rollout --app-id <APP_ID> --channel <CHANNEL_NAME> --percentage 50
```

## Code Signing

With code signing the app only applies bundles that were signed with the private key of the project.

1. Check that the project has no signing key yet. The command of the next item replaces `private.pem` and `public.pem` without a question. If released apps hold the old public key and the old private key is lost, they accept no signed update any more until a new native release:

```bash
ls private.pem public.pem
grep -n "publicKey" capacitor.config.ts capacitor.config.json
grep -n "PUBLIC_KEY" config.xml package.json
```

If one of the two files exists, or if the app configuration already holds a public key, stop and ask the user. Do not create a new key pair unless the user confirms that the old key is not in use. "No such file" messages are fine here. If the key files should get other paths than `private.pem` and `public.pem`, check those paths instead.

2. Generate a key pair. Pass `--app-type` (`capacitor` or `cordova`) so that the CLI asks no question and prints the matching configuration snippet:

```bash
npx @capawesome/cli apps:liveupdates:generatesigningkey --app-type capacitor --private-key-path private.pem --public-key-path public.pem
```

3. Keep `private.pem` out of Git. Add it to `.gitignore`:

```diff
+private.pem
```

4. Add the public key to the app. Use the value that the command printed. It has no line breaks.

**Capacitor** (`capacitor.config.ts`):

```typescript
LiveUpdate: {
  publicKey: "-----BEGIN PUBLIC KEY-----MIGf...IDAQAB-----END PUBLIC KEY-----",
}
```

**Cordova** (`config.xml`):

```xml
<preference name="PUBLIC_KEY" value="-----BEGIN PUBLIC KEY-----MIGf...IDAQAB-----END PUBLIC KEY-----" />
```

5. Sign every upload (same command for both frameworks):

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --private-key private.pem --yes --json
```

The public key is a native change. It needs `npx cap sync` (Capacitor) or a platform re-add (Cordova) and a new native build. Devices with the public key reject every unsigned bundle. Tell the user to keep a backup of the private key. If it is lost, a new native release with a new public key is needed.

For bundles that Capawesome Cloud builds (`apps:liveupdates:create`, web automations), upload the private key as a Web signing certificate and pass its name with `--certificate`:

```bash
npx @capawesome/cli apps:certificates:create --app-id <APP_ID> --name "Web Signing Key" --platform web --file private.pem --yes --json
```

## Self-Hosting

Host the bundle file on an own HTTPS server and register only its URL. Capawesome Cloud then stores the metadata, not the file:

```bash
npx @capawesome/cli apps:liveupdates:register --app-id <APP_ID> --url https://example.com/bundle.zip --channel <CHANNEL_NAME> --yes --json
```

To sign a self-hosted bundle, also pass the private key and the local path of the same zip file:

```bash
npx @capawesome/cli apps:liveupdates:register --app-id <APP_ID> --url https://example.com/bundle.zip --channel <CHANNEL_NAME> --private-key private.pem --path ./bundle.zip --yes --json
```

Create the zip file with `npx @capawesome/cli apps:liveupdates:bundle --input-path <WEB_ASSETS_DIR> --output-path ./bundle.zip --overwrite`.

Rules: the URL must start with `https://`. Only the `zip` artifact type works, so delta updates are not available. Signing of self-hosted bundles needs the Live Update plugin 6.9.0 or higher (Capacitor 6), 7.5.0 or higher (Capacitor 7), 8.0.0 or higher (Capacitor 8), 9.0.0 or higher (Capacitor 9), or 0.1.0 or higher (Cordova). Monthly active users still count, because devices check for updates through Capawesome Cloud.

## Delta Updates

With the `manifest` artifact type a device downloads only the files that changed. Use `zip` first. Delta updates only help when the app holds large files that rarely change. Most build tools put a hash into every file name, so every file looks changed and the device makes many single requests.

Not available on Electron and not for self-hosted bundles.

1. Generate the manifest after the web build and before the native sync, so that the native app ships with it. Add it to the build script in `package.json`:

```diff
 "scripts": {
-  "build": "<EXISTING_BUILD_COMMAND>"
+  "build": "<EXISTING_BUILD_COMMAND> && npx @capawesome/cli apps:liveupdates:generatemanifest --path <WEB_ASSETS_DIR>"
 }
```

2. Upload with the `manifest` artifact type:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --artifact-type manifest --yes --json
```

A delta needs a manifest on both sides. If the native app has none, all files are downloaded.

## Devices

A device is one installation of the app. It is created at its first update check. Its ID comes from `LiveUpdate.getDeviceId()`. The app can also set a name of its own with `LiveUpdate.setCustomId({ customId: "qa-device-1" })`. Do not put personal data into the custom ID.

Check whether a device would get an update, and why not:

```bash
npx @capawesome/cli apps:devices:probe --app-id <APP_ID> --device-id <DEVICE_ID> --json
```

Force a device onto a channel, for example a QA device onto `staging`. A forced channel wins over every channel that the app sets. Remove it with the second command:

```bash
npx @capawesome/cli apps:devices:forcechannel --app-id <APP_ID> --device-id <DEVICE_ID> --channel <CHANNEL_NAME>
npx @capawesome/cli apps:devices:unforcechannel --app-id <APP_ID> --device-id <DEVICE_ID>
```

Deleting a device does not lower the count of monthly active users.

## Analytics

The Analytics page shows how live updates perform on real devices. It is a page of the Console: `https://console.cloud.capawesome.io/apps/<APP_ID>/analytics`. The CLI has no command for it. Point the user to the page.

What it shows, per channel, deployment, platform, and time range:

- **Updates**: applied, failed, and rolled back updates per day.
- **Failure reasons**: why updates failed or were rolled back (for example download failed, checksum mismatched, readiness timed out, signature verification failed).
- **Skipped reasons**: why devices got no update (see the table under "Debugging").
- **Adoption**: how fast a deployment reaches the devices of its channel.
- **Builds, native versions, SDK versions, platforms**: what the devices run.
- **Monthly active users** of the app.

Failed and rolled back updates are only reported by `@capawesome/capacitor-live-update` 8.10.0 or newer and `@capawesome/cordova-live-update` 0.2.0 or newer. Devices with an older SDK report no failures. Details: https://capawesome.io/docs/cloud/live-updates/analytics.md

## Debugging

The SDK logs to Android Logcat and to the Xcode console on iOS. On Electron, it logs with a `[LiveUpdate]` prefix to the main process output (the terminal that started `npx cap run @capawesome/capacitor-electron`).

A device gets no update. Run `apps:devices:probe` for the device, or open the device on `https://console.cloud.capawesome.io/apps/<APP_ID>/devices`. Then match the reason:

| Reason | Meaning | Fix |
| --- | --- | --- |
| Channel unknown | The channel does not exist, or the device asked for no channel and the app has no default channel. | Create the channel or set a default channel. Check for a mismatch between the channel in the app and the channel of the upload. |
| Deployment missing | The channel has no deployment. | Upload a bundle to the channel. |
| Channel paused | The channel is paused. | Resume the channel. |
| App version unsupported | The app version is outside the version range of the bundle, or the binary already includes the bundle. | Check the `--android-*` and `--ios-*` options of the upload. |
| App version invalid | The version code of the app is not valid. | Use the format `1`, `1.0`, or `1.0.0`. |
| Bundle missing | The build of the channel has no bundle that the device can load. | Upload again. A `manifest` bundle is not delivered to Electron. |
| Device not in rollout | The device is not part of the rollout yet. | Raise the rollout percentage. |

Other causes:

- **No check happens.** With `autoUpdateStrategy: "none"` and no call of `sync()`, the app never checks. With `background`, a check runs at most every 15 minutes. Force-close and restart the app.
- **Downloaded but not applied.** With `background` the bundle is applied at the next app start. With a manual strategy the code must call `reload()`.
- **Blocked bundle.** `autoBlockRolledBackBundles` blocks a bundle that was rolled back on this device. Fix the cause and upload a new bundle.
- **Signature rejected.** The bundle was not signed with the private key that belongs to the public key in the app.
- **The app hangs after `reload()` but works after a force quit.** The new bundle was applied, but a web resource with an exclusive lock (IndexedDB, WebSockets, Web Locks, a service worker) keeps the page from starting. Release it before `reload()`, or apply the bundle at the next app start.
- **Quota.** The included monthly active users and the spend limit are used up. The user checks the Billing page of the organization.
- **Live reload.** The app loads from a development server. Start it without live reload.
- **Service status**: https://status.capawesome.io

To check which bundle runs, log it at app start:

```typescript
const { bundleId } = await LiveUpdate.getCurrentBundle();
console.log(`Bundle: ${bundleId ?? "default"}`);
```

## CI/CD Integration

Read `live-update-ci-cd-integrations.md` for GitHub Actions, GitLab CI/CD, Azure DevOps, and Bitbucket Pipelines examples. Read `automations.md` to publish on every push without an external pipeline.

## Limits

- Live updates only support **binary-compatible changes** (HTML, CSS, JS, images, web-only dependencies). Native code changes (Java, Kotlin, Swift, plugins, `Info.plist`, `AndroidManifest.xml`, icons, splash screens) require a new native build and a store release. On Electron, changes to `electron/`, Electron itself, or a plugin's Electron implementation require a new desktop release (for example via `electron-updater`).
- A single bundle can be up to **1 GB**. Keep bundles much smaller. Leave source maps out of the bundle.
- Channels and bundles that no device uses are deleted automatically when the data retention period of the plan ends. The default channel is kept.
- Live updates are compliant with both Apple App Store and Google Play policies, because they only change the web layer.
- Plans, included usage, and prices: https://capawesome.io/pricing/
