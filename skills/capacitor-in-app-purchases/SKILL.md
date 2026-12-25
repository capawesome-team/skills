---
name: capacitor-in-app-purchases
description: "Guides the agent through setting up in-app purchases in Capacitor apps. Covers App Store Connect and Google Play Console product configuration, plugin selection (Capawesome Purchases, a Premium SDK of Capawesome Cloud, vs. RevenueCat), plugin installation and platform setup, purchase flows for subscriptions, consumables and non-consumables, finishing and consuming transactions, pending purchases, subscription upgrades and downgrades, purchase error codes, server-side validation, restore purchases, and testing with sandbox and StoreKit environments. Do not use for non-Capacitor mobile frameworks, Stripe payment processing, or physical goods checkout."
license: MIT
compatibility: "Requires Node.js and npm. Xcode on macOS and a paid Apple Developer Program membership are required for iOS; Android Studio and a Google Play Developer account for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-in-app-purchases
---

# Capacitor In-App Purchases

Set up in-app purchases and subscriptions in Capacitor apps, covering store configuration, plugin integration, purchase flows, server-side validation, and testing.

## Prerequisites

1. A Capacitor app. **Capawesome Purchases** (`@capawesome-team/capacitor-purchases`) requires **Capacitor 8** or later. Version 0.5 of the plugin is for **Capacitor 9**. Version 0.4 is for **Capacitor 8**. For **RevenueCat**, read the supported Capacitor version from the package itself: `npm view @revenuecat/purchases-capacitor peerDependencies`.
2. Node.js and npm installed.
3. For **iOS**: A paid [Apple Developer Program](https://developer.apple.com/programs/) membership, Xcode installed, and an app created in [App Store Connect](https://appstoreconnect.apple.com). Capawesome Purchases needs **Xcode 26.5 or later** to build. A Capacitor 9 app needs Xcode 27.0 or later. Version 0.5 of the plugin needs **iOS 16.0 or later** on the device, version 0.4 needs **iOS 15.0 or later**.
4. For **Android**: A [Google Play Developer](https://play.google.com/console) account, Android Studio installed, and an app created in Google Play Console.
5. For **Capawesome Purchases**: A [Capawesome Cloud](https://capawesome.io/pricing/) plan. The plugin is a Premium SDK. See Step 4.

## Agent Behavior

- **Guide step-by-step.** Walk the user through the process one step at a time. Never present multiple unrelated questions at once.
- **Auto-detect before asking.** Check the project for platforms (`android/`, `ios/`), `package.json` dependencies, and Capacitor version. Only ask the user when something cannot be detected.
- **One decision at a time.** When a step requires user input, ask that single question, wait for the answer, then continue.
- **Present clear options.** Provide concrete choices (e.g., "Which purchases plugin do you want to use? (1) Capawesome Purchases (2) RevenueCat") instead of open-ended questions.
- **Hand store work to the user.** App Store Connect, Google Play Console, and the Capawesome Cloud Console need a signed-in person. Give the user the exact steps from the reference file and wait for confirmation.
- **Never handle a license key.** Do not ask for it in the chat, and never run a command that contains it or echoes the registry token. Use the Premium SDK setup that `references/capawesome-purchases-setup.md` points to. In it the user runs the two `npm config set` commands in their own terminal.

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
2. **Capacitor version**: Read `@capacitor/core` version from `package.json`. If the major version is below 8, Capawesome Purchases cannot be installed. Offer the `capacitor-app-upgrades` skill or RevenueCat. The major version also decides the version of Capawesome Purchases in Step 5: 0.5 for Capacitor 9, 0.4 for Capacitor 8.
3. **Existing purchases plugins**: Check if `@capawesome-team/capacitor-purchases`, `@revenuecat/purchases-capacitor`, or any other in-app purchase plugin is already in `package.json`. If found, inform the user and ask whether to continue with the existing plugin or switch.
4. **Xcode version** (only if `ios/` exists): Run `xcodebuild -version`. Capawesome Purchases needs Xcode 26.5 or later.

### Step 2: Configure Products in App Store Connect (iOS)

Skip if `ios/` does not exist.

Read `references/app-store-connect-setup.md` and guide the user through creating in-app purchase products and subscriptions in App Store Connect. This covers:

- Accepting the latest developer agreement
- Signing the Paid Apps Agreement and adding banking and tax information
- Creating in-app purchase products (consumables, non-consumables, subscriptions)
- Subscription group setup
- App Store Server Notifications

### Step 3: Configure Products in Google Play Console (Android)

Skip if `android/` does not exist.

Read `references/google-play-console-setup.md` and guide the user through creating in-app purchase products in Google Play Console. This covers:

- Uploading a signed build to a testing track
- Completing the app content declarations and the store listing
- Creating one-time products and subscriptions with base plans and offers
- Activating products
- Real-time Developer Notifications

### Step 4: Choose a Purchases Plugin

Ask the user which plugin to use:

1. **Capawesome Purchases** (`@capawesome-team/capacitor-purchases`): Uses StoreKit 2 and the Google Play Billing Library directly, with no third-party service in between. It is a **Premium SDK** and needs a [Capawesome Cloud](https://capawesome.io/pricing/) plan: the Standard plan includes one Premium SDK of the customer's choice, the Advanced plan includes all of them. The organization must select the SDK on the Billing page before a license key can install it. Server-side validation is the developer's responsibility.
2. **RevenueCat** (`@revenuecat/purchases-capacitor`) — Full backend service with server-side receipt validation, entitlement management, analytics, and integrations. Requires a RevenueCat account.

**Default recommendation**: Capawesome Purchases for apps that already have a backend for validation or want to avoid third-party dependencies. RevenueCat for apps that want managed receipt validation and subscription analytics out of the box.

### Step 5: Install and Configure the Plugin

Based on the user's choice in Step 4:

- **Capawesome Purchases**: Read `references/capawesome-purchases-setup.md` and follow the installation and platform configuration steps.
- **RevenueCat**: Read `references/revenuecat-setup.md` and follow the installation and platform configuration steps.

### Step 6: Implement Purchase Flows

Based on the user's plugin choice:

- **Capawesome Purchases**: Read `references/capawesome-purchases-implementation.md` and add the purchase code to the project.
- **RevenueCat**: Read `references/revenuecat-implementation.md` and add the purchase code to the project.

Adapt imports and code structure to match the user's framework (Angular, React, Vue, etc.).

The implementation covers:

1. Fetching product details
2. Purchasing a product
3. Finishing transactions (Capawesome) or checking entitlements (RevenueCat)
4. Restoring purchases
5. Handling unfinished and pending transactions on app start and on resume
6. Server-side validation strategy

With Capawesome Purchases, three rules decide whether purchases work in production. Apply all of them:

- Call `finishTransaction(...)` after the content is delivered. Google Play refunds a purchase that is not acknowledged within three days.
- On Android, pass `isConsumable: true` to `finishTransaction(...)` for consumables only. Since plugin version 0.4.0 a purchase is acknowledged by default and not consumed, so a consumable without this option cannot be bought again.
- Call `getUnfinishedTransactions()` on every app start and every time the app returns to the foreground.

### Step 7: Configure Optional Features

Ask the user which optional features to enable:

1. **Subscription upgrades and downgrades**: Replace an owned subscription with `oldProductId` and `replacementMode` (Capawesome Purchases, Android). On iOS the App Store handles this inside a subscription group.
2. **Introductory offer eligibility**: Check if a user qualifies for introductory pricing with `isIntroOfferAvailableForProduct(...)`. Only the Capawesome reference of this skill covers it.
3. **Account linking**: Tie a purchase to a user account with `appAccountToken` (iOS) and `obfuscatedAccountId` (Android), so that server notifications can be matched to a user.
4. **Server notifications**: Set up App Store Server Notifications and Google Play Real-time Developer Notifications for subscription lifecycle events. The store setup reference files hold the steps.

For each selected feature, read the corresponding implementation reference file and apply the relevant code.

### Step 8: Test Purchases

Read `references/testing.md` and guide the user through testing in-app purchases on both platforms. This covers:

- iOS Sandbox testing with test accounts
- iOS StoreKit Testing in Xcode
- Android testing with Google Play Console internal track and license testing accounts
- Common testing pitfalls and debugging tips

### Step 9: Sync and Verify

Sync once after all native and configuration changes:

```bash
npx cap sync
```

List the available devices, then build and run on one device per platform. Without `--target` the Capacitor CLI asks for a device in the terminal:

```bash
npx cap run android --list
npx cap run android --target <DEVICE_ID>
npx cap run ios --list
npx cap run ios --target <DEVICE_ID>
```

A real purchase on Android needs a build installed from Google Play, see `references/testing.md`.

## Error Handling

Capawesome Purchases rejects with an error that carries a `code`. Compare the `code`, never the message:

| `code` | Platform | Meaning and fix |
| ------ | -------- | --------------- |
| `USER_CANCELED` | Android, iOS | The user closed the payment sheet. Not an error. Do nothing. |
| `PENDING` | Android, iOS | The purchase needs a further step from the user. Do not deliver content. The transaction appears in `getUnfinishedTransactions()` once the purchase completes. |
| `PRODUCT_ALREADY_OWNED` | Android | The user owns the product. For a consumable, the earlier purchase was never consumed. Process it from `getUnfinishedTransactions()` and finish it with `isConsumable: true`. |
| `PRODUCT_UNAVAILABLE` | Android | The product cannot be bought. Check that the product and its base plans are active and available in the tester's country. |
| `VERIFICATION_FAILED` | iOS | The App Store could not verify the transaction. Do not deliver content. |
| `UNAVAILABLE` | Android, iOS | In-app purchases are not available on this device. Call `isAvailable()` first and hide the paywall. |
| `INVALID_PLAN_TYPE` | iOS | The `planType` value is not a supported billing plan type. Use `MONTHLY` or `UP_FRONT`. |

Other common problems:

- **No products are returned on iOS**: `getProductsByIds(...)` leaves unknown products out and does not throw. Check the agreements, the Business section, and the product status in App Store Connect, in that order. Changes to product metadata can take up to an hour to reach the sandbox.
- **No products are returned on Android**: Verify the product and its base plans are active, the installed version code exists on a testing track, and the app was installed from Google Play.
- **Purchase fails on Android with a sideloaded build**: The app must be installed from Google Play. Upload the app to the internal testing track, add test accounts under License testing, and install from Google Play.
- **Purchases disappear after a few days on Android**: The transactions were never finished, so Google Play refunded them. Call `finishTransaction(...)` after every purchase.
- **A consumable cannot be bought a second time on Android**: `finishTransaction(...)` was called without `isConsumable: true`. Call `finishTransaction({ transactionId, isConsumable: true })` for the still owned purchase.
- **iOS sandbox purchase loops or fails**: Ensure the device is signed into a Sandbox test account (Settings > App Store > Sandbox Account). Do not use a production Apple ID for testing.
- **Server-side validation fails**: On iOS, send `transaction.verificationResult` (a JWS) to the backend. On Android, send `transaction.token` and look it up with the Google Play Developer API. A sandbox transaction fails a verifier that is set to the production environment.
- **Restore purchases shows nothing**: On iOS, `syncTransactions()` displays a system authentication dialog — it must be called in response to an explicit user action (e.g., a "Restore Purchases" button tap). On Android, it runs silently.
- **`npm install` fails with `401 Unauthorized` or `403 Forbidden`**: The Capawesome npm registry rejected the request. Use the table "Install errors" in `references/premium-sdk-setup.md` of the `capacitor-plugins` skill.
- **iOS build fails after installing Capawesome Purchases**: Run `xcodebuild -version`. The plugin needs Xcode 26.5 or later.
- **Plugin not found at runtime**: Ensure `npx cap sync` was run after installation.
- **Capacitor version mismatch**: Version 0.5 of Capawesome Purchases requires Capacitor 9. Version 0.4 requires Capacitor 8. Check the `@capacitor/core` version in `package.json` and install the plugin version that fits it. See `references/capawesome-purchases-setup.md`.

## Related Skills

- **`capacitor-plugins`**: For general Capacitor plugin installation and configuration. Its step "Set Up Access to a Premium SDK" (Step 4 of its `SKILL.md`, described in its `references/premium-sdk-setup.md`) holds the full setup of the Capawesome npm registry for Premium SDKs.
- **`capawesome-cloud`**: For Capawesome Cloud plans, native builds, and app store publishing after in-app purchases are configured.
- **`capacitor-app-upgrades`**: Upgrade an app on Capacitor 7 or older before installing Capawesome Purchases.
- **`capawesome-mcp`** — Connect an MCP client to the hosted Capawesome MCP server for always-current documentation and Capawesome Cloud management.
- **`capacitor-mcp`**: Connect an MCP client to the hosted Capacitor MCP server for the current Capacitor documentation.
