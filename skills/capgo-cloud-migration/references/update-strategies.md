# Update Strategies: Capgo → Capawesome

Apply the section that the table in Step 6 of `SKILL.md` names for the recorded Capgo `autoUpdate` value. The Capawesome strategies are described in [Update Strategies](https://capawesome.io/docs/cloud/live-updates/update-strategies.md).

One rule holds for every strategy: call `LiveUpdate.ready()` as early as possible at app start, and always before `sync()` or any other method that changes the bundle.

## 1. Background

For Capgo `autoUpdate: true`, `'atBackground'`, and `'atInstall'`.

Set `autoUpdateStrategy: 'background'` in the `LiveUpdate` config (done in Step 4 of `SKILL.md`). No sync code is needed. Add only the `ready()` call:

```typescript
import { LiveUpdate } from '@capawesome/capacitor-live-update';

void LiveUpdate.ready();
```

The plugin checks at app start and on resume (on resume only if the last check is more than 15 minutes old) and downloads in the background. One difference to Capgo: the update is applied at the next app start, not when the app goes to the background.

## 2. Always Latest

For Capgo `autoUpdate: 'always'`.

Keep `autoUpdateStrategy: 'background'` and add a `nextBundleSet` listener that asks the user to apply the update at once. Add this code early in the app's initialization:

```typescript
import { LiveUpdate } from '@capawesome/capacitor-live-update';

void LiveUpdate.ready();

LiveUpdate.addListener('nextBundleSet', async (event) => {
  if (event.bundleId) {
    const shouldReload = confirm('A new update is available. Install now?');
    if (shouldReload) {
      await LiveUpdate.reload();
    }
  }
});
```

Copy the listener exactly. Do not simplify or omit the `confirm()` dialog. `reload()` drops the in-memory state of the app, for example unsaved input. Capgo applied the update without asking.

## 3. Force Update

For Capgo `autoUpdate: 'onLaunch'`, and for `'atInstall'` if the user needs an update to be applied at the first start.

Keep the splash screen visible until the sync is done. Leave `autoUpdateStrategy` out of the config, so that only one update mechanism runs. Set `launchAutoHide: false` in the `SplashScreen` config of `capacitor.config`:

```diff
   plugins: {
+    SplashScreen: {
+      launchAutoHide: false
+    },
     LiveUpdate: {
```

Then add this code at app start:

```typescript
import { SplashScreen } from '@capacitor/splash-screen';
import { LiveUpdate } from '@capawesome/capacitor-live-update';

const initializeApp = async () => {
  await LiveUpdate.ready();
  const { nextBundleId } = await LiveUpdate.sync();
  if (nextBundleId) {
    await LiveUpdate.reload();
  } else {
    await SplashScreen.hide();
  }
};

initializeApp();
```

This replaces Capgo's `autoSplashscreen` too. The user waits on a slow connection while the bundle downloads. Consider the background strategy instead. If `sync()` rejects, for example without a network, hide the splash screen in a `catch` block so that the app still starts.

## 4. Manual

For Capgo `autoUpdate: false`, `'off'`, and `'onlyDownload'`.

Leave `autoUpdateStrategy` out of the config. Keep the existing manual `getLatest()`/`download()`/`next()` flow and migrate it with the method mapping from Step 5 of `SKILL.md` and `api-mapping.md`.

For `'onlyDownload'`, Capgo downloaded the bundle by itself and the app applied it. In Capawesome the app must also start the download. Download on the App `resume` event and leave the call of `setNextBundle()` to the code that applied the update before:

```typescript
import { App } from '@capacitor/app';
import { LiveUpdate } from '@capawesome/capacitor-live-update';

void LiveUpdate.ready();

App.addListener('resume', async () => {
  const result = await LiveUpdate.fetchLatestBundle();
  const { bundleIds } = await LiveUpdate.getBundles();
  if (result.bundleId && result.downloadUrl && !bundleIds.includes(result.bundleId)) {
    await LiveUpdate.downloadBundle({
      artifactType: result.artifactType,
      bundleId: result.bundleId,
      url: result.downloadUrl,
    });
  }
});
```

This code is for version 8 or older of the Live Update plugin. With version 9 or newer, `fetchLatestBundle()` returns `downloadUrl` only for a self-hosted bundle, so this code skips every bundle on Capawesome Cloud. Replace the body of the listener with one call:

```typescript
App.addListener('resume', async () => {
  await LiveUpdate.downloadLatestBundle();
});
```

A simpler option is one `sync()` call in place of the whole flow. It downloads the latest bundle and sets it as the next bundle, which is applied at the next app start.

## 5. Periodic Checks (Capgo `periodCheckDelay`)

There is no interval option. The background strategy checks at app start and on resume, at most once every 15 minutes. For an app that stays in the foreground for a long time, add a JavaScript timer that calls `sync()`.
