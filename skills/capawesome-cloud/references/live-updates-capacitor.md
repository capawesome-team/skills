# Live Updates (Capacitor)

Set up OTA updates for **Capacitor** apps using Capawesome Cloud.

For **Cordova** apps, read `live-updates-cordova.md` instead.

`<APP_ID>` comes from Step 3 of `SKILL.md`.

## Contents

- Step 1: Install the Live Update Plugin
- Step 2: Configure the Plugin
- Step 3: Call `ready()` for Rollback Protection
- Step 4: Add Update Logic
- Step 5: Add the iOS Privacy Manifest Entry (Only With Version 8 or Older of the Plugin)
- Step 6: Set Up Version Handling
- Step 7: Sync the Capacitor Project
- Check Whether Released Apps Read a Channel
- Step 8: Test the Setup (Optional)
- Step 9: Publish the First Bundle
- Step 10: Ship a New Native Build
- Enable Live Updates on Electron (Optional)
- Advanced Topics

## Step 1: Install the Live Update Plugin

Read the major version of `@capacitor/core` in `package.json`, then install:

- **Capacitor 9**: `npm install @capawesome/capacitor-live-update@9`
- **Capacitor 8**: `npm install @capawesome/capacitor-live-update@8`
- **Capacitor 7**: `npm install @capawesome/capacitor-live-update@v7-lts`
- **Capacitor 6**: `npm install @capawesome/capacitor-live-update@v6-lts`

Do not use the `latest` tag and do not leave the version out. Version 9 of the plugin needs Capacitor 9.

## Step 2: Configure the Plugin

Add the `LiveUpdate` block to `plugins` in `capacitor.config.ts`. Keep all existing entries:

```diff
 const config: CapacitorConfig = {
   // ... existing config
   plugins: {
+    LiveUpdate: {
+      appId: "<APP_ID>",
+      autoUpdateStrategy: "background",
+      autoBlockRolledBackBundles: true,
+      readyTimeout: 10000,
+    },
   },
 };
```

If the project uses `capacitor.config.json`, add the same block as JSON:

```diff
 {
   "plugins": {
+    "LiveUpdate": {
+      "appId": "<APP_ID>",
+      "autoUpdateStrategy": "background",
+      "autoBlockRolledBackBundles": true,
+      "readyTimeout": 10000
+    }
   }
 }
```

If the configuration has no `plugins` key yet, add it.

What the options do:

- `appId`: the Capawesome Cloud app ID (a UUID). It is not the native app identifier such as `com.example.app`.
- `autoUpdateStrategy: "background"`: checks for an update at app start and on resume (at most every 15 minutes), downloads it in the background, and applies it at the next app start.
- `readyTimeout` and `autoBlockRolledBackBundles`: turn on the automatic rollback of a broken bundle. See Step 3.

Read `live-update-configuration.md` for all configuration options.

## Step 3: Call `ready()` for Rollback Protection

Call `ready()` as early as possible when the app starts. Add it to the entry file of the web app. This is the file that `index.html` loads with `<script type="module">`, often `src/main.ts`, `src/main.tsx`, or `src/main.js`. To find it, read the `src` attribute of that tag:

```bash
grep -n "<script" index.html src/index.html 2>/dev/null
```

If `index.html` has no such tag, the build tool adds it at build time. Then the entry file is the one that starts the framework, for example `src/main.ts` in an Angular project or `src/index.tsx` in an older React project.

Add these lines to the entry file:

```typescript
import { LiveUpdate } from "@capawesome/capacitor-live-update";

void LiveUpdate.ready();
```

If `ready()` is not called within `readyTimeout` milliseconds after a new bundle was applied, the plugin goes back to the built-in bundle. With `autoBlockRolledBackBundles` the plugin does not download that bundle again.

`ready()` must always be called before `sync()` or any other method that changes the bundle.

## Step 4: Add Update Logic

### Always Latest (Recommended)

With `autoUpdateStrategy: "background"` the plugin downloads updates on its own. Add a listener to the same entry file that asks the user to apply an update as soon as it is ready. **Important:** Always show a confirmation dialog before reloading. Never call `LiveUpdate.reload()` without user consent.

```typescript
import { LiveUpdate } from "@capawesome/capacitor-live-update";

LiveUpdate.addListener("nextBundleSet", async (event) => {
  if (event.bundleId) {
    const shouldReload = confirm("A new update is available. Install now?");
    if (shouldReload) {
      await LiveUpdate.reload();
    }
  }
});
```

Copy this snippet exactly. Do not simplify or omit the `confirm()` dialog.

Without this listener the update is applied at the next app start. No additional code is required for that.

### Manual Sync (Alternative)

Use this only when the user wants to control the update check. Set `autoUpdateStrategy` to `"none"` (or leave it out) and sync on resume.

The code needs the `@capacitor/app` plugin. If `package.json` does not list it, install it in the major version of `@capacitor/core`, then run `npx cap sync`:

```bash
npm install @capacitor/app@9
```

For a Capacitor 6, 7 or 8 project, use `@capacitor/app@6`, `@capacitor/app@7` or `@capacitor/app@8`. Do not use the `latest` tag and do not leave the version out.

```typescript
import { App } from "@capacitor/app";
import { LiveUpdate } from "@capawesome/capacitor-live-update";

void LiveUpdate.ready();

App.addListener("resume", async () => {
  const { nextBundleId } = await LiveUpdate.sync();
  if (nextBundleId) {
    const shouldReload = confirm("A new update is available. Install now?");
    if (shouldReload) {
      await LiveUpdate.reload();
    }
  }
});
```

Read `update-strategies.md` for the other strategies.

## Step 5: Add the iOS Privacy Manifest Entry (Only With Version 8 or Older of the Plugin)

Skip this step if the project has no `ios/` folder.

Skip this step if the installed plugin has version 9 or newer. That version ships its own privacy manifest with this entry. Read the version with `npm ls @capawesome/capacitor-live-update`.

The plugin uses the `UserDefaults` API. Apple requires a declared reason for it in the privacy manifest of the app (`PrivacyInfo.xcprivacy`) when the app is submitted to App Store Connect. A missing entry does not block local tests.

Find the file:

```bash
grep -n "PrivacyInfo.xcprivacy" ios/App/App.xcodeproj/project.pbxproj
ls ios/App/PrivacyInfo.xcprivacy ios/App/App/PrivacyInfo.xcprivacy 2>/dev/null
```

No output of both commands means that the project has no privacy manifest yet. This is the normal case for a new project and no error. Continue with Case B then.

### Case A: The File Exists

Open it. If it already holds `NSPrivacyAccessedAPICategoryUserDefaults`, change nothing. Otherwise add this `<dict>` inside the `<array>` that follows the key `NSPrivacyAccessedAPITypes`:

```diff
     <key>NSPrivacyAccessedAPITypes</key>
     <array>
+      <dict>
+        <key>NSPrivacyAccessedAPIType</key>
+        <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
+        <key>NSPrivacyAccessedAPITypeReasons</key>
+        <array>
+          <string>CA92.1</string>
+        </array>
+      </dict>
     </array>
```

If the file has no `NSPrivacyAccessedAPITypes` key, add the key and the array with this `<dict>` inside the top-level `<dict>`.

### Case B: The File Does Not Exist

A new Capacitor iOS project has no privacy manifest. Create `ios/App/App/PrivacyInfo.xcprivacy` with this content:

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

The file only takes effect when it is a member of the `App` target. Add it to `ios/App/App.xcodeproj/project.pbxproj`. The file `capacitor.config.json` sits in the same folder and is a member of the same target, so copy its four entries.

1. Run `grep -n "capacitor.config.json" ios/App/App.xcodeproj/project.pbxproj`. It must print four lines: one in the `PBXBuildFile` section, one in the `PBXFileReference` section, one in a `children` list, and one in the `files` list of the `PBXResourcesBuildPhase` section. If it does not, stop and use the fallback below.
2. Choose two new IDs of 24 uppercase hexadecimal characters that do not occur in the file, for example `C0A1B2C3D4E5F60718293A4B` (build file) and `C0A1B2C3D4E5F60718293A4C` (file reference). Check each with `grep -c <ID> ios/App/App.xcodeproj/project.pbxproj`. The result must be `0`.
3. Add one line after each of the four `capacitor.config.json` lines. The IDs of the existing lines can differ from the ones shown here. Do not change the existing lines:

```diff
 		50379B232058CBB4000EE86E /* capacitor.config.json in Resources */ = {isa = PBXBuildFile; fileRef = 50379B222058CBB4000EE86E /* capacitor.config.json */; };
+		C0A1B2C3D4E5F60718293A4B /* PrivacyInfo.xcprivacy in Resources */ = {isa = PBXBuildFile; fileRef = C0A1B2C3D4E5F60718293A4C /* PrivacyInfo.xcprivacy */; };
```

```diff
 		50379B222058CBB4000EE86E /* capacitor.config.json */ = {isa = PBXFileReference; fileEncoding = 4; lastKnownFileType = text.json; path = capacitor.config.json; sourceTree = "<group>"; };
+		C0A1B2C3D4E5F60718293A4C /* PrivacyInfo.xcprivacy */ = {isa = PBXFileReference; lastKnownFileType = text.xml; path = PrivacyInfo.xcprivacy; sourceTree = "<group>"; };
```

```diff
 				50379B222058CBB4000EE86E /* capacitor.config.json */,
+				C0A1B2C3D4E5F60718293A4C /* PrivacyInfo.xcprivacy */,
```

```diff
 				50379B232058CBB4000EE86E /* capacitor.config.json in Resources */,
+				C0A1B2C3D4E5F60718293A4B /* PrivacyInfo.xcprivacy in Resources */,
```

4. Check the result. If a check fails, undo the four lines and use the fallback below.

```bash
grep -A1 "capacitor.config.json" ios/App/App.xcodeproj/project.pbxproj | grep -c "PrivacyInfo.xcprivacy"
plutil -lint ios/App/App.xcodeproj/project.pbxproj
```

The first command must print `4`. The second command must print a line that ends with `OK`. `plutil` only exists on macOS. Skip the second command on another system.

Fallback: if the project file looks different, leave `project.pbxproj` unchanged and keep the new file. The user then adds the file to the `App` target in Xcode. This must happen before the next App Store submission:

1. Run `npx cap open ios`.
2. Tell the user to do this in Xcode: Select the folder `App` that holds `AppDelegate.swift` in the Project navigator. Choose **File > Add Files to "App"…**. Select `PrivacyInfo.xcprivacy`. Select the target `App`. Choose **Reference files in place** in the **Action** picker. Confirm.
3. When the user is done, run `grep -c "PrivacyInfo.xcprivacy in Resources" ios/App/App.xcodeproj/project.pbxproj`. It must print `2`. `0` means that the file is not a member of a target.

If the user wants to do this later, continue with Step 6 and name the open point in the final summary. The Capacitor guide is https://capacitorjs.com/docs/ios/privacy-manifest.

## Step 6: Set Up Version Handling

A live update bundle must fit the native binary it runs on. If a bundle uses a plugin that an older native version does not have, the app crashes at start. Version handling makes sure that a bundle only reaches native versions that can run it.

Use **versioned channels** unless the user asked for another approach:

1. **Versioned channels (recommended):** Each native version gets its own channel. The channel is set in the native projects at build time.
2. **Versioned bundles:** One channel. Each upload carries a range of native versions. No native changes.
3. **No version handling:** Only for a first test. Not for production.

### Option 1: Versioned Channels

**Android**: add one line to `android/app/build.gradle` inside `android.defaultConfig`:

```diff
 android {
     defaultConfig {
         versionCode 1
         versionName "1.0"
+        resValue "string", "capawesome_live_update_default_channel", "production-" + defaultConfig.versionName
     }
 }
```

**iOS**: add one key to `ios/App/App/Info.plist` inside the top-level `<dict>`:

```diff
 <dict>
+	<key>CapawesomeLiveUpdateDefaultChannel</key>
+	<string>production-$(MARKETING_VERSION)</string>
```

**Electron** (only if the `electron/` platform is installed): add to `electron/capacitor.electron.config.ts`. The `plugins` section is merged per plugin key over the `plugins` section of the Capacitor config and wins, so `defaultChannel` set here overrides `capacitor.config.ts` while the other `LiveUpdate` keys are kept:

```typescript
// electron/capacitor.electron.config.ts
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

Read the current version names. They are needed in Step 8 and Step 9:

```bash
grep -m1 "versionName" android/app/build.gradle
grep -m1 "MARKETING_VERSION" ios/App/App.xcodeproj/project.pbxproj
```

On Electron the value is `version` in `electron/package.json`.

- If the second command prints nothing, the iOS project does not use `MARKETING_VERSION`. Read `CFBundleShortVersionString` in `ios/App/App/Info.plist` and ask the user how the version is set before going on.
- A channel name may only contain letters, numbers, dots, hyphens and underscores. If a version name has another character (for example `1.2.3 staging` or `1.2.3+45`), tell the user. Either the user changes the version name, or the channel is built from the version code. Read "Version Code Instead of Version Name" in `live-update-advanced-topics.md` for that.
- The channel name is built when the native app is built. If a build tool sets the version name at build time (for example Trapeze or Fastlane), the files do not show the real value. Ask the user for the version name of the released app in that case.

From now on every bundle is uploaded to `production-<VERSION_NAME>`. After each native release with a new version name, create the new channel and upload to it. All builds with the same version name share one channel, so tell the user to raise the version name with every native release.

### Option 2: Versioned Bundles

Set a fixed channel in the Capacitor config:

```diff
     LiveUpdate: {
       appId: "<APP_ID>",
+      defaultChannel: "production",
     },
```

Pass the range of native versions with every upload, also in Step 8 and Step 9:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel production --android-min <VERSION_NAME> --android-max <VERSION_NAME> --ios-min <VERSION_NAME> --ios-max <VERSION_NAME> --yes --json
```

- `--android-min` / `--android-max`: the minimum and maximum Android version name (`versionName`) that the bundle supports, such as `1.2.0`.
- `--ios-min` / `--ios-max`: the minimum and maximum iOS version name (`CFBundleShortVersionString`) that the bundle supports, such as `1.2.0`.
- `--android-eq` / `--ios-eq`: the exact version name of the native binary that already includes this bundle. Devices on that version do not download it while they run their built-in bundle.
- An app that still uses version codes passes version codes (`versionCode`, `CFBundleVersion`) for these options. Read the version type of the app with `npx @capawesome/cli api /v1/apps/<APP_ID>` (field `liveUpdateNativeVersionType`). See [Migrate from version codes](https://capawesome.io/docs/cloud/live-updates/bundles.md#migrate-from-version-codes).

If the `electron/` platform is installed, also pass `--electron-min <VERSION>` and `--electron-max <VERSION>` (`--electron-eq` for the version whose binary already includes the bundle). The value is the `version` from `electron/package.json` in the format `major[.minor[.patch]]` without prerelease suffix. The Electron options are independent of the Android and iOS options: a bundle without Electron constraints is delivered to every Electron version.

### Option 3: No Version Handling

Change nothing. Devices use the default channel of the app, which is `default` for a new app. Upload to `default` in Step 8 and Step 9. Tell the user that this is not safe for production.

## Step 7: Sync the Capacitor Project

Build the web assets with the build script of the project first. `npx cap sync` copies the web build that exists, and that build is older than the edits of Step 3 and Step 4:

```bash
npm run build
npx cap sync
```

## Check Whether Released Apps Read a Channel

Do this check always. Step 8 and Step 9 use its result.

A bundle that is uploaded to a channel is live at once for every device that reads this channel. Find out whether such devices can exist. Run this in the folder of `package.json`:

```bash
git show HEAD:./package.json | grep -c "capacitor-live-update"
```

- The output is `0`: the plugin is not part of the last commit, so no released build contains it. Remember **released apps: no**.
- Any other output, or an error: ask the user "Did users or testers already get a build of this app that contains the Live Update plugin?" Remember **released apps: no** only for a clear no. Treat "yes" and "not sure" as **released apps: yes**.

## Step 8: Test the Setup (Optional)

A test bundle must never be live on a channel that released apps read. So this step has two conditions:

- **Released apps: yes.** Skip this step. Tell the user why: a test bundle on a channel that released apps read would reach real users. Continue with Step 9.
- **Released apps: no.** Ask the user whether they would like to test the live update on a device. If declined, continue with Step 9.

After a test bundle was uploaded, Step 9 must run in every case, also when the test failed or the user stopped it. Step 9 replaces the test bundle with the clean web build.

### Prepare the Channel

1. Find the web assets folder. It is the value of `webDir` in the Capacitor config (often `dist`, `www`, or `build`). Use it as `<WEB_ASSETS_DIR>`.
2. Name the channel that the local build reads. Use it as `<CHANNEL_NAME>`: `production-<VERSION_NAME>` (Option 1), `production` (Option 2), or `default` (Option 3). If Android and iOS have different version names, there are two channels. Test on the channel of the platform that is tested.
3. List the channels of the app:

```bash
npx @capawesome/cli apps:channels:list --app-id <APP_ID> --json
```

4. Create each channel that is missing. The channel `default` already exists:

```bash
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL_NAME> --json
```

### Make a Visible Change

Pick an easily noticeable element in the app's web source (for example a heading, a label, or a background color). Apply a small, obvious change so the update is easy to spot. For example, append " - Live Update Test" to a heading.

### Build and Upload the Test Bundle

```bash
npm run build
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --yes --json
```

With versioned bundles (Option 2), add the version options from Step 6.

### Revert the Visible Change

Revert the change made above so the app source is back to its original state.

### Rebuild and Prepare the Native Project

```bash
npm run build
npx cap sync
```

The native app now holds the original web assets, and the cloud holds the changed bundle.

Check that the web build is clean. Search it for the text of the visible change. The command must print nothing:

```bash
grep -rl "Live Update Test" <WEB_ASSETS_DIR>
```

### Verify on Device

Tell the user to perform the following steps:

1. Run the app on a real device or emulator from Xcode or Android Studio (`npx cap open ios` or `npx cap open android`). On Electron run `npx cap sync @capawesome/capacitor-electron && npx cap run @capawesome/capacitor-electron`. Do not use live reload. With live reload the app loads from a development server and not from the bundle.
2. **For Always Latest / `autoUpdateStrategy: "background"`:** Wait for the update prompt to appear and accept it. The visible change from the uploaded bundle should appear after reload. If no prompt appears after about 30 seconds, force-close and reopen the app to trigger a check.
3. **For manual sync:** Switch away from the app and return to it. Accept the update prompt when it appears, and the change should be visible immediately after reload.
4. If the change does not appear, check Android Logcat, the iOS Xcode console, or (Electron) the `[LiveUpdate]` lines in the terminal that started `npx cap run`. Then read the debugging part of `live-update-advanced-topics.md`.

After testing, tell the user: Once a live update bundle has been applied, the app points to that bundle instead of the default one. To see local changes again, call `LiveUpdate.reset()` or uninstall and reinstall the app. On Electron, reinstalling may keep the `capawesome-live-update` directory in the app's `userData` directory, so delete it or call `LiveUpdate.reset()` instead. This is only relevant during development. In production, the default bundle is restored on each native app update.

The test bundle is now the newest bundle of `<CHANNEL_NAME>`. Continue with Step 9 right away, whatever the result of the test was.

## Step 9: Publish the First Bundle

This step uploads the clean web build to the channel. After a test bundle was uploaded in Step 8, this step must run in every case, also when the test failed or the user stopped it. Its upload replaces the test bundle as the newest bundle of the channel. Do not use `apps:liveupdates:rollback` for that. It fails when the channel has only one bundle.

1. With **released apps: yes**, this upload changes the app of real users. Ask the user first whether the current web build should go live on the channel that the app reads. If not, skip the rest of this step.
2. If Step 8 was skipped, do its part "Prepare the Channel" now.
3. Build the web assets with the build script of the project. If a test bundle was uploaded in Step 8, the visible change must be reverted before this build, and the `grep` check of Step 8 must print nothing after it:

```bash
npm run build
```

4. Upload the bundle. With versioned bundles (Option 2), add the version options from Step 6:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --yes --json
```

The last block of the output is `{ "appBuildId": "<BUILD_ID>", "appBuildArtifactId": "<BUNDLE_ID>" }`. The command also prints a `Deployment URL`.

5. If Android and iOS have different version names, there are two channels. Deploy the same bundle to the second one:

```bash
npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --channel <SECOND_CHANNEL_NAME> --json
```

If a command of this step fails, stop and tell the user. Do not go on to Step 10. After a test in Step 8, a failed upload means that the test bundle is still the newest bundle of the channel.

The folder must hold an `index.html` file. If the CLI warns about source maps, tell the user that source maps should not be part of a bundle.

If a test bundle was uploaded in Step 8, tell the user: older deployments of `<CHANNEL_NAME>` still hold the test bundle. A later rollback of this channel must never go back to them.

The Analytics page of the app (`https://console.cloud.capawesome.io/apps/<APP_ID>/analytics`) shows applied, failed, and rolled back updates.

## Step 10: Ship a New Native Build

Steps 1 to 7 changed the native projects. Live updates only work on devices that run a native build with these changes.

1. If a test bundle was uploaded in Step 8, the upload of Step 9 must have succeeded before this step starts. A test bundle that is still the newest bundle of a channel reaches every user of the new native version.
2. If the native apps are built from Git (Capawesome Cloud Native Builds or another CI), commit and push the changes first. Ask the user before committing or pushing.
3. Build and release the native apps the way the project does it. To build in Capawesome Cloud, read `native-builds.md`.
4. Tell the user: users of older native versions get no live updates until they install the new version from the store.

## Enable Live Updates on Electron (Optional)

Skip unless the app targets desktop via `@capawesome/capacitor-electron`. Live Updates on Electron use the **same Capawesome Cloud app, `appId`, and `LiveUpdate` config** as Android and iOS. No Console changes and no extra plugin configuration are required.

Prerequisites (verify in `package.json` and `electron/package.json`):

- Capacitor **8 or later** (the `v6-lts`/`v7-lts` plugin releases have no Electron implementation)
- `@capawesome/capacitor-electron` **>= 0.2.0**
- `@capawesome/capacitor-live-update` **>= 8.5.0**

If the platform is not installed yet, add it (read the `capacitor-platforms` skill for details):

```bash
npm install @capawesome/capacitor-electron
npx cap add @capawesome/capacitor-electron
cd electron && npm install && cd ..
```

Sync with the **full package name**. A bare `npx cap sync` processes only Android, iOS, and web, and `npx cap sync electron` resolves to the unrelated `electron` npm package and silently does nothing:

```bash
npx cap sync @capawesome/capacitor-electron
```

The Electron implementation of the plugin is registered automatically during the sync.

Differences to Android and iOS that affect the setup:

- **App version**: `versionCode` and `versionName` are both the `version` from `electron/package.json` (scaffold default `0.0.0`). Raise it for every desktop release. Otherwise version constraints and versioned channels cannot tell releases apart.
- **Artifact type**: only `zip` bundles are delivered to Electron devices. `manifest` (delta) bundles are skipped.
- **Default channel**: set in `electron/capacitor.electron.config.ts` (see Option 1 in Step 6), not in `strings.xml` or `Info.plist`.
- **Rollback**: kill-safe. If the app is closed or crashes before `ready()`, the rollback happens on the next start.
- **Storage**: bundles and state live in the `capawesome-live-update` directory inside the app's Electron `userData` directory. Quit the app and delete it to reset the SDK state and the device ID.
- **Binary updates**: changes to `electron/`, Electron itself, or a plugin's Electron implementation need a new desktop release (for example via `electron-updater`).

## Advanced Topics

Read `live-update-advanced-topics.md` for channels, rollbacks, code signing, gradual rollouts, self-hosting, delta updates, devices, analytics, debugging, and limits.
