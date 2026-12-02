# Purchases

Capacitor plugin for in-app purchases. Supports subscriptions, consumables, and non-consumable products using StoreKit 2 (iOS) and Google Play Billing Library 8.0 (Android).

**Package:** `@capawesome-team/capacitor-purchases`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/purchases/
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-purchases
npx cap sync
```

## Configuration

### Android

#### Variables

Defined in `android/variables.gradle`:

- `$googlePlayBillingVersion` version of `com.android.billingclient:billing` (default: `8.2.0`)

### iOS

Xcode 26.5 or later is required to build the plugin. Most methods need iOS 15.0 or later, because the plugin uses StoreKit 2.

#### Capabilities

The `In-App Purchase` capability must be enabled for the `App` target in Xcode under Signing & Capabilities. This step needs Xcode, so ask the user to do it. See [Add a capability to a target](https://help.apple.com/xcode/mac/current/#/dev88ff319e7).

## Usage

### Purchase a product

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const { transaction } = await Purchases.purchaseProduct({ productId: 'my_product_id' });
// Deliver the purchased content or enable the service
// ...
// Finish the transaction
await Purchases.finishTransaction({ transactionId: transaction.id });
// Android, consumable products only, so that the product can be bought again:
// await Purchases.finishTransaction({ transactionId: transaction.id, isConsumable: true });
```

### Replace a subscription (upgrade or downgrade)

```typescript
import { Purchases, ReplacementMode } from '@capawesome-team/capacitor-purchases';

const { transaction } = await Purchases.purchaseProduct({
  productId: 'premium',
  oldProductId: 'basic', // Android only. Product ID of the subscription the user owns.
  replacementMode: ReplacementMode.ChargeProratedPrice, // Android only.
});
await Purchases.finishTransaction({ transactionId: transaction.id });
```

### Get product details

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const { product } = await Purchases.getProductById({ productId: 'my_product_id' });
console.log('Name:', product.displayName);
console.log('Price:', product.displayPrice);
console.log('Type:', product.type);
```

### Restore purchases

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

await Purchases.syncTransactions();
const { transactions } = await Purchases.getCurrentTransactions();
for (const transaction of transactions) {
  // Deliver the purchased content or enable the service
}
```

### Check for unfinished transactions

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const { transactions } = await Purchases.getUnfinishedTransactions();
for (const transaction of transactions) {
  // Process and finish the transaction
  await Purchases.finishTransaction({ transactionId: transaction.id });
}
```

### Check intro offer eligibility

```typescript
import { Purchases } from '@capawesome-team/capacitor-purchases';

const { isIntroOfferAvailable } = await Purchases.isIntroOfferAvailableForProduct({
  productId: 'my_subscription_id',
});
```

## Notes

- Always call `finishTransaction()` after delivering purchased content or enabling the service.
- Check for unfinished transactions at every app launch to ensure all transactions are processed.
- `syncTransactions()` on iOS displays a system authentication dialog; only call it in response to an explicit user action. On Android it runs silently.
- `getAllTransactions()` is only available on iOS.
- On Android, `purchaseProduct()` supports `basePlanId` and `offerId` for subscription offers.
- `isConsumable` in `finishTransaction()` is Android only (since 0.4.0, default `false`). Set it only for consumable one-time products, never for subscriptions.
- `oldProductId` and `replacementMode` are Android only (since 0.4.3). On iOS both are ignored, because the App Store replaces a subscription of the same subscription group by itself.
- `ReplacementMode` values: `ChargeFullPrice`, `ChargeProratedPrice`, `Deferred`, `WithoutProration`, `WithTimeProration`. With `Deferred` the new subscription starts when the old one renews. Until then the transaction carries a new `token` and the product ID of the old subscription. Finish it like any other transaction.
- `isAvailable()` checks whether in-app purchases are supported on the device. `getProductsByIds()` loads several products in one call.
- Server-side validation: iOS provides JWS via `transaction.verificationResult`; Android provides `transaction.token`, `transaction.originalJson`, and `transaction.signature`.
- For Android testing: upload the app to Google Play Console (internal testing track), add test accounts under License Testing, and install from Google Play.
- For iOS testing: use Sandbox test accounts or StoreKit Testing in Xcode.
