# Capawesome Purchases — Installation and Configuration

Package: `@capawesome-team/capacitor-purchases`. Documentation: https://capawesome.io/docs/sdks/capacitor/purchases.md

## Prerequisites

| Requirement | Value |
| ----------- | ----- |
| Capacitor | 9 (plugin 0.5) or 8 (plugin 0.4) |
| Android | `minSdkVersion` 26 or later (plugin 0.4: 24 or later) |
| iOS | Deployment target 16.0 or later (plugin 0.4: 15.0 or later), Xcode 26.5 or later to build |
| Access | A [Capawesome Cloud](https://capawesome.io/pricing/) plan with **Purchases** selected as a Premium SDK, and a license key |

The plugin has no configuration in `capacitor.config.ts`.

## Step 1: Set Up Access to the Premium SDK

The plugin is a Premium SDK. It is installed from the private registry `https://npm.registry.capawesome.io`. A license key of the organization can install only the Premium SDKs that the organization has selected.

This file holds no registry check of its own. Run the Premium SDK setup of the `capacitor-plugins` skill now. It is the step "Set Up Access to a Premium SDK" (Step 4) of its `SKILL.md`, and its file `references/premium-sdk-setup.md` describes it. Read that file and follow it to its end before any install. It checks the npm configuration, tells the user what to do in the Capawesome Cloud Console, and gives the user the two commands that configure npm. The user runs them in their own terminal, so the license key never reaches the chat.

Use these values in that setup:

- SDK name: **Purchases**
- Package: `@capawesome-team/capacitor-purchases`

If the `capacitor-plugins` skill is not available, tell the user to add it with `npx skills add capawesome-team/skills --skill capacitor-plugins`. Wait until it is there. Never ask for the license key and never run a command that contains it.

## Step 2: Install the Plugin

Run the install yourself once the Premium SDK setup reports that npm is configured. If `package.json` already lists `@capawesome-team/capacitor-purchases` under `dependencies`, skip the command.

```bash
npm install @capawesome-team/capacitor-purchases@0.5
```

This installs version 0.5, the version for Capacitor 9. In a Capacitor 8 project, use `@0.4`. Read the major version of `@capacitor/core` in `package.json` first. Do not use the `latest` tag and do not leave the version out.

If the command fails:

- **`401 Unauthorized`, `403 Forbidden`, or the package is not found**: Use the table "Install errors" in `references/premium-sdk-setup.md` of the `capacitor-plugins` skill.
- **`ERESOLVE` peer dependency conflict with `@capacitor/core`**: The plugin version does not fit the Capacitor version of the app. Version 0.5 needs `@capacitor/core` 9.0.0 or later. In a Capacitor 8 project, install `@0.4`. If the app is on Capacitor 7 or older, upgrade the app with the `capacitor-app-upgrades` skill first.

Do not run `npx cap sync` yet. Step 5 runs it once.

## Step 3: Configure Android

Skip if `android/` does not exist.

### Google Play Billing Library Version

Version 0.5 of the plugin uses version `9.1.0` of `com.android.billingclient:billing`. If another library of the app uses an older version of the Google Play Billing Library, Gradle picks version `9.1.0` for it as well. No change is needed for most projects.

Version 0.5 does not read the `googlePlayBillingVersion` variable. Only if the app needs a different version of the library, add a constraint to `android/app/build.gradle`:

```diff
 dependencies {
+    constraints {
+        implementation('com.android.billingclient:billing') {
+            version {
+                strictly '<version>'
+            }
+        }
+    }
 }
```

**Only with version 0.4 of the plugin:** the plugin uses version `8.2.0` by default. Only if another dependency forces a different version, set the `googlePlayBillingVersion` variable in `android/variables.gradle`:

```diff
 ext {
     // ...
+    googlePlayBillingVersion = '8.2.0'
 }
```

### Upload a Build That Contains the Plugin

Google Play only lets an app offer in-app products when an uploaded build declares the `com.android.vending.BILLING` permission. Build the app after this step and upload that build to a testing track before creating products. See `references/google-play-console-setup.md`.

## Step 4: Configure iOS

Skip if `ios/` does not exist.

### Check the Deployment Target

Version 0.5 of the plugin requires iOS 16.0 or later. Capacitor 9 projects already use 16.0. Verify it:

```bash
grep -n "IPHONEOS_DEPLOYMENT_TARGET" ios/App/App.xcodeproj/project.pbxproj
```

If any line shows a value below `16.0`, replace **all** occurrences in `ios/App/App.xcodeproj/project.pbxproj`:

```diff
-IPHONEOS_DEPLOYMENT_TARGET = 15.0;
+IPHONEOS_DEPLOYMENT_TARGET = 16.0;
```

If `ios/App/Podfile` exists, also update it:

```diff
-platform :ios, '15.0'
+platform :ios, '16.0'
```

**Only with version 0.4 of the plugin:** the plugin requires iOS 15.0 or later. Capacitor 8 projects already use 15.0. Apply the same check with `15.0` as the lowest allowed value.

### Enable the In-App Purchase Capability

The plugin documentation requires the **In-App Purchase** capability on the app target. The documentation describes only the way through Xcode, so hand this step to the user:

1. Run `npx cap open ios` to open the project in Xcode.
2. Tell the user to select the **App** target, open **Signing & Capabilities**, click **+ Capability** and add **In-App Purchase**.
3. Wait for the user to confirm.

The In-App Purchase capability needs no entitlements key. Do not create or edit an entitlements file for it. The key `com.apple.developer.in-app-payments` belongs to Apple Pay and has nothing to do with in-app purchases. Adding it with a made-up merchant ID breaks code signing.

## Step 5: Sync

```bash
npx cap sync
```

Continue with `references/capawesome-purchases-implementation.md`.
