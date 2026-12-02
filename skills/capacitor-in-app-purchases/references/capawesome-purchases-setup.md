# Capawesome Purchases — Installation and Configuration

Package: `@capawesome-team/capacitor-purchases`. Documentation: https://capawesome.io/docs/sdks/capacitor/purchases/

## Prerequisites

| Requirement | Value |
| ----------- | ----- |
| Capacitor | 8 or later (plugin 0.4.x) |
| Android | `minSdkVersion` 24 or later |
| iOS | Deployment target 15.0 or later, Xcode 26.5 or later to build |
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
npm install @capawesome-team/capacitor-purchases
```

If the command fails:

- **`401 Unauthorized`, `403 Forbidden`, or the package is not found**: Use the table "Install errors" in `references/premium-sdk-setup.md` of the `capacitor-plugins` skill.
- **`ERESOLVE` peer dependency conflict with `@capacitor/core`**: The plugin needs `@capacitor/core` 8.0.0 or later and the app is on an older major version. Upgrade the app with the `capacitor-app-upgrades` skill first.

Do not run `npx cap sync` yet. Step 5 runs it once.

## Step 3: Configure Android

Skip if `android/` does not exist.

### Google Play Billing Library Version

The plugin uses version `8.2.0` of `com.android.billingclient:billing` by default. No change is needed for most projects.

Only if another dependency forces a different version, set the `googlePlayBillingVersion` variable in `android/variables.gradle`:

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

The plugin requires iOS 15.0 or later. Capacitor 8 projects already use 15.0. Verify it:

```bash
grep -n "IPHONEOS_DEPLOYMENT_TARGET" ios/App/App.xcodeproj/project.pbxproj
```

If any line shows a value below `15.0`, replace **all** occurrences in `ios/App/App.xcodeproj/project.pbxproj`:

```diff
-IPHONEOS_DEPLOYMENT_TARGET = 14.0;
+IPHONEOS_DEPLOYMENT_TARGET = 15.0;
```

If `ios/App/Podfile` exists, also update it:

```diff
-platform :ios, '14.0'
+platform :ios, '15.0'
```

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
