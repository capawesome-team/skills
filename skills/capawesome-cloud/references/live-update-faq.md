# Frequently Asked Questions

## Compliance

### Are Live Updates compliant with Apple App Store policies?

Yes. The App Store Review Guidelines allow interpreted code to be downloaded as long as it does not change the primary purpose of the app, does not create a store for other code, and does not bypass the signing or the sandbox of the system. Live Updates only update the web layer that runs in the web view.

### Are Live Updates compliant with Google Play policies?

Yes. The Device and Network Abuse policy of Google Play forbids apps to modify or replace themselves outside of Google Play, with an exception for code that runs in a runtime such as JavaScript in a web view. Live Updates only modify the web layer.

## Frameworks

### Which frameworks are supported?

Android and iOS apps built with Capacitor or Cordova, and desktop apps built with the Capacitor Electron platform (`@capawesome/capacitor-electron`). The Capacitor Tauri platform compiles the web assets into the binary, so Live Updates are not available there. React Native and Expo apps are not supported by Capawesome Cloud Live Updates.

## Updates

### What are binary-compatible changes?

Changes that only affect the web layer and need no new native build. Ask this question: does the change require compiling the native project again? If yes, it must go through the stores.

| Change | Live update possible |
| --- | --- |
| HTML, CSS, JavaScript | Yes |
| Images, fonts, JSON, web-only assets | Yes |
| Upgrade of the web framework (Angular, React, Vue) | Yes |
| A pure JavaScript dependency added or updated | Yes |
| A Capacitor or Cordova plugin added or removed | No |
| A major version bump of a Capacitor or Cordova plugin | Usually no |
| Native code (Java, Kotlin, Swift, Objective-C) | No |
| `AndroidManifest.xml`, `Info.plist`, entitlements | No |
| App icon, splash screen | No |

### What is the maximum bundle size?

A single bundle can be up to 1 GB. To make bundles smaller:

1. Remove source maps and optimize assets.
2. Load heavy static assets from a CDN instead of shipping them in the bundle.
3. Self-host the bundle.

### What happens when a bundle is deleted?

It can no longer be downloaded. Devices that already downloaded the bundle continue using it until they get a new update. If the channel has other bundles, the previous one becomes the latest.

### Are old bundles deleted automatically?

Yes. A bundle that is no longer served to any device is deleted automatically when the data retention period of the plan ends. Channels that no device uses are deleted in the same way. The default channel is kept.

## Channels

### What happens when a channel is deleted?

Only the channel is removed. Its bundles and deployments stay until their data retention period ends. Devices that already downloaded a bundle continue using it until they get a new update.

## Devices and Billing

Plans, included usage, and prices are on https://capawesome.io/pricing/. Never state prices or included amounts from memory.

### How are Monthly Active Users (MAU) counted?

A device counts as one active user the first time it checks for an update in a month. More checks by the same device in that month do not add to the count. Deleting a device does not lower it. The count is for all apps of the organization together.

### What happens when the included MAU are used up?

Devices that were already counted keep receiving updates. Devices that were not counted yet receive no updates until the next month. Every device keeps running the bundle it already has. To keep new devices updating, the user raises the spend limit on the Billing page of the organization. The spend limit starts at 0, so nothing is billed beyond the plan unless the user allows it.

### Are data transfer and storage limited?

No. Delivering and storing bundles is not metered. A fair use policy applies.

### How to turn Live Updates off for an app?

On the Settings page of the app in the Console. The devices of the app then receive no updates and no longer count as monthly active users. Uploading a bundle to the app fails while Live Updates are off.

### What happens if a device is deleted?

It is removed from the device list. It is restored at its next update check. The MAU count does not change.

## Privacy

### Is PII collected?

No. The SDK sends what is needed to deliver updates: app ID, app version code and name, platform, a random device ID, the current bundle ID, the channel name, the OS version, and the SDK version. If an update fails, the SDK also reports the bundle ID and the reason. A custom ID is sent only if the app sets one. Do not put personal data into the custom ID.

## Development

### Why are local changes not visible after installing a live update?

Once a live update bundle is active, it takes precedence over the default bundle. Options:
1. Call `LiveUpdate.reset()` then reload.
2. Reinstall the app.
3. Increase the native version code (the default bundle is restored on a native update).

### Do not use Live Reload during testing

The Live Reload development feature uses a dev server, not the local file system. Start the app without Live Reload when testing live updates:

```bash
# Capacitor
npx cap run android
# Cordova
cordova run android
```

### How to test other parts of the app without receiving live updates?

Sync with a channel that does not exist:

```typescript
await LiveUpdate.sync({ channel: "non-existent-channel" });
```

## Self-Hosting

### Which limits still apply to self-hosted bundles?

Monthly active users still count, because devices check for updates through Capawesome Cloud. Only the bundle files move to the own server. Channels, rollouts, rollbacks, and code signing work the same way. Delta updates are not supported.

## Cordova

### Does the Cordova plugin require a specific WebView scheme?

Yes. `@capawesome/cordova-live-update` requires the **default custom WebView scheme** (`https://localhost` on Android, `app://localhost` on iOS). It does **not** work if `config.xml` sets `<preference name="Scheme" value="file" />` or `<preference name="AndroidInsecureFileModeEnabled" value="true" />`.

### Does it work with `cordova-plugin-ionic-webview`?

No. That plugin serves the web content itself, so downloaded bundles are ignored: `sync()` and `reload()` seem to work, but the web view keeps showing the content of the app binary. Remove it with `cordova plugin remove cordova-plugin-ionic-webview`. Modern Cordova does not need it.

### Why don't my Cordova preference changes take effect?

Cordova reads plugin `<preference>` values only when a platform is added. After changing any Live Update preference, run `cordova platform rm <platform>` followed by `cordova platform add <platform>`.

### Is the Cordova API the same as Capacitor?

The methods are the same. Access the plugin via `cordova.plugins.LiveUpdate` after `deviceready`. See `live-update-plugin-api.md`.
