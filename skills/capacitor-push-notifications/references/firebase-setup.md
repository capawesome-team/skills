# Firebase Project Setup for Push Notifications

Complete these steps for each platform that needs Firebase configuration.

The steps in the Firebase console and in the Apple Developer portal need a signed-in person. Give them to the user and wait for confirmation. The file edits are done by the agent.

## Android

### 1. Register the Android App

1. Go to the [Firebase console](https://console.firebase.google.com/).
2. Open the project and click the **Android** icon (or **Add app**).
3. Enter the app's package name (the `appId` from `capacitor.config.json` or `capacitor.config.ts`) in the **Android package name** field.
4. Click **Register app**.

### 2. Download the Configuration File

1. Click **Download google-services.json**.
2. Move the file to `android/app/google-services.json`.

### 3. Check the Google Services Gradle Plugin

The Android project that the Capacitor CLI generates already contains the Google services Gradle plugin. Check before adding anything:

```bash
grep -n "com.google.gms:google-services" android/build.gradle
grep -n "com.google.gms.google-services" android/app/build.gradle
```

If the **first** command prints nothing, add the plugin as a buildscript dependency in the **root-level** Gradle file `android/build.gradle`:

```diff
 buildscript {
     dependencies {
+        classpath 'com.google.gms:google-services:4.5.0'
     }
 }
```

Use the version of the Capacitor release: `4.5.0` for Capacitor 9, `4.4.4` for Capacitor 8, `4.4.2` for Capacitor 7, `4.4.0` for Capacitor 6. Read the Capacitor major version from `@capacitor/core` in `package.json`.

If the **second** command prints nothing, apply the plugin in the **app-level** Gradle file `android/app/build.gradle`:

```diff
 apply plugin: 'com.android.application'
+apply plugin: 'com.google.gms.google-services'
```

If a command prints a match, change nothing in that file. Never add the plugin a second time.

## iOS

### 1. Register the iOS App

1. Go to the [Firebase console](https://console.firebase.google.com/).
2. Open the project and click the **iOS+** icon (or **Add app**).
3. Enter the app's bundle ID (the `appId` from `capacitor.config.json` or `capacitor.config.ts`) in the **bundle ID** field.
4. Click **Register app**.

### 2. Download the Configuration File

1. Click **Download GoogleService-Info.plist**.
2. Move the file to `ios/App/App/GoogleService-Info.plist`.

### 3. Add the Configuration File to the Xcode Project

The file on disk is not enough. It must be part of the Xcode project. Check it:

```bash
grep -c "GoogleService-Info.plist" ios/App/App.xcodeproj/project.pbxproj
```

If the command prints `0`, hand this step to the user:

1. Run `npx cap open ios` to open the project in Xcode.
2. Tell the user to drag `ios/App/App/GoogleService-Info.plist` into the folder `App/App` of the Xcode file explorer.
3. Tell the user to add the file to all targets when Xcode asks.
4. Run the `grep` command again. It must print a number above `0`.

### 4. Register the App ID

The App ID of the app must have the **Push Notifications** capability:

1. Go to the [Identifiers page](https://developer.apple.com/account/resources/identifiers/list) of the Apple Developer portal.
2. Open the App ID of the app, or add a new one with the `appId` from the Capacitor configuration as the bundle ID.
3. Select the **Push Notifications** capability and save.

### 5. Create an APNs Key

Apple Push Notification service (APNs) keys are required for iOS push notifications.

1. Go to [Apple Developer — Keys](https://developer.apple.com/account/resources/authkeys/list).
2. Click the **+** button to create a new key.
3. Enter a key name (e.g., "Push Notifications Key").
4. Check **Apple Push Notifications service (APNs)**.
5. Click **Continue**, then **Register**.
6. **Download the `.p8` key file** and note the **Key ID**. The Key ID is usually also part of the file name.
7. Note your **Team ID** from the [membership details](https://developer.apple.com/account#membership-details).

The `.p8` file is a secret. Never copy it into the project folder and never commit it.

### 6. Upload the APNs Key to Firebase

1. In the [Firebase console](https://console.firebase.google.com/), go to **Project settings** > **Cloud Messaging** tab.
2. Under **Apple app configuration**, click **Upload** next to **APNs Authentication Key**.
3. Upload the `.p8` file downloaded in the previous step.
4. Enter the **Key ID** and **Team ID**.
5. Click **Upload**.

## Web

### 1. Register the Web App

1. Go to the [Firebase console](https://console.firebase.google.com/).
2. Open the project and click the **Web** icon (or **Add app**).
3. Enter an **App nickname**.
4. Click **Register app**.
5. Copy the Firebase configuration object for use in the app.

### 2. Generate a VAPID Key

1. In the Firebase console, go to **Project settings** > **Cloud Messaging** tab.
2. Under **Web configuration**, click **Generate key pair**.
3. Copy the generated VAPID key for use in the app.
