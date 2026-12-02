# Google Play Console Setup

Configure in-app purchase products and subscriptions in Google Play Console.

These steps need a signed-in person. Give them to the user one at a time and wait for confirmation.

## Prerequisites

- The app must be created in Google Play Console.
- A signed build that contains the purchases plugin must be uploaded to a track. The internal testing track is enough. Google Play only lets an app offer in-app products when the uploaded build declares the `com.android.vending.BILLING` permission.
- The app content declarations and the store listing must be complete.

## Step 1: Upload a Signed Build

Install the purchases plugin first (Step 5 of the skill), then build a signed Android App Bundle and upload it to the internal testing track. To build and sign in the cloud, use the `capawesome-cloud` skill.

## Step 2: Complete App Configuration

In [Google Play Console](https://play.google.com/console), select the app and ensure:

1. **App content** declarations are complete (privacy policy, ads declaration, content rating, target audience, etc.).
2. **Store listing** has all required fields filled.

## Step 3: Create One-Time Products

Decide on the product IDs first. Use the same ID for equivalent products on both stores, for example `coins_100`, so the backend needs one mapping. A product ID cannot be changed or reused once it exists.

Navigate to **Monetize with Play** > **Products** and create a one-time product.

1. Fill in all required fields:
   - **Product ID** — Unique identifier (e.g., `coins_100`).
   - **Name** — Display name shown to users.
   - **Description** — Product description shown to users.
   - **Default price** — Set the price. Google auto-converts to other currencies based on the default.
   - **Tax and compliance settings** — Configure as required for the product type.
2. Save and **activate** the product. The product must be active to be purchasable.

Google Play does not distinguish between consumable and non-consumable at the product level. Both are one-time products. The code decides when it finishes the transaction:

- **Consumable**: `finishTransaction({ transactionId, isConsumable: true })` consumes the purchase, so it can be bought again.
- **Non-consumable**: `finishTransaction({ transactionId })` acknowledges the purchase, and it stays owned.

See `references/capawesome-purchases-implementation.md`.

## Step 4: Create Subscriptions

Navigate to **Monetize with Play** > **Products** and create a subscription.

1. Fill in all required fields:
   - **Product ID** — Unique identifier (e.g., `premium`).
   - **Name** — Display name.
   - **Description** — Subscription description.
2. Add one or more **Base plans**:
   - **Plan ID** — Unique identifier for this base plan (e.g., `monthly`, `annual`).
   - **Billing period** — Weekly, monthly, 3 months, 6 months, or annually.
   - **Price** — Set the price per territory.
   - **Renewal type** — Auto-renewing or prepaid.
3. Optionally add **Offers** within a base plan:
   - **Free trial** — A period before billing starts.
   - **Introductory price** — A discounted price for new subscribers.
   - **Developer-determined offer** — Custom offers targeting specific user segments.
4. **Activate** each base plan. The subscription and its base plans must be active.

The base plan ID and the offer ID are passed to the purchase as `basePlanId` and `offerId`.

## Step 5: Set Up Real-Time Developer Notifications (Optional)

For subscription lifecycle events (renewals, cancellations, billing issues):

1. Navigate to **Monetization setup**.
2. Connect a Google Cloud Pub/Sub topic under **Real-time developer notifications**. See [Configure Real-time developer notifications](https://developer.android.com/google/play/billing/getting-ready#configure-rtdn).
3. Set up a Google Cloud Pub/Sub subscription so the backend receives the notifications.
4. The backend receives notifications for events like `SUBSCRIPTION_RENEWED`, `SUBSCRIPTION_CANCELED`, `SUBSCRIPTION_EXPIRED`, `SUBSCRIPTION_PAUSED`, etc. Google lists all events in the [notification reference](https://developer.android.com/google/play/billing/rtdn-reference#sub).

For server-side validation, invite a service account under **Users and permissions** and grant it the **View financial data, orders, and cancellation survey responses** and **Manage orders and subscriptions** permissions.

## Important Notes

- Products, subscriptions and base plans must be active to appear in the billing API.
- The app must be installed from Google Play (not sideloaded) for purchases to work, even in testing.
- Google Play refunds a purchase that is not acknowledged within three days. `finishTransaction(...)` acknowledges it.
- Product IDs are permanent and cannot be reused after deletion.
- Changes to product pricing may take several hours to propagate.
- For testing, add tester email addresses under **Settings** > **License testing**. See `references/testing.md`.
