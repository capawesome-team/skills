# App Store Connect Setup

Configure in-app purchase products and subscriptions in App Store Connect.

These steps need a signed-in person. Give them to the user one at a time and wait for confirmation. Apple only returns products for an account with active agreements and complete business information. A missing step usually shows up as an empty product list, not as an error.

## Step 1: Accept the Latest Developer Agreement

Sign in to [Apple Developer](https://developer.apple.com/account/) and accept the latest **Apple Developer Program License Agreement**. Apple updates it regularly, and each update needs a new acceptance.

## Step 2: Sign the Paid Apps Agreement

In [App Store Connect](https://appstoreconnect.apple.com), open **Business**. The Account Holder has to:

1. Sign the **Paid Apps Agreement**. Apple requires an active Paid Apps Agreement to offer in-app purchases.
2. Add the **banking** information.
3. Add the **tax** information.

If any of these are missing or inactive, in-app purchase products will not be available to users.

## Step 3: Create Products

Decide on the product IDs first. Use the same ID for equivalent products on both stores, for example `premium_monthly`, so the backend needs one mapping. A product ID cannot be changed or reused once it exists.

In App Store Connect, select the app and navigate to **Monetization** > **In-App Purchases** or **Subscriptions**.

### In-App Purchases (Consumables and Non-Consumables)

1. Click the **+** button to create a new in-app purchase.
2. Select the type:
   - **Consumable** — Single-use items (e.g., coins, tokens). Can be purchased multiple times.
   - **Non-Consumable** — Permanent unlocks (e.g., remove ads, premium features). Purchased once.
3. Fill in all required fields:
   - **Reference Name** — Internal name (not shown to users).
   - **Product ID** — Unique identifier (e.g., `coins_100`).
   - **Pricing** — Select a price tier or set a custom price.
   - **Localizations** — Add display name and description for each supported language.
   - **Review Screenshot** — A screenshot for the App Review team.
4. Ensure the product status reaches **Ready to Submit** or **Waiting for Review**.

### Subscriptions

1. Navigate to **Monetization** > **Subscriptions**.
2. Create a **Subscription Group** first (e.g., "Premium Plans"). A subscription group defines the plans a user can upgrade or downgrade between.
3. Within the group, click **+** to create a subscription.
4. Fill in all required fields:
   - **Reference Name** — Internal name.
   - **Product ID** — Unique identifier (e.g., `premium_monthly`).
   - **Subscription Duration** — Weekly, monthly, bimonthly, quarterly, semiannual, or annual.
   - **Pricing** — Set the price for each territory.
   - **Localizations** — Display name and description per language.
   - **Review Screenshot** — Required for review.
5. Optionally configure:
   - **Introductory Offers** — Free trials, pay-as-you-go, or pay-up-front offers for new subscribers.
   - **Promotional Offers** — Discounts for existing or lapsed subscribers (requires server-side signature).
   - **Offer Codes** — Redeemable codes for subscriptions.

On iOS every plan is its own product. An upgrade or downgrade inside one subscription group is handled by the App Store.

## Step 4: Set Up Server Notifications (Optional)

For subscription lifecycle events (renewals, cancellations, expirations, refunds, billing issues):

1. In App Store Connect, open the app's **App Information** page and find **App Store Server Notifications**.
2. Enter the **Production Server URL** and **Sandbox Server URL** pointing to the backend endpoint.
3. Select **Version 2**. Version 1 is deprecated.
4. The backend receives signed JWS notifications for events like `DID_RENEW`, `DID_FAIL_TO_RENEW`, `EXPIRED`, `REFUND`, etc. Apple lists all events under [notificationType](https://developer.apple.com/documentation/appstoreservernotifications/notificationtype).

To match a notification to a user, pass `appAccountToken` when purchasing. See `references/capawesome-purchases-implementation.md`.

## Important Notes

- Changes to product metadata can take up to an hour to reach the sandbox environment. A product that was just created or edited may not show up right away.
- Products must have all required fields completed to be testable in Sandbox.
- Product IDs are permanent — they cannot be modified or reused once created.
- For Sandbox testing, products do not need to be in "Approved" status — "Ready to Submit" is sufficient.
- If no products come back, check the agreements, the Business section and the product status, in that order.
