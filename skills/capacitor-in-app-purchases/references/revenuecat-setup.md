# RevenueCat — Installation and Configuration

## Prerequisites

- A Capacitor app on a version that the plugin supports. Read the supported range from the package: `npm view @revenuecat/purchases-capacitor peerDependencies`. Compare it with the `@capacitor/core` version in `package.json`.
- A **RevenueCat** account. Sign up at [revenuecat.com](https://www.revenuecat.com/).
- A RevenueCat project with API keys configured for the target platforms.

## Step 1: Create a RevenueCat Project

If the user does not already have a RevenueCat project:

1. Sign in to the [RevenueCat Dashboard](https://app.revenuecat.com/).
2. Create a new project.
3. Add an **App Store** app (provide the App Store Connect shared secret or App Store Connect API key).
4. Add a **Google Play** app (provide the Google Play service account JSON credentials).
5. Note the **public API key** for each platform (found under **API Keys** in the project settings).

## Step 2: Configure Products in RevenueCat

In the RevenueCat Dashboard:

1. Navigate to **Products** and add the product IDs that were created in App Store Connect and Google Play Console.
2. Navigate to **Entitlements** and create entitlements (e.g., "premium") that map to one or more products.
3. Navigate to **Offerings** and create an offering (e.g., "default") containing packages that reference the products.

This mapping allows RevenueCat to manage which products grant which access levels.

## Step 3: Install the Plugin

```bash
npm install @revenuecat/purchases-capacitor
```

Do not run `npx cap sync` yet. Step 6 runs it once.

## Step 4: Configure iOS

Skip if `ios/` does not exist.

### Enable In-App Purchase Capability

The **In-App Purchase** capability must be enabled on the app target. This needs Xcode, so hand it to the user:

1. Run `npx cap open ios` to open the project in Xcode.
2. Tell the user to select the **App** target, open **Signing & Capabilities**, click **+ Capability** and add **In-App Purchase**.
3. Wait for the user to confirm.

The In-App Purchase capability needs no entitlements key. Do not create or edit an entitlements file for it.

## Step 5: Configure Android

No additional native configuration is required for Android. The plugin handles Google Play Billing setup internally.

## Step 6: Sync

```bash
npx cap sync
```
