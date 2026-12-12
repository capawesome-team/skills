# Stripe

Stripe SDK bindings for Capacitor applications. Supports Payment Sheet, Payment Flow, Apple Pay, and Google Pay.

**Package:** `@capacitor-community/stripe`

**Platforms:** Android, iOS, Web
**Documentation:** https://docs.rdlabo.dev/projects/capacitor-stripe

## Installation

```bash
npm install @capacitor-community/stripe@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. It needs iOS 16.0 or later and Android `minSdkVersion` 26 or higher. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6. Version 8 needs iOS 15.0 or later and Android `minSdkVersion` 24 or higher.

Keep the Stripe secret key on the server only. The app only gets the publishable key.

## Configuration

### iOS

Add to `ios/App/App/Info.plist`, so that the Payment Sheet can scan cards:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access lets you scan your payment card.</string>
```

Apple Pay also needs an Apple Merchant ID and a certificate. See https://docs.rdlabo.dev/projects/capacitor-stripe/docs/apple-pay.

### Android

The plugin itself needs no Gradle change and no `MainActivity` change. Google Pay needs application metadata before the plugin loads. See https://docs.rdlabo.dev/projects/capacitor-stripe/docs/google-pay.

### Web

Install the peer dependencies. They depend on the plugin version. In version 9:

```bash
npm install stripe-pwa-elements@^5.3.0
```

In version 8:

```bash
npm install @stripe/stripe-js@^9.17.0 stripe-pwa-elements@^4.1.0
```

In version 7 or 6:

```bash
npm install stripe-pwa-elements@^2.1.0
```

Call `defineCustomElements()` of `stripe-pwa-elements` once when the app starts. The quick start pages show the exact code for [Vanilla JS](https://docs.rdlabo.dev/projects/capacitor-stripe/docs/vanilla-js), [Angular](https://docs.rdlabo.dev/projects/capacitor-stripe/docs/angular) and [React](https://docs.rdlabo.dev/projects/capacitor-stripe/docs/react). Serve the app over HTTPS.

## Usage

```typescript
import { Stripe } from '@capacitor-community/stripe';

// Initialize with your publishable key
await Stripe.initialize({ publishableKey: 'pk_test_xxx' });

// --- Payment Sheet ---
await Stripe.createPaymentSheet({
  paymentIntentClientSecret: 'pi_xxx_secret_xxx',
  merchantDisplayName: 'My Store',
});
const { paymentResult } = await Stripe.presentPaymentSheet();

// --- Payment Flow (two-step: select then confirm) ---
await Stripe.createPaymentFlow({
  paymentIntentClientSecret: 'pi_xxx_secret_xxx',
  merchantDisplayName: 'My Store',
});
const { cardNumber } = await Stripe.presentPaymentFlow();
const { paymentResult: flowResult } = await Stripe.confirmPaymentFlow();

// --- Apple Pay ---
const isApplePayAvailable = await Stripe.isApplePayAvailable();
await Stripe.createApplePay({
  paymentIntentClientSecret: 'pi_xxx_secret_xxx',
  paymentSummaryItems: [{ label: 'Total', amount: 1000 }],
  merchantIdentifier: 'merchant.com.example',
  countryCode: 'US',
  currency: 'USD',
});
const { paymentResult: appleResult } = await Stripe.presentApplePay();

// --- Google Pay ---
const isGooglePayAvailable = await Stripe.isGooglePayAvailable();
await Stripe.createGooglePay({
  paymentIntentClientSecret: 'pi_xxx_secret_xxx',
});
const { paymentResult: googleResult } = await Stripe.presentGooglePay();
```

## Notes

- Full documentation: https://docs.rdlabo.dev/projects/capacitor-stripe.
- `initialize()` accepts an optional `stripeAccount` for connected accounts.
- `handleURLCallback()` is required on iOS for redirect-based payment methods such as PayPal and 3D Secure. Register a custom URL scheme, set `returnURL` and call `handleURLCallback()` from the URL handler of the app.
- Payment Sheet and Payment Flow both support `setupIntentClientSecret` as an alternative to `paymentIntentClientSecret` for saving payment methods without charging.
- `enableApplePay` / `enableGooglePay` flags can be set in `createPaymentFlow()` and `createPaymentSheet()` to enable wallet payment methods within those flows.
- `returnURL` should be set when using redirect-based payment methods.
- `style` option (`'alwaysLight'` or `'alwaysDark'`) controls the appearance on iOS.
- Events are available for each payment method (e.g., `PaymentSheetEventsEnum.Completed`, `PaymentFlowEventsEnum.Failed`, `ApplePayEventsEnum.Canceled`, `GooglePayEventsEnum.Loaded`).
