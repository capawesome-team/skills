# Update Strategies

The snippets below use the **Capacitor** API. For **Cordova**, the same strategies apply with three differences: access the plugin via `cordova.plugins.LiveUpdate`, run startup code inside a `deviceready` listener, and configure the strategy via the `AUTO_UPDATE_STRATEGY` preference in `config.xml`. See [Cordova Variants](#cordova-variants) at the end for ready-to-use examples.

## Choose a Strategy

| Strategy | Download | Apply | Use it when |
| --- | --- | --- | --- |
| Background | Automatic, in the background | At the next app start | The simplest setup. No code. |
| Always Latest (recommended) | Automatic, in the background | After the user confirms a prompt | Users should get updates fast and keep control. |
| Force Update | At app start, behind the splash screen | At once | An old version is unsafe to run. |
| Manual Sync | When the code calls `sync()` | When the code calls `reload()` | The app decides when to check. |
| Instant | After a silent push notification | At once | A critical fix must reach devices now. |

Use Always Latest unless the user asks for another one. In every strategy call `ready()` first, before `sync()` or any other method that changes the bundle.

## Background

Set `autoUpdateStrategy: "background"` in the plugin config (Capacitor) or `AUTO_UPDATE_STRATEGY=background` in `config.xml` (Cordova). No additional code needed.

Behavior:
- Checks for updates at app startup and on resume (if last check >15 min ago).
- Downloads in the background.
- Applies on next app launch.

To force a check during development, force-close and restart the app.

## Always Latest (Recommended)

Combines background updates with a user prompt when an update is ready.

```typescript
import { LiveUpdate } from "@capawesome/capacitor-live-update";

void LiveUpdate.ready();

LiveUpdate.addListener("nextBundleSet", async (event) => {
  if (event.bundleId) {
    const shouldReload = confirm("A new update is available. Install now?");
    if (shouldReload) {
      await LiveUpdate.reload();
    }
  }
});
```

Set `autoUpdateStrategy: "background"` in the config.

## Force Update

Users must run the latest bundle before they can use the app. Keep the splash screen visible while the update check runs. Then reload if there is an update, or hide the splash screen if there is none.

The code needs the `@capacitor/splash-screen` plugin. If `package.json` does not list it, install it in the major version of `@capacitor/core`, then run `npx cap sync`:

```bash
npm install @capacitor/splash-screen@9
```

For a Capacitor 6, 7 or 8 project, use `@capacitor/splash-screen@6`, `@capacitor/splash-screen@7` or `@capacitor/splash-screen@8`. Do not use the `latest` tag and do not leave the version out.

```typescript
import { SplashScreen } from "@capacitor/splash-screen";
import { LiveUpdate } from "@capawesome/capacitor-live-update";

const checkForUpdate = async () => {
  await LiveUpdate.ready();
  const { nextBundleId } = await LiveUpdate.sync();
  if (nextBundleId) {
    await LiveUpdate.reload();
  } else {
    await SplashScreen.hide();
  }
};

void checkForUpdate();
```

Turn off the automatic hiding of the splash screen in the Capacitor config:

```diff
   plugins: {
+    SplashScreen: {
+      launchAutoHide: false,
+    },
     LiveUpdate: {
       appId: "<APP_ID>",
-      autoUpdateStrategy: "background",
+      autoUpdateStrategy: "none",
     },
   },
```

Set `autoUpdateStrategy: "none"` so that only one update mechanism runs. Every cold start on a slow connection makes the user wait for the download. Use this strategy only when an old version is unsafe.

## Instant

For critical updates. A silent push notification tells the app to check for an update at once. When the notification arrives, call `sync()` and then `reload()`. This needs push infrastructure such as Firebase Cloud Messaging. Set `autoUpdateStrategy: "none"`. For the push setup read the `capacitor-push-notifications` skill.

## Manual Sync

For full control over when updates are checked (e.g. sync on app resume), set `autoUpdateStrategy: "none"` in the config and implement sync manually.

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

## Advanced: Manual Fetch + Download

Use this only when the app must decide between the download and the apply step, for example with a prompt or a check of the custom properties. Otherwise use Manual Sync. Set `autoUpdateStrategy: "none"` when using this approach.

The code depends on the installed plugin version. Read it with `npm ls @capawesome/capacitor-live-update` (Cordova: `npm ls @capawesome/cordova-live-update`). Never update the Capacitor plugin to 9.x in a Capacitor 6, 7 or 8 app to get `downloadLatestBundle()`. Version 9.x needs Capacitor 9.

**Capacitor plugin 9.0.0 or newer, Cordova plugin 0.3.0 or newer:** use `downloadLatestBundle()`. It checks for the latest bundle, downloads it and verifies it:

```typescript
import { LiveUpdate } from "@capawesome/capacitor-live-update";

const downloadAndApply = async () => {
  const { bundleId } = await LiveUpdate.downloadLatestBundle();
  if (!bundleId) return;

  const shouldInstall = confirm("A new update is ready. Install now?");
  if (shouldInstall) {
    await LiveUpdate.setNextBundle({ bundleId });
    await LiveUpdate.reload();
  }
};
```

`bundleId` is `null` if there is no new bundle. Keep the `if (!bundleId) return;` line, because `setNextBundle()` with `null` resets the app to the built-in bundle. With these versions, the code for older versions does nothing for a bundle on Capawesome Cloud.

**Capacitor plugin 8.x or older, Cordova plugin 0.2.x or older:** use `fetchLatestBundle()` and `downloadBundle()`:

```typescript
import { LiveUpdate } from "@capawesome/capacitor-live-update";

const checkAndApply = async () => {
  const { bundleId, downloadUrl, artifactType, checksum, signature } =
    await LiveUpdate.fetchLatestBundle();

  if (!bundleId || !downloadUrl) return;

  const { bundleId: currentId } = await LiveUpdate.getCurrentBundle();
  if (bundleId === currentId) return;

  await LiveUpdate.downloadBundle({
    url: downloadUrl,
    bundleId,
    artifactType,
    checksum,
    signature,
  });

  await LiveUpdate.setNextBundle({ bundleId });
  await LiveUpdate.reload();
};
```

`downloadBundle()` fails with the error code `BUNDLE_ALREADY_EXISTS` when the bundle was downloaded before. Check `getDownloadedBundles()` first, or catch the error and continue with `setNextBundle()`.

## Cordova Variants

For Cordova, run startup logic inside a `deviceready` listener and access the plugin via `cordova.plugins.LiveUpdate`.

### Always Latest (Cordova)

Set `AUTO_UPDATE_STRATEGY=background` in `config.xml`.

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

### Force Update (Cordova)

Set `AUTO_UPDATE_STRATEGY=none` and keep the splash screen visible with `<preference name="AutoHideSplashScreen" value="false" />` in `config.xml`:

```javascript
document.addEventListener("deviceready", async () => {
  await cordova.plugins.LiveUpdate.ready();

  const { nextBundleId } = await cordova.plugins.LiveUpdate.sync();
  if (nextBundleId) {
    await cordova.plugins.LiveUpdate.reload();
  } else {
    navigator.splashscreen.hide();
  }
});
```

### Manual Sync (Cordova)

Set `AUTO_UPDATE_STRATEGY=none` in `config.xml` and sync on resume:

```javascript
document.addEventListener("deviceready", async () => {
  await cordova.plugins.LiveUpdate.ready();

  document.addEventListener("resume", async () => {
    const { nextBundleId } = await cordova.plugins.LiveUpdate.sync();
    if (nextBundleId) {
      const shouldReload = confirm("A new update is available. Install now?");
      if (shouldReload) {
        await cordova.plugins.LiveUpdate.reload();
      }
    }
  });
});
```

### Manual Fetch + Download (Cordova)

Set `AUTO_UPDATE_STRATEGY=none` in `config.xml`. This code needs version 0.3.0 or newer of the Cordova plugin:

```javascript
document.addEventListener("deviceready", async () => {
  await cordova.plugins.LiveUpdate.ready();

  const { bundleId } = await cordova.plugins.LiveUpdate.downloadLatestBundle();
  if (!bundleId) return;

  const shouldInstall = confirm("A new update is ready. Install now?");
  if (shouldInstall) {
    await cordova.plugins.LiveUpdate.setNextBundle({ bundleId });
    await cordova.plugins.LiveUpdate.reload();
  }
});
```

With version 0.2.x or older, take the code for older versions from [Advanced: Manual Fetch + Download](#advanced-manual-fetch--download). Remove the `import` line, replace `LiveUpdate` with `cordova.plugins.LiveUpdate`, and run the body of `checkAndApply` inside the `deviceready` listener after `ready()`.
