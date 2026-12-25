# Live Updates (Cordova)

Set up OTA updates for **Cordova** apps using Capawesome Cloud via the `@capawesome/cordova-live-update` plugin.

For **Capacitor** apps, read `live-updates-capacitor.md` instead.

The Cordova plugin offers the same methods as the Capacitor plugin. The differences are how it is installed (a Cordova plugin), how it is configured (`config.xml` preferences instead of `capacitor.config.ts`), and how it is accessed at runtime (`cordova.plugins.LiveUpdate` after `deviceready`).

`<APP_ID>` comes from Step 3 of `SKILL.md`. Create the app with `--type cordova`.

The commands below use `cordova`. If the Cordova CLI is not installed globally, use `npx cordova` instead.

## Prerequisites

- **cordova-android `>=13.0.0`** and/or **cordova-ios `>=7.0.0`**. Check `package.json`.
- The app must use the **default custom WebView scheme**. The plugin does **not** work if `config.xml` sets `<preference name="Scheme" value="file" />` or `<preference name="AndroidInsecureFileModeEnabled" value="true" />`. Verify these are not set before continuing.
- The plugin `cordova-plugin-ionic-webview` must **not** be installed. It serves the web content itself, so downloaded bundles are ignored without an error. Check `package.json` and `config.xml`. If it is present, tell the user and remove it after they agree: `cordova plugin remove cordova-plugin-ionic-webview`.

## Contents

- Step 1: Install the Live Update Plugin
- Step 2: Configure the Plugin
- Step 3: Call `ready()` for Rollback Protection
- Step 4: Add Update Logic
- Step 5: Add the iOS Privacy Manifest Entry
- Step 6: Set Up Version Handling
- Step 7: Apply the Configuration
- Check Whether Released Apps Read a Channel
- Step 8: Test the Setup (Optional)
- Step 9: Publish the First Bundle
- Step 10: Ship a New Native Build
- Advanced Topics

## Step 1: Install the Live Update Plugin

```bash
cordova plugin add @capawesome/cordova-live-update --variable APP_ID=<APP_ID>
```

Replace `<APP_ID>` with the Capawesome Cloud app ID (a UUID).

## Step 2: Configure the Plugin

Configure the plugin through `<preference>` elements in `config.xml`. Add them inside the `<widget>` element:

```diff
 <widget id="com.example.app" version="1.0.0" xmlns="http://www.w3.org/ns/widgets">
+    <preference name="APP_ID" value="<APP_ID>" />
+    <preference name="AUTO_UPDATE_STRATEGY" value="background" />
+    <preference name="AUTO_BLOCK_ROLLED_BACK_BUNDLES" value="true" />
+    <preference name="READY_TIMEOUT" value="10000" />
```

Read `live-update-configuration.md` for all configuration options and the full mapping from preferences to options.

> **Important:** Cordova only reads these preferences when a platform is added. Changes do not take effect until the affected platforms are removed and added again (see Step 7).

## Step 3: Call `ready()` for Rollback Protection

The `READY_TIMEOUT` and `AUTO_BLOCK_ROLLED_BACK_BUNDLES` preferences above turn on rollback protection. Call `ready()` as early as possible inside a `deviceready` listener to signal that the new bundle started successfully. Add it to the main JavaScript file of the app. This is the script that `www/index.html` loads after `cordova.js`, usually `www/js/index.js`. To find it, read the `<script>` tags: `grep -n "<script" www/index.html`. If the project has a web build step that writes to `www`, edit the source file of that script and not the built file:

```javascript
document.addEventListener("deviceready", async () => {
  await cordova.plugins.LiveUpdate.ready();
});
```

If `ready()` is not called within `READY_TIMEOUT` milliseconds, the plugin rolls back to the built-in bundle. Setting `READY_TIMEOUT` to `0` disables rollback protection.

## Step 4: Add Update Logic

With `AUTO_UPDATE_STRATEGY=background`, the plugin downloads updates on its own. Add a listener that asks the user to apply an update as soon as it is ready. **Important:** Always show a confirmation dialog before reloading. Never call `reload()` without user consent.

Replace the listener from Step 3 with this one:

```javascript
document.addEventListener("deviceready", async () => {
  await cordova.plugins.LiveUpdate.ready();

  cordova.plugins.LiveUpdate.addListener("nextBundleSet", async (event) => {
    if (event.bundleId) {
      const shouldReload = confirm("A new update is available. Install now?");
      if (shouldReload) {
        await cordova.plugins.LiveUpdate.reload();
      }
    }
  });
});
```

Copy this snippet exactly. Do not simplify or omit the `confirm()` dialog.

Read `update-strategies.md` for alternative strategies (Force Update, Manual Sync).

## Step 5: Add the iOS Privacy Manifest Entry

Skip this step if the app has no iOS platform.

The plugin uses the `UserDefaults` API and must declare it in the iOS privacy manifest. With **cordova-ios `>=7.1.0`**, configure this through a `<privacy-manifest>` element inside the iOS platform in `config.xml`:

```xml
<!-- config.xml -->
<platform name="ios">
  <privacy-manifest>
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
  </privacy-manifest>
</platform>
```

If `config.xml` already has a `<platform name="ios">` element, add the `<privacy-manifest>` element to it. If a `<privacy-manifest>` element with the key `NSPrivacyAccessedAPITypes` already exists, add only the `<dict>` to its array.

## Step 6: Set Up Version Handling

A live update bundle must fit the native binary it runs on. If a bundle uses a plugin that an older native version does not have, the app crashes at start. Version handling makes sure that a bundle only reaches native versions that can run it.

Use **versioned channels** unless the user asked for another approach:

1. **Versioned channels (recommended):** Each native version gets its own channel. The channel is set in the native projects at build time.
2. **Versioned bundles:** One channel. Each upload carries a range of native versions. No native changes.
3. **No version handling:** Only for a first test. Not for production.

### Option 1: Versioned Channels

If `ios` is listed under `cordova.platforms` in `package.json`, read the installed Cordova iOS version first:

```bash
grep -m1 '"version"' node_modules/cordova-ios/package.json
```

- `8.0.0` or later: go on with the steps below.
- `7.x`: the iOS step below does not work. Cordova iOS 7 defines neither `MARKETING_VERSION` nor `CURRENT_PROJECT_VERSION`, and the channel would be `production-` without a version. Tell the user that Option 1 needs Cordova iOS 8, and use Option 2 for the whole app.
- No output: ask the user for the Cordova iOS version of the app.

**Android**: create a `build-extras.gradle` file next to `config.xml`:

```groovy
// build-extras.gradle
android {
    applicationVariants.all { variant ->
        variant.resValue "string", "capawesome_live_update_default_channel",
                         "production-" + variant.versionName
    }
}
```

Include it via `config.xml`:

```xml
<!-- config.xml -->
<platform name="android">
  <resource-file src="build-extras.gradle" target="app/build-extras.gradle" />
</platform>
```

**iOS**: add the channel key to `Info.plist` via `config.xml`:

```xml
<!-- config.xml -->
<platform name="ios">
  <config-file target="*-Info.plist" parent="CapawesomeLiveUpdateDefaultChannel">
    <string>production-$(MARKETING_VERSION)</string>
  </config-file>
</platform>
```

Find the version name of the native app. It is needed in Step 8 and Step 9:

- The version name is the attribute `version` of the `<widget>` element in `config.xml`. Android and iOS both use it.
- A channel name may only contain letters, numbers, dots, hyphens and underscores. If the version name has another character (for example `1.2.3 staging` or `1.2.3+45`), tell the user. Either the user changes the version name, or the channel is built from the version code. Read "Version Code Instead of Version Name" in `live-update-advanced-topics.md` for that.
- If a build tool sets the version at build time, `config.xml` does not show the real value. Ask the user for the version name of the released app in that case. Do not guess it.

From now on every bundle is uploaded to `production-<VERSION_NAME>`. After each native release with a new version name, create the new channel and upload to it. All builds with the same version name share one channel, so tell the user to raise the version name with every native release.

### Option 2: Versioned Bundles

Set the `DEFAULT_CHANNEL` preference in `config.xml`:

```xml
<preference name="DEFAULT_CHANNEL" value="production" />
```

Pass the range of native versions with every upload, also in Step 8 and Step 9:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path www --channel production --android-min <VERSION_NAME> --android-max <VERSION_NAME> --ios-min <VERSION_NAME> --ios-max <VERSION_NAME> --yes --json
```

- `--android-min` / `--android-max`: the minimum and maximum Android version name (`versionName`) that the bundle supports, such as `1.2.0`.
- `--ios-min` / `--ios-max`: the minimum and maximum iOS version name (`CFBundleShortVersionString`) that the bundle supports, such as `1.2.0`.
- `--android-eq` / `--ios-eq`: the exact version name of the native binary that already includes this bundle. Devices on that version do not download it while they run their built-in bundle.
- An app that still uses version codes passes version codes (`versionCode`, `CFBundleVersion`) for these options. Read the version type of the app with `npx @capawesome/cli api /v1/apps/<APP_ID>` (field `liveUpdateNativeVersionType`). See [Migrate from version codes](https://capawesome.io/docs/cloud/live-updates/bundles.md#migrate-from-version-codes).

### Option 3: No Version Handling

Change nothing. Devices use the default channel of the app, which is `default` for a new app. Upload to `default` in Step 8 and Step 9. Tell the user that this is not safe for production.

## Step 7: Apply the Configuration

Cordova reads plugin preferences only when a platform is added. After changing any `<preference>`, `<privacy-manifest>`, or version handling entry, remove and add the affected platforms again:

```bash
cordova platform rm android ios
cordova platform add android ios
```

Name only the platforms that the project has.

## Check Whether Released Apps Read a Channel

Do this check always. Step 8 and Step 9 use its result.

A bundle that is uploaded to a channel is live at once for every device that reads this channel. Find out whether such devices can exist. Run this in the folder of `package.json`:

```bash
git show HEAD:./package.json | grep -c "cordova-live-update"
```

- The output is `0`: the plugin is not part of the last commit, so no released build contains it. Remember **released apps: no**.
- Any other output, or an error: ask the user "Did users or testers already get a build of this app that contains the Live Update plugin?" Remember **released apps: no** only for a clear no. Treat "yes" and "not sure" as **released apps: yes**.

## Step 8: Test the Setup (Optional)

A test bundle must never be live on a channel that released apps read. So this step has two conditions:

- **Released apps: yes.** Skip this step. Tell the user why: a test bundle on a channel that released apps read would reach real users. Continue with Step 9.
- **Released apps: no.** Ask the user whether they would like to test the live update on a device. If declined, continue with Step 9.

After a test bundle was uploaded, Step 9 must run in every case, also when the test failed or the user stopped it. Step 9 replaces the test bundle with the clean web assets.

### Prepare the Channel

1. Name the channel that the local build reads. Use it as `<CHANNEL_NAME>`: `production-<VERSION_NAME>` (Option 1), `production` (Option 2), or `default` (Option 3). If Android and iOS have different version names, there are two channels. Test on the channel of the platform that is tested.
2. List the channels of the app:

```bash
npx @capawesome/cli apps:channels:list --app-id <APP_ID> --json
```

3. Create each channel that is missing. The channel `default` already exists:

```bash
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL_NAME> --json
```

### Make a Visible Change

Pick an easily noticeable element in the app's web source (for example a heading, a label, or a background color). Apply a small, obvious change so the update is easy to spot. For example, append " - Live Update Test" to a heading.

### Build and Upload the Test Bundle

The web assets folder of a Cordova app is usually `www`. If the project has a web build step that writes to `www` (for example an Ionic or Angular build), run it before `cordova prepare`.

```bash
cordova prepare
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path www --channel <CHANNEL_NAME> --yes --json
```

With versioned bundles (Option 2), add the version options from Step 6.

### Revert the Visible Change

Revert the change made above so the app source is back to its original state.

### Rebuild the Native Project

If the project has a web build step that writes to `www`, run it again first. Name only the platforms that the project has:

```bash
cordova build android
cordova build ios
```

The native app now holds the original web assets, and the cloud holds the changed bundle.

Check that the web assets are clean. Search them for the text of the visible change. The command must print nothing:

```bash
grep -rl "Live Update Test" www
```

### Verify on Device

Tell the user to perform the following steps:

1. Run the app on a real device or emulator (`cordova run android` / `cordova run ios`, or from Android Studio / Xcode).
2. Wait for the update prompt to appear and accept it. The visible change from the uploaded bundle should appear after reload. If no prompt appears after about 30 seconds, force-close and reopen the app to trigger a check.
3. If the change does not appear, check Android Logcat or the iOS Xcode console for Live Update SDK log output. Then read the debugging part of `live-update-advanced-topics.md`.

After testing, tell the user: Once a live update bundle has been applied, the app points to that bundle instead of the default one. To use the original assets again, call `cordova.plugins.LiveUpdate.reset()` or completely uninstall and reinstall the app. This is only relevant during development. In production, the default bundle is restored on each native app update.

The test bundle is now the newest bundle of `<CHANNEL_NAME>`. Continue with Step 9 right away, whatever the result of the test was.

## Step 9: Publish the First Bundle

This step uploads the clean web assets to the channel. After a test bundle was uploaded in Step 8, this step must run in every case, also when the test failed or the user stopped it. Its upload replaces the test bundle as the newest bundle of the channel. Do not use `apps:liveupdates:rollback` for that. It fails when the channel has only one bundle.

1. With **released apps: yes**, this upload changes the app of real users. Ask the user first whether the current web assets should go live on the channel that the app reads. If not, skip the rest of this step.
2. If Step 8 was skipped, do its part "Prepare the Channel" now.
3. Prepare the web assets. The web assets folder of a Cordova app is usually `www`. If the project has a web build step that writes to `www`, run it first. If a test bundle was uploaded in Step 8, the visible change must be reverted before, and the `grep` check of Step 8 must print nothing after it:

```bash
cordova prepare
```

4. Upload the bundle. With versioned bundles (Option 2), add the version options from Step 6:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path www --channel <CHANNEL_NAME> --yes --json
```

The last block of the output is `{ "appBuildId": "<BUILD_ID>", "appBuildArtifactId": "<BUNDLE_ID>" }`.

5. If Android and iOS have different version names, there are two channels. Deploy the same bundle to the second one:

```bash
npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --channel <SECOND_CHANNEL_NAME> --json
```

If a command of this step fails, stop and tell the user. Do not go on to Step 10. After a test in Step 8, a failed upload means that the test bundle is still the newest bundle of the channel.

If a test bundle was uploaded in Step 8, tell the user: older deployments of `<CHANNEL_NAME>` still hold the test bundle. A later rollback of this channel must never go back to them.

The Analytics page of the app (`https://console.cloud.capawesome.io/apps/<APP_ID>/analytics`) shows applied, failed, and rolled back updates.

## Step 10: Ship a New Native Build

Steps 1 to 7 changed the native app. Live updates only work on devices that run a native build with these changes.

1. If a test bundle was uploaded in Step 8, the upload of Step 9 must have succeeded before this step starts. A test bundle that is still the newest bundle of a channel reaches every user of the new native version.
2. If the native apps are built from Git (Capawesome Cloud Native Builds or another CI), commit and push the changes first. Ask the user before committing or pushing.
3. Build and release the native apps the way the project does it. To build in Capawesome Cloud, read `native-builds.md`.
4. Tell the user: users of older native versions get no live updates until they install the new version from the store.

## Advanced Topics

Read `live-update-advanced-topics.md` for channels, rollbacks, code signing, gradual rollouts, self-hosting, delta updates, devices, analytics, debugging, and limits.
