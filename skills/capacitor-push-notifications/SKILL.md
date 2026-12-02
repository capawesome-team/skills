---
name: capacitor-push-notifications
description: "Guides the agent through setting up and using push notifications in Capacitor apps using Firebase Cloud Messaging via the @capacitor-firebase/messaging plugin. Covers Firebase project setup, plugin installation for Capacitor 6, 7 and 8, platform-specific configuration (Android, iOS with CocoaPods or Swift Package Manager, Web), APNs key setup, the Push Notifications and Background Modes capabilities, requesting permissions, retrieving FCM tokens, listening for notifications, topic subscriptions, notification channels, and testing. Do not use for local notifications, non-Firebase push providers, migrating Capacitor apps or plugins, or non-Capacitor mobile frameworks."
license: MIT
compatibility: "Requires Node.js, npm, and a Firebase project. Xcode on macOS and a paid Apple Developer Program membership are required for iOS; Android Studio for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-push-notifications
---

# Capacitor Push Notifications

Set up and use push notifications in Capacitor apps using Firebase Cloud Messaging (FCM) via the `@capacitor-firebase/messaging` plugin.

## Prerequisites

1. A **Capacitor 6, 7, or 8** app. Capacitor 9 is not covered by this skill yet. The plugin major version must match the Capacitor major version:

   | Capacitor | Plugin version | `firebase` (Web SDK) | Status |
   | --------- | -------------- | -------------------- | ------ |
   | 8 | 8.x | `^12.6.0` | Active support |
   | 7 | 7.x | `^11.2.0` | Deprecated |
   | 6 | 6.x | `^10.9.0 \|\| ^11.0.0` | Deprecated |

2. Node.js and npm installed.
3. A **Firebase project**. Create one at [Firebase console](https://console.firebase.google.com/) if needed.
4. For **iOS**: A paid [Apple Developer Program](https://developer.apple.com/programs/) membership and Xcode installed. Plugin version 8 needs an iOS deployment target of 15.0 or later.
5. For **Android**: Android Studio installed. Plugin version 8 needs `minSdkVersion` 24 or later.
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

- **[Capawesome MCP server](https://capawesome.io/docs/ai/mcp/capawesome/)** — the Capawesome plugins, the Capawesome CLI, and Capawesome Cloud.
- **[Capacitor MCP server](https://capawesome.io/docs/ai/mcp/capacitor/)** (unofficial) — Capacitor itself: the CLI, the `capacitor.config` file, the native Android and iOS projects, and the official plugin APIs.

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
3. **Capacitor version**: Read the `@capacitor/core` and `@capacitor/cli` versions from `package.json`. Record the major version of `@capacitor/core` and the full version of `@capacitor/cli`.
4. **iOS package manager** (only if `ios/` exists): If `ios/App/CapApp-SPM/Package.swift` exists, the project uses Swift Package Manager. If `ios/App/Podfile` exists, it uses CocoaPods.
5. **Conflicting plugins**: Check if `@capacitor/push-notifications` is in `package.json`. If found, warn the user it must be removed before proceeding:
   ```bash
   npm uninstall @capacitor/push-notifications
   ```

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
# Capacitor 8
npm install @capacitor-firebase/messaging@8 firebase@^12.6.0

# Capacitor 7
npm install @capacitor-firebase/messaging@7 firebase@^11.2.0

# Capacitor 6
npm install @capacitor-firebase/messaging@6 firebase@^11.0.0
```

Run only the line for the detected version. The `firebase` package is the Firebase JavaScript SDK. The plugin uses it on the Web platform only.

Do not run `npx cap sync` yet. Step 10 runs it once after all changes.

### Step 4: Configure Android

Skip if `android/` does not exist.

Read `references/android-setup.md` and apply the Android-specific configuration.

### Step 5: Configure iOS

Skip if `ios/` does not exist.

Read `references/ios-setup.md` and apply the iOS-specific configuration. This includes the Swift Package Manager option, the `AppDelegate.swift` methods, and the Push Notifications and Background Modes capabilities.

### Step 6: Configure Web (if applicable)

If the project targets the web (detected via build tool config or user confirmation):

Read `references/web-setup.md` and apply the Web-specific configuration.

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
2. Retrieving the FCM token
3. Listening for incoming notifications
4. Handling notification taps

### Step 9: Configure Optional Features

Ask the user which optional features to enable:

1. **Topic subscriptions** — Subscribe/unsubscribe to FCM topics (Android/iOS only).
2. **Notification channels** — Create custom Android notification channels (Android SDK 26+ only).
3. **Token refresh listener**: Listen for FCM token changes (Android/iOS only).
4. **APNs token listener**: Receive the native APNs token (iOS only, plugin 8.2.0 or later).
5. **Delivered notifications**: List and remove the notifications on the notifications screen (Android/iOS only).

For each selected feature, read `references/implementation.md` and apply the relevant code.

### Step 10: Sync and Test

1. Sync the project:
   ```bash
   npx cap sync
   ```

2. Read `references/testing.md` and guide the user through sending a test notification via the Firebase Console.

## Error Handling

- **`@capacitor/push-notifications` conflict**: The `@capacitor-firebase/messaging` plugin cannot coexist with `@capacitor/push-notifications`. Uninstall the conflicting plugin: `npm uninstall @capacitor/push-notifications && npx cap sync`.
- **`npm install` fails with a peer dependency conflict**: The plugin major version does not match the Capacitor major version, or the `firebase` version is outside the supported range. Use the line for the detected Capacitor version in Step 3.
- **iOS with Swift Package Manager: package identity collision while resolving packages**: Add the `packageOptions` entry with `symlink: true` from `references/ios-setup.md`. It needs Capacitor CLI 8.4.0 or later.
- **iOS: No push notifications received**: Verify the APNs key is uploaded to the Firebase console. Verify `aps-environment` is in the entitlements file of the app and `remote-notification` is in `ios/App/App/Info.plist`, with the checks in `references/ios-setup.md`. Verify `ios/App/App/AppDelegate.swift` contains the three methods from `references/ios-setup.md`.
- **iOS: `didRegisterForRemoteNotificationsWithDeviceToken` not called**: Ensure the Push Notifications capability is enabled. Check that the app's bundle ID matches the one registered in Firebase and in the Apple Developer portal.
- **iOS: Firebase is not configured at startup**: `GoogleService-Info.plist` exists on disk but is not part of the Xcode project. Run the `grep` check from Step 2.
- **Android: No push notifications received**: Verify `google-services.json` is at `android/app/google-services.json`. Verify the Google services Gradle plugin is applied, see `references/firebase-setup.md`.
- **Android: White square notification icon**: The notification icon must be white pixels on a transparent background. Application icons with color will render as a white square or circle. Add a dedicated push notification icon.
- **Web: `getToken()` fails**: Ensure the VAPID key is correct. Ensure `firebase-messaging-sw.js` exists at the root of the domain or pass a `serviceWorkerRegistration`. Call `isSupported()` to check that the browser supports the required APIs.
- **Web: a method rejects with `UNIMPLEMENTED`**: Topic subscriptions, notification channels and the delivered notification methods do not exist on the Web. Guard the calls with `Capacitor.isNativePlatform()`.
- **FCM token is `null`**: Ensure `requestPermissions()` was called and returned `granted` before calling `getToken()`. On iOS, verify the device is not a simulator (simulators cannot receive push notifications).
- **`notificationReceived` does not fire in the background**: This is the expected behavior. In the background the listener is only called for data push notifications on Android and for silent push notifications (messages with the `content-available` key) on iOS.
- **`checkPermissions()` returns `denied`**: The user has denied notification permissions. Guide them to re-enable via device settings (Settings > App > Notifications).
- **Android 13+: No permission prompt**: On Android 13 (API 33) and above, `requestPermissions()` must be called explicitly. Earlier Android versions grant notification permission by default.

## Related Skills

- **`capacitor-app-development`** — For general Capacitor development topics, troubleshooting, and best practices.
- **`capacitor-plugins`** — For general Capacitor plugin installation and configuration, including other Firebase plugins.
- **`capacitor-app-upgrades`**: Upgrade the app to Capacitor 8 to use the actively supported plugin version.
- **`capawesome-cloud`**: Build and sign the iOS and Android app in the cloud after push notifications are set up.
- **`capawesome-mcp`** — Connect an MCP client to the hosted Capawesome MCP server for always-current documentation and Capawesome Cloud management.
- **`capacitor-mcp`**: Connect an MCP client to the hosted Capacitor MCP server for the current Capacitor documentation.
