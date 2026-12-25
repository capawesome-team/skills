# Capawesome Purchases — Implementation

API reference: https://capawesome.io/docs/sdks/capacitor/purchases.md

The plugin supports Android and iOS. Version 0.5 of the plugin needs iOS 16.0 or later, version 0.4 needs iOS 15.0 or later. In an app that also runs in the browser, guard the calls with `Capacitor.isNativePlatform()`.

## API Overview

| Method | Purpose |
| ------ | ------- |
| `isAvailable()` | Check if in-app purchases are supported on the device. |
| `getProductById({ productId })` | Load one product. |
| `getProductsByIds({ productIds })` | Load several products in one call. |
| `purchaseProduct({ productId, ... })` | Open the native payment sheet and buy a product. |
| `finishTransaction({ transactionId, isConsumable })` | Tell the store that the content was delivered. |
| `getUnfinishedTransactions()` | Transactions that are not finished yet. |
| `getCurrentTransactions()` | Active subscriptions and non-consumed one-time purchases. |
| `syncTransactions()` | Sync with the store to restore purchases. |
| `isIntroOfferAvailableForProduct({ productId })` | Check if an introductory offer is available. |
| `getAllTransactions()` | All transactions of the user. iOS only. |

## Core Implementation

### Check Device Availability

Before making any purchase calls, verify the device supports in-app purchases:

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const checkAvailability = async (): Promise<boolean> => {
  const { isAvailable } = await Purchases.isAvailable();
  return isAvailable;
};
```

### Fetch Product Details

Load the products when the paywall opens. Show the localized name and price that the store returns. Never hardcode prices.

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

// Single product
const getProduct = async (productId: string) => {
  const { product } = await Purchases.getProductById({ productId });
  console.log('Name:', product.displayName);
  console.log('Price:', product.displayPrice);
  console.log('Type:', product.type);
  return product;
};

// Multiple products
const getProducts = async (productIds: string[]) => {
  const { products } = await Purchases.getProductsByIds({ productIds });
  return products;
};
```

Facts about the result:

- `getProductsByIds(...)` leaves out products that the store does not know. It does not throw. A shorter array than requested points to a store setup problem.
- `product.type` is one of `'CONSUMABLE'`, `'NON_CONSUMABLE'`, `'AUTO_RENEWABLE_SUBSCRIPTION'`, `'NON_RENEWABLE_SUBSCRIPTION'`. The values `'NON_CONSUMABLE'` and `'NON_RENEWABLE_SUBSCRIPTION'` are returned on iOS only. Google Play cannot tell consumables from non-consumables, so a one-time product on Android is always `'CONSUMABLE'`.
- Other fields: `id`, `description`, `price` (number), `currencyCode`, and for subscriptions `subscriptionOffers`. `subscriptionGroupId` and `pricingTerms` are iOS only.
- On Android, both methods accept `productCategory` (`ProductCategory.InApp` or `ProductCategory.Subscription`) to query one category only. Without it the plugin queries both.

### Read Subscription Offers

Each subscription lists its offers in `product.subscriptionOffers`. On Android there is one entry per base plan and offer combination, and it carries the `basePlanId` and `offerId` needed for the purchase. On iOS there is exactly one entry, because every plan is its own product.

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const getSubscriptionOffers = async (productId: string) => {
  const { product } = await Purchases.getProductById({ productId });
  for (const offer of product.subscriptionOffers ?? []) {
    console.log('Base plan:', offer.basePlanId); // Android only
    console.log('Offer:', offer.offerId); // Android only, not present for the base plan itself
    console.log('Recurring price:', offer.displayPrice);
    console.log('Phases:', offer.phases);
  }
};
```

The last entry of `offer.phases` is always the recurring phase. Every phase before it is an introductory phase. A free trial has a `price` of `0`.

### Purchase a Product

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const purchaseProduct = async (productId: string) => {
  const { transaction } = await Purchases.purchaseProduct({ productId });
  // Deliver the purchased content or enable the service here
  // ...
  // Finish the transaction after delivering the content
  await Purchases.finishTransaction({ transactionId: transaction.id });
};
```

Options of `purchaseProduct(...)`:

| Option | Platform | Purpose |
| ------ | -------- | ------- |
| `productId` | Android, iOS | The product ID from Google Play Console or App Store Connect. Required. |
| `basePlanId` | Android | The base plan of the subscription to buy. |
| `offerId` | Android | The offer of the subscription to buy. |
| `oldProductId` | Android | The owned subscription that this purchase replaces. See "Replace a Subscription". |
| `replacementMode` | Android | How the old subscription is replaced. Ignored without `oldProductId`. |
| `obfuscatedAccountId` | Android | A one-way hash of the user's account ID, at most 64 characters. Google Play returns it with the purchase. |
| `obfuscatedProfileId` | Android | A one-way hash of the user's profile ID, at most 64 characters. |
| `appAccountToken` | iOS | A UUID that ties the purchase to an account. Apple returns it in the App Store Server API and in App Store Server Notifications. |
| `planType` | iOS 26.4+ | The billing plan of a subscription with a 12-month commitment: `BillingPlanType.Monthly` or `BillingPlanType.UpFront`. |

Buy an Android subscription with a base plan and link the purchase to a user on both platforms:

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const purchaseSubscription = async (userUuid: string, userIdHash: string) => {
  const { transaction } = await Purchases.purchaseProduct({
    productId: 'premium_monthly',
    basePlanId: 'monthly',
    appAccountToken: userUuid,
    obfuscatedAccountId: userIdHash,
  });
  // Enable the service here, then finish the transaction
  await Purchases.finishTransaction({ transactionId: transaction.id });
};
```

Never pass a raw user ID. Use a UUID per account on iOS and a one-way hash on Android.

### Finish a Transaction

Always call `finishTransaction(...)` after delivering the purchased content. It tells the store that the app delivered.

```typescript
// Subscription or non-consumable
await Purchases.finishTransaction({ transactionId: transaction.id });

// Consumable
await Purchases.finishTransaction({ transactionId: transaction.id, isConsumable: true });
```

Rules:

- On Android, `finishTransaction(...)` acknowledges the purchase. Google Play refunds a purchase that is not acknowledged within three days.
- On Android, `isConsumable: true` consumes the purchase instead, so the product can be bought again. Set it for consumable one-time products only. Never set it for subscriptions or non-consumables.
- A consumable that was already acknowledged can still be consumed later with `finishTransaction({ transactionId, isConsumable: true })`.
- On iOS, `isConsumable` has no effect. The App Store knows the product type.
- On Android, `transactionId` also accepts the purchase token (`transaction.token`).

This behavior exists since plugin version 0.4.0. Before that, `finishTransaction(...)` consumed every one-time purchase on Android.

### Handle Purchase Errors

`purchaseProduct(...)` rejects with an error that carries a `code`:

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const purchaseWithErrorHandling = async (productId: string) => {
  try {
    const { transaction } = await Purchases.purchaseProduct({ productId });
    // Deliver the content here
    await Purchases.finishTransaction({ transactionId: transaction.id });
  } catch (error: any) {
    switch (error.code) {
      case 'USER_CANCELED':
        // The user closed the payment sheet. Do nothing.
        break;
      case 'PENDING':
        // The purchase needs a further step. Do not deliver content yet.
        break;
      case 'PRODUCT_ALREADY_OWNED':
        // Android only. Process the unfinished transactions.
        break;
      default:
        console.error('Purchase failed:', error.code, error.message);
    }
  }
};
```

| `code` | Platform | Meaning |
| ------ | -------- | ------- |
| `USER_CANCELED` | Android, iOS | The user canceled the operation. |
| `PENDING` | Android, iOS | The purchase requires further action from the user, for example an additional payment step. The transaction is returned by `getUnfinishedTransactions()` once the purchase is complete. |
| `PRODUCT_ALREADY_OWNED` | Android | The product is already owned. |
| `PRODUCT_UNAVAILABLE` | Android | The product is not available for purchase. |
| `VERIFICATION_FAILED` | iOS | The App Store could not verify the transaction. |
| `UNAVAILABLE` | Android, iOS | The in-app purchases API is not available on this device. |
| `INVALID_PLAN_TYPE` | iOS | The provided `planType` is not a supported billing plan type. |

### Handle Unfinished Transactions on App Start and on Resume

Check for unfinished transactions at least once on every app launch and every time the app returns to the foreground. This picks up pending purchases that completed in the meantime and purchases that were interrupted before `finishTransaction(...)` ran.

The `resume` event comes from `@capacitor/app`. Install it if `package.json` does not list it: `npm install @capacitor/app@9`. In a Capacitor 8 project, use `@capacitor/app@8`. Do not use the `latest` tag and do not leave the version out.

```typescript
import { App } from '@capacitor/app';
import { Purchases } from '@capawesome-team/capacitor-purchases';

const processUnfinishedTransactions = async () => {
  const { transactions } = await Purchases.getUnfinishedTransactions();
  for (const transaction of transactions) {
    // Verify and deliver the purchased content if not already delivered
    // ...
    // Finish the transaction. Pass `isConsumable: true` for consumables.
    await Purchases.finishTransaction({ transactionId: transaction.id });
  }
};

await processUnfinishedTransactions();
await App.addListener('resume', processUnfinishedTransactions);
```

Make the delivery code idempotent. The same transaction can reach it from the purchase call and from this check. Use `transaction.productId` to decide what to deliver.

### Restore Purchases

Allow users to recover purchases on a new device. This must be triggered by an explicit user action (e.g., a "Restore Purchases" button), because on iOS `syncTransactions()` displays a system authentication dialog. On Android it refreshes purchases silently.

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const restorePurchases = async () => {
  await Purchases.syncTransactions();
  const { transactions } = await Purchases.getCurrentTransactions();
  for (const transaction of transactions) {
    // Re-deliver the purchased content or re-enable the service
  }
};
```

Do not call `finishTransaction()` in the restore flow. Leave finishing to the unfinished transaction check.

### Get Current Transactions

Retrieve the items the user currently owns. Only active subscriptions and non-consumed one-time purchases are returned. On iOS, transactions that the App Store could not verify are left out.

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const getCurrentPurchases = async () => {
  const { transactions } = await Purchases.getCurrentTransactions();
  return transactions;
};
```

Treat the result as a hint for the UI. The backend is the source of truth, because a refund or a billing issue can reach the backend before the device sees it.

### Transaction Fields

| Field | Platform | Description |
| ----- | -------- | ----------- |
| `id` | Android, iOS | On iOS the StoreKit transaction ID. On Android the purchase token until Google Play assigns an order ID, and the order ID afterwards. |
| `productId` | Android, iOS | The product of the transaction. |
| `token` | Android | The purchase token. Use it as the stable key to follow a purchase over time, and send it to the backend for validation. |
| `originalJson` | Android | The original JSON purchase data. |
| `signature` | Android | The RSA signature for purchase verification. |
| `verificationResult` | iOS | The JWS of the transaction. Send it to the backend for validation. Not present if the transaction could not be verified. |
| `planType` | iOS 26.4+ | The billing plan type of the transaction. |
| `commitmentInfo` | iOS 26.4+ | The commitment details for a billing plan with a commitment. |

## Server-Side Validation

Server-side validation is the developer's responsibility when using Capawesome Purchases. Unlocking content based on the client alone lets anyone with a modified app skip payment. Send each transaction to the backend, verify it there, and store the resulting entitlement.

### iOS

Each transaction carries a `verificationResult` field with the transaction as a JWS (JSON Web Signature) signed by Apple.

```typescript
const transaction = /* from purchaseProduct() or getUnfinishedTransactions() */;
const jws = transaction.verificationResult;
// Send jws to the backend for validation
```

On the backend, Apple's [App Store Server Library](https://github.com/apple/app-store-server-library-node) verifies the signature and decodes the transaction with `SignedDataVerifier.verifyAndDecodeTransaction(jws)`. The verifier rejects transactions from another environment. Use the sandbox environment for sandbox purchases.

### Android

Each transaction carries `token`, `originalJson`, and `signature`. Send the `token` to the backend and look it up with the Google Play Developer API.

```typescript
const transaction = /* from purchaseProduct() or getUnfinishedTransactions() */;
const purchaseToken = transaction.token;
// Send purchaseToken to the backend for validation via the Google Play Developer API
```

On the backend, use [`purchases.subscriptionsv2.get`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get) for subscriptions and `purchases.products.get` for one-time products. Both need a service account that is invited in the Play Console.

### Renewals, Cancellations and Refunds

Validation at purchase time is half of the work. Renewals, cancellations, refunds and billing failures happen outside the app. The stores report them to the server notification endpoints set up in `references/app-store-connect-setup.md` and `references/google-play-console-setup.md`. Handle at least the renewal, expiration and refund events on the backend, and remove access when a subscription expires.

## Optional Features

### Replace a Subscription (Upgrade or Downgrade)

On Android, set `oldProductId` to the product ID of the subscription the user owns. Use `replacementMode` to choose how it is replaced. The call is rejected if the user does not own the old subscription. If the old subscription was purchased with an `obfuscatedAccountId`, pass the same value again.

On iOS, both options are ignored. The App Store replaces a subscription of the same subscription group on its own.

```typescript
import { Purchases, ReplacementMode } from '@capawesome-team/capacitor-purchases';

const upgradeSubscription = async () => {
  const { transaction } = await Purchases.purchaseProduct({
    productId: 'premium',
    oldProductId: 'basic',
    replacementMode: ReplacementMode.ChargeProratedPrice,
  });
  // Enable the service here
  // ...
  await Purchases.finishTransaction({ transactionId: transaction.id });
};
```

| `ReplacementMode` | Behavior |
| ----------------- | -------- |
| `ChargeFullPrice` | The new subscription starts immediately and the user is charged its full price. The remaining value of the old subscription is credited. |
| `ChargeProratedPrice` | The new subscription starts immediately and the billing date stays the same. The user is charged the price difference for the rest of the billing period. Only allowed for an upgrade to a subscription with a higher price per unit of time. |
| `Deferred` | The new subscription starts when the old subscription renews. Until then, the returned transaction and `getCurrentTransactions()` carry a new `token` and the product ID of the old subscription. Finish this transaction like any other. |
| `WithoutProration` | The new subscription starts immediately and the billing date stays the same. The new price is charged when the subscription renews. |
| `WithTimeProration` | The new subscription starts immediately. The remaining time of the old subscription is adjusted for the price difference and credited by moving the next billing date. |

Without `replacementMode`, Google Play applies its default replacement mode. This feature needs plugin version 0.4.3 or later.

### Check Introductory Offer Eligibility

Determine if an introductory offer (free trial, introductory price) is available for a subscription:

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const checkIntroOffer = async (productId: string) => {
  const { isIntroOfferAvailable } = await Purchases.isIntroOfferAvailableForProduct({
    productId,
  });
  if (isIntroOfferAvailable) {
    // Show introductory offer UI
  }
};
```

On iOS, this checks if the customer already used an introductory offer in the same subscription group. On Android, it checks if the product has an introductory pricing phase. Google Play filters offers by eligibility when products are queried.

### Billing Plans With a Commitment (iOS 26.4+)

For a monthly subscription with a 12-month commitment, `product.pricingTerms` holds one entry per billing plan. Pass the chosen plan to the purchase:

```typescript
import { BillingPlanType, Purchases } from '@capawesome-team/capacitor-purchases';

const purchaseWithCommitment = async (productId: string) => {
  const { transaction } = await Purchases.purchaseProduct({
    productId,
    planType: BillingPlanType.Monthly,
  });
  await Purchases.finishTransaction({ transactionId: transaction.id });
};
```

`BillingPlanType.Monthly` bills once per renewal period. `BillingPlanType.UpFront` is paid in full at the start of the commitment period.

### Get All Transactions (iOS Only)

Retrieve the complete purchase history on iOS:

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const getAllPurchaseHistory = async () => {
  const { transactions } = await Purchases.getAllTransactions();
  return transactions;
};
```

This method is only available on iOS.

## Complete Setup Example

A typical initialization flow combining the core methods:

```typescript
import { App } from '@capacitor/app';
import { Purchases } from '@capawesome-team/capacitor-purchases';

const processUnfinishedTransactions = async () => {
  const { transactions } = await Purchases.getUnfinishedTransactions();
  for (const transaction of transactions) {
    // Verify and deliver content, then finish.
    // Pass `isConsumable: true` for consumables on Android.
    await Purchases.finishTransaction({ transactionId: transaction.id });
  }
};

const initializePurchases = async () => {
  // Check if purchases are available on this device
  const { isAvailable } = await Purchases.isAvailable();
  if (!isAvailable) {
    console.warn('In-app purchases are not available on this device');
    return;
  }

  // Process unfinished transactions now and on every return to the foreground
  await processUnfinishedTransactions();
  await App.addListener('resume', processUnfinishedTransactions);

  // Load products for display
  const { products } = await Purchases.getProductsByIds({
    productIds: ['product_1', 'product_2', 'subscription_monthly'],
  });
  console.log('Available products:', products);
};
```
