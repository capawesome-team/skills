---
name: capacitor-push-notifications
description: "Guides the agent through setting up and using push notifications in Capacitor apps using Firebase Cloud Messaging via the @capacitor-firebase/messaging plugin. Covers Firebase project setup, plugin installation for Capacitor 6, 7, 8 and 9, platform-specific configuration (Android, iOS with Swift Package Manager or CocoaPods, Web), APNs key setup, the Push Notifications and Background Modes capabilities, requesting permissions, registering a device with a Firebase Installation ID or an FCM token, listening for notifications, topic subscriptions, notification channels, and testing. Do not use for local notifications, non-Firebase push providers, migrating Capacitor apps or plugins, or non-Capacitor mobile frameworks."
license: MIT
compatibility: "Requires Node.js, npm, and a Firebase project. Xcode on macOS and a paid Apple Developer Program membership are required for iOS; Android Studio for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-push-notifications
---

# Capacitor Push Notifications

Set up and use push notifications in Capacitor apps using Firebase Cloud Messaging (FCM) via the `@capacitor-firebase/messaging` plugin.

## Prerequisites

1. A **Capacitor 6, 7, 8 or 9** app. The plugin major version must match the Capacitor major version of the project (`@capacitor/core` in `package.json`):

   | Capacitor | Plugin version | `firebase` (Web SDK) | Status |
   | --------- | -------------- | -------------------- | ------ |
   | 9 | 9.x | `firebase@13` | Active support |
   | 8 | 8.x | `firebase@12` | Deprecated |
   | 7 | 7.x | `firebase@11` | Deprecated |
   | 6 | 6.x | `firebase@11` | Deprecated |

   Plugin version 9 differs from version 8 in four points that this skill handles:

   - On iOS it supports **Swift Package Manager only**. It has no CocoaPods support.
   - On iOS the app delegate passes a received remote notification to the plugin with `FirebaseMessagingPlugin.handleRemoteNotificationReceived(...)`. Version 8 uses a `NotificationCenter` post for this. See `references/ios-setup.md`.
   - It registers a device with a **Firebase Installation ID** (`register()`). The FCM token API (`getToken()`) is deprecated and still works.
   - On the Web it needs version 13 of the `firebase` package.

2. Node.js and npm installed. Capacitor 9 needs Node.js 24 or later. Version 13 of the `firebase` package needs Node.js 24.12 or later.
3. A **Firebase project**. Create one at [Firebase console](https://console.firebase.google.com/) if needed.
4. For **iOS**: A paid [Apple Developer Program](https://developer.apple.com/programs/) membership and Xcode installed. Plugin version 9 needs an iOS deployment target of 16.0 or later. Plugin version 8 needs 15.0 or later.
5. For **Android**: Android Studio installed. Plugin version 9 needs `minSdkVersion` 26 or later. Plugin version 8 needs 24 or later.
6. `@capacitor/push-notifications` must **not** be installed — it conflicts with `@capacitor-firebase/messaging`.

## Agent Behavior

- **Guide step-by-step.** Walk the user through the process one step at a time. Never present multiple unrelated questions at once.
- **Auto-detect before asking.** Check the project for platforms (`android/`, `ios/`), build tools, framework, and `package.json` dependencies. Only ask the user when something cannot be detected.
- **One decision at a time.** When a step requires user input, ask that single question, wait for the answer, then continue.
- **Present clear options.** Provide concrete choices (e.g., "Do you want to configure topic subscriptions? (yes/no)") instead of open-ended questions.
- **Hand console work to the user.** The Firebase console and the Apple Developer portal need a signed-in person. Give the user the exact steps from the reference file and wait for confirmation.
- **Never commit or print secrets.** An APNs `.p8` key and a Firebase service account key are secrets. Keep them out of the repository and out of the terminal output.

## MCP Servers

Two hosted MCP servers serve the current documentation, so both are always ahead of the guidance bundled with this skill:

- **[Capawesome MCP server](https://capawesome.io/docs/ai/mcp/capawesome.md)** — the Capawesome plugins, the Capawesome CLI, and Capawesome Cloud.
- **[Capacitor MCP server](https://capawesome.io/docs/ai/mcp/capacitor.md)** (unofficial) — Capacitor itself: the CLI, the `capacitor.config` file, the native Android and iOS projects, and the official plugin APIs.

Both expose `search_docs` and `get_doc_page`, so pick the server by topic before calling either.

- **If the MCP tools are available**, call `search_docs` on the server that owns the topic and read the matching page with `get_doc_page` before applying the guidance below. Where the two disagree, follow the documentation.
- **If they are not available**, mention once that the servers can be added with the commands below, then continue with this skill. Never block on it.

```bash
claude mcp add --transport http capawesome "https://mcp.capawesome.io/mcp"
claude mcp add --transport http capacitor "https://capacitor-mcp.capawesome.io/mcp"
```

Neither server needs an account or a token for documentation. See the `capawesome-mcp` and `capacitor-mcp` skills for full setup, including the Capawesome Cloud tools.

## Procedures

### Step 1: Analyze the Project

Auto-detect the following by reading project files — do **not** ask the user for information that can be inferred:

1. **Platforms**: Check which directories exist (`android/`, `ios/`). These are the platforms to configure.
2. **Build tool / framework**: Check for `vite.config.ts`, `angular.json`, `webpack.config.js`, `next.config.js`, etc.
3. **Capacitor version**: Read the `@capacitor/core` and `@capacitor/cli` versions from `package.json`. Record the major version of `@capacitor/core` and the full version of `@capacitor/cli`. The plugin version to install has the same major version.
4. **iOS package manager** (only if `ios/` exists): If `ios/App/CapApp-SPM/Package.swift` exists, the project uses Swift Package Manager. If `ios/App/Podfile` exists, it uses CocoaPods. In a **Capacitor 9 project with CocoaPods**, stop here. Plugin version 9 has no CocoaPods support. Tell the user, move the project to Swift Package Manager with the `capacitor-app-spm-migration` skill, then start again at this step.
5. **Conflicting plugins**: Check if `@capacitor/push-notifications` is in `package.json`. If found, warn the user it must be removed before proceeding:
   ```bash
   npm uninstall @capacitor/push-notifications
   ```
6. **Registration flow**: The plugin has two ways to register a device with FCM. Record which one the project uses. Steps 4, 5, 6, 8 and 10 depend on it.

   | Flow | API | Target that the server sends to | Plugin version |
   | ---- | --- | ------------------------------- | -------------- |
   | **Installation ID flow** | `register()`, `unregister()`, events `registered` and `unregistered` | Firebase Installation ID (FID) | 9 or later |
   | **Token flow** | `getToken()`, `deleteToken()`, event `tokenReceived` | FCM registration token | All versions. Deprecated in version 9 |

   On Android and iOS a native switch selects the flow in plugin version 9. It is a `<meta-data>` entry in `android/app/src/main/AndroidManifest.xml` and a key in `ios/App/App/Info.plist`. With the switch on, only the Installation ID flow works. With the switch off, only the token flow works. The Web has no switch.

   Decide in this order:

   1. **Capacitor 6, 7 or 8**: token flow. `register()` does not exist in these plugin versions.
   2. **Capacitor 9**: detect what the project has. Check the switch and the existing code. Run only the commands for files that exist. Replace `src` with the folder of the web source code:

      ```bash
      grep -c "firebase_messaging_installation_id_enabled" android/app/src/main/AndroidManifest.xml
      grep -c "FirebaseMessagingInstallationIdEnabled" ios/App/App/Info.plist
      grep -rn "FirebaseMessaging.register\|FirebaseMessaging.unregister" src
      grep -rn "FirebaseMessaging.getToken\|FirebaseMessaging.deleteToken\|tokenReceived" src
      ```

      A count above `0` means that the file names the switch. Read the entry to see its value. The switch is on with `android:value="true"` in the manifest and with `<true/>` in `Info.plist`.

      Check first whether the signs agree. One app uses one flow. The signs do **not** agree in these cases:

      - The switch is on for one native platform and off for the other.
      - The code calls `register()` or `unregister()` while the switch of a native platform is off. These calls reject there.
      - The switch is on while the code still uses `getToken()`, `deleteToken()` or `tokenReceived`. With the switch on, the two calls reject on that platform and the event is not emitted.
      - The code uses both APIs, for example `register()` and `getToken()`.

      In such a case, stop. Tell the user what was found and ask which flow the app should use. Then make the project agree with the answer:

      - **Installation ID flow**: If the code still uses the token API, follow "Move from the Token Flow to the Installation ID Flow" in `references/implementation.md`. If only the switch of one platform is off, Steps 4 and 5 set it.
      - **Token flow**: Remove the `<meta-data>` entry of the switch from `android/app/src/main/AndroidManifest.xml` and the key `FirebaseMessagingInstallationIdEnabled` with its value from `ios/App/App/Info.plist`. Remove the calls of `register()` and `unregister()` from the code.

      If the signs agree, read the flow from this table:

      | What the project has | Flow |
      | -------------------- | ---- |
      | A switch that is on, or code that calls `register()` or `unregister()` | Installation ID flow. The app already uses it. |
      | No switch that is on, and code that uses `getToken()`, `deleteToken()` or `tokenReceived` | Token flow. The app stays on tokens. |
      | None of these | Nothing is set up yet. Ask the user. |

   **Nothing is set up yet:** Ask the user which flow the app should use. Never decide this alone, because the server of the user must send to the same kind of target. Present the two options:

   - **Installation ID flow (recommended)**: The app gives the server a Firebase Installation ID. The server sends to it with the `fid` field of the FCM HTTP v1 API. Recommend it for a server that does not store FCM tokens yet.
   - **Token flow**: The app gives the server an FCM registration token. The token API is deprecated in plugin version 9.

   **Never turn the switch on without the user's yes.** Steps 4 and 5 add a missing switch only after the user chose the Installation ID flow in this step.

   An app that stays on tokens keeps working with plugin version 9 while the switch is off. Tell the user once that the token API is deprecated. A move to Installation IDs also changes the server of the user: it must send to the `fid` field of the FCM HTTP v1 API and remove the stored tokens. Move only when the user asks for it.

   The move has a fixed order. Replace the token calls in the code first, then set the switch on both native platforms. The steps are in `references/implementation.md`, section "Move from the Token Flow to the Installation ID Flow". Never set the switch while the code still calls `getToken()` or `deleteToken()`.

### Step 2: Set Up Firebase

Check if Firebase is already configured in the project:

- **Android**: Check if `android/app/google-services.json` exists.
- **iOS**: Check if `ios/App/App/GoogleService-Info.plist` exists **and** is part of the Xcode project: `grep -c "GoogleService-Info.plist" ios/App/App.xcodeproj/project.pbxproj` must print a number above `0`.

If Firebase is **not** configured for a detected platform, read `references/firebase-setup.md` and guide the user through the Firebase setup for each missing platform. The APNs key for iOS is part of that file.

If the files already exist, two things can still be missing. Check them in `references/firebase-setup.md`:

- **Android**: Run the two `grep` commands of the section "Check the Google Services Gradle Plugin".
- **iOS**: Ask the user whether the App ID has the Push Notifications capability and whether an APNs key is uploaded to Firebase. If not, follow the sections "Register the App ID", "Create an APNs Key" and "Upload the APNs Key to Firebase".

### Step 3: Install the Plugin

Install the plugin version that matches the Capacitor major version recorded in Step 1:

```bash
# Capacitor 9
npm install @capacitor-firebase/messaging@9 firebase@13

# Capacitor 8
npm install @capacitor-firebase/messaging@8 firebase@12

# Capacitor 7
npm install @capacitor-firebase/messaging@7 firebase@11

# Capacitor 6
npm install @capacitor-firebase/messaging@6 firebase@11
```

Run only the line for the detected version. Never install the plugin without a version. npm then installs the newest major version, which fails in an older Capacitor project.

The `firebase` package is the Firebase JavaScript SDK. The plugin uses it on the Web platform only. In plugin version 9 it is an optional peer dependency. An app that runs only on Android and iOS can leave it out, but then the bundler must be told to skip the package. The steps are in https://github.com/capawesome-team/capacitor-firebase/blob/main/docs/firebase-js-sdk.md. If the app also runs in a browser, or if in doubt, install it.

If the project already has other `@capacitor-firebase/*` plugins, keep all of them on the same major version. It is the major version of Capacitor in the project.

Do not run `npx cap sync` yet. Step 10 runs it once after all changes.

### Step 4: Configure Android

Skip if `android/` does not exist.

Read `references/android-setup.md` and apply the Android-specific configuration. For the Installation ID flow this includes the switch in `android/app/src/main/AndroidManifest.xml`.

### Step 5: Configure iOS

Skip if `ios/` does not exist.

Read `references/ios-setup.md` and apply the iOS-specific configuration. This includes the Swift Package Manager rules of the plugin version, the `AppDelegate.swift` methods, the Push Notifications and Background Modes capabilities, and for the Installation ID flow the switch in `ios/App/App/Info.plist`.

### Step 6: Configure Web (if applicable)

If the project targets the web (detected via build tool config or user confirmation):

Read `references/web-setup.md` and apply the Web-specific configuration. The VAPID key goes to `register()` in the Installation ID flow and to `getToken()` in the token flow.

### Step 7: Configure Capacitor Plugin Options

Ask the user if they want to customize how iOS presents a notification while the app is in the foreground. If yes, update the Capacitor configuration file.

In `capacitor.config.json`:

```json
{
  "plugins": {
    "FirebaseMessaging": {
      "presentationOptions": ["alert", "badge", "sound"]
    }
  }
}
```

In `capacitor.config.ts`, also add the type reference as the first line of the file:

```diff
+/// <reference types="@capacitor-firebase/messaging" />
+
 import { CapacitorConfig } from '@capacitor/cli';

 const config: CapacitorConfig = {
+  plugins: {
+    FirebaseMessaging: {
+      presentationOptions: ['alert', 'badge', 'sound'],
+    },
+  },
 };
```

Available values:

- `badge`: the badge count on the app icon is updated.
- `sound`: the device rings or vibrates when the push notification is received.
- `alert`: the push notification is displayed as a banner and in the notification list.
- `criticalAlert`: the push notification is displayed in a native dialog and bypasses the mute switch.

The default is `["alert", "badge", "sound"]`. An empty array disables all of them. The option only has an effect on iOS.

### Step 8: Add Push Notification Code

Read `references/implementation.md` and add the push notification code to the project. Adapt imports and structure to match the user's framework.

The implementation covers:
1. Requesting permissions
2. Registering the device with the flow recorded in Step 1: `register()` and the `registered` event in the Installation ID flow, `getToken()` in the token flow
3. Listening for incoming notifications
4. Handling notification taps

Use one flow only. Never add `register()` to an app on the token flow, and never add `getToken()` to an app on the Installation ID flow. An app that moves from tokens to Installation IDs follows the section "Move from the Token Flow to the Installation ID Flow" in `references/implementation.md`.

### Step 9: Configure Optional Features

Ask the user which optional features to enable:

1. **Topic subscriptions** — Subscribe/unsubscribe to FCM topics (Android/iOS only).
2. **Notification channels** — Create custom Android notification channels (Android SDK 26+ only).
3. **Token refresh listener**: Listen for FCM token changes (Android/iOS only, token flow only). The Installation ID flow needs no extra listener. A new ID arrives in the `registered` event.
4. **APNs token listener**: Receive the native APNs token (iOS only, plugin 8.2.0 or later).
5. **Delivered notifications**: List and remove the notifications on the notifications screen (Android/iOS only).
6. **Silent push completion**: Tell iOS when the app has finished handling a silent push notification (iOS only, plugin 9.0.0 or later).

For each selected feature, read `references/implementation.md` and apply the relevant code.

### Step 10: Sync and Test

1. Sync the project:
   ```bash
   npx cap sync
   ```

2. Read `references/testing.md` and guide the user through sending a test notification via the Firebase Console. The test target is the Firebase Installation ID in the Installation ID flow and the FCM token in the token flow.

## Error Handling

- **`@capacitor/push-notifications` conflict**: The `@capacitor-firebase/messaging` plugin cannot coexist with `@capacitor/push-notifications`. Uninstall the conflicting plugin: `npm uninstall @capacitor/push-notifications && npx cap sync`.
- **`npm install` fails with a peer dependency conflict**: The plugin major version does not match the Capacitor major version, or the `firebase` version is outside the supported range. Use the line for the detected Capacitor version in Step 3.
- **Plugin version 9 in a project with `ios/App/Podfile`**: Plugin version 9 supports Swift Package Manager only, so an iOS project on CocoaPods cannot use it. Move the project with the `capacitor-app-spm-migration` skill, then run `npx cap sync` again.
- **Plugin version 9: `register()` or `unregister()` rejects on Android or iOS**: The switch for Firebase Installation IDs is off. For the Installation ID flow, add it as described in `references/android-setup.md` and `references/ios-setup.md`, then run `npx cap sync`. For the token flow, use `getToken()` and `deleteToken()` instead.
- **Plugin version 9: `getToken()` or `deleteToken()` rejects on Android or iOS, or `tokenReceived` never fires**: The switch for Firebase Installation IDs is on while the code still uses the token API. Replace the token calls with `register()`, `unregister()` and the `registered` event. The steps are in `references/implementation.md`, section "Move from the Token Flow to the Installation ID Flow".
- **Plugin version 9: no `registered` event after `register()`**: Add the `registered` listener before the call to `register()`. The ID is never returned by `register()` itself.
- **Plugin version 8 on iOS with Swift Package Manager: package identity collision while resolving packages**: Add the `packageOptions` entry with `symlink: true` from `references/ios-setup.md`. It needs Capacitor CLI 8.4.0 or later.
- **Plugin version 9 on iOS: the build stops because of a `symlink` entry**: Plugin version 9 needs no `symlink` entry for `@capacitor-firebase/messaging`, and with Capacitor CLI 9.0.0 the entry stops the iOS build. Remove it as described in `references/ios-setup.md`.
- **iOS: No push notifications received**: Verify the APNs key is uploaded to the Firebase console. Verify `aps-environment` is in the entitlements file of the app and `remote-notification` is in `ios/App/App/Info.plist`, with the checks in `references/ios-setup.md`. Verify `ios/App/App/AppDelegate.swift` contains the three methods from `references/ios-setup.md`.
- **Plugin version 9 on iOS: `notificationReceived` is not called for silent push notifications**: `ios/App/App/AppDelegate.swift` still has the line of plugin version 8 that posts the `didReceiveRemoteNotification` notification. Plugin version 9 does not listen for it. Replace the line with the `FirebaseMessagingPlugin.handleRemoteNotificationReceived(...)` call and add `import FirebaseMessagingPlugin`, as described in `references/ios-setup.md`, section "AppDelegate.swift". Silent push notifications in the background also need `remote-notification` in `ios/App/App/Info.plist`.
- **iOS: `didRegisterForRemoteNotificationsWithDeviceToken` not called**: Ensure the Push Notifications capability is enabled. Check that the app's bundle ID matches the one registered in Firebase and in the Apple Developer portal.
- **iOS: Firebase is not configured at startup**: `GoogleService-Info.plist` exists on disk but is not part of the Xcode project. Run the `grep` check from Step 2.
- **Android: No push notifications received**: Verify `google-services.json` is at `android/app/google-services.json`. Verify the Google services Gradle plugin is applied, see `references/firebase-setup.md`.
- **Android: White square notification icon**: The notification icon must be white pixels on a transparent background. Application icons with color will render as a white square or circle. Add a dedicated push notification icon.
- **Android, plugin version 9: `subscribeToTopic()` or `unsubscribeFromTopic()` does not return**: These calls now wait for the Firebase SDK. Without a network connection the call waits and the SDK tries again later. Do not let the start of the app wait for it. On a device without Google Play services the call never returns. `isAvailable()` resolves with `false` there. Check it before the app registers or subscribes. If `android/app/build.gradle` sets a version of `firebase-messaging`, it must be `26.0.2` or later, see `references/android-setup.md`.
- **Android, plugin version 9: a topic call fails and the API key of the app has API restrictions**: The FCM Registration API and the Firebase Installations API must be on the allowlist of the key. The user sets this for the API key in the Google Cloud console.
- **Web: `register()` or `getToken()` fails**: Ensure the VAPID key is correct. Ensure `firebase-messaging-sw.js` exists at the root of the domain or pass a `serviceWorkerRegistration`. Call `isAvailable()` (plugin version 9) or `isSupported()` (plugin version 8 and older) to check that the browser supports the required APIs. `register()` also rejects when the user has denied the notification permission.
- **Web: a method rejects with `UNIMPLEMENTED`**: Topic subscriptions, notification channels and the delivered notification methods do not exist on the Web. Guard the calls with `Capacitor.isNativePlatform()`.
- **Android or Web: `completeNotification()` rejects with `UNIMPLEMENTED`**: The method exists on iOS only. Guard the call with `Capacitor.getPlatform() === 'ios'`, as in `references/implementation.md`, section "Complete a Silent Push Notification (iOS Only)".
- **FCM token is `null`** (token flow): Ensure `requestPermissions()` was called and returned `granted` before calling `getToken()`. On iOS, verify the device is not a simulator (simulators cannot receive push notifications).
- **`notificationReceived` does not fire in the background**: This is the expected behavior. In the background the listener is only called for data push notifications on Android and for silent push notifications (messages with the `content-available` key) on iOS.
- **`checkPermissions()` returns `denied`**: The user has denied notification permissions. Guide them to re-enable via device settings (Settings > App > Notifications).
- **Android 13+: No permission prompt**: On Android 13 (API 33) and above, `requestPermissions()` must be called explicitly. Earlier Android versions grant notification permission by default.

## Related Skills

- **`capacitor-app-development`** — For general Capacitor development topics, troubleshooting, and best practices.
- **`capacitor-plugins`** — For general Capacitor plugin installation and configuration, including other Firebase plugins.
- **`capacitor-app-upgrades`**: Upgrade the app to Capacitor 9 to use the actively supported plugin version.
- **`capacitor-app-spm-migration`**: Move an iOS project from CocoaPods to Swift Package Manager. Plugin version 9 needs it.
- **`capawesome-cloud`**: Build and sign the iOS and Android app in the cloud after push notifications are set up.
- **`capawesome-mcp`** — Connect an MCP client to the hosted Capawesome MCP server for always-current documentation and Capawesome Cloud management.
- **`capacitor-mcp`**: Connect an MCP client to the hosted Capacitor MCP server for the current Capacitor documentation.
