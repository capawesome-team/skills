# Square Mobile Payments

Unofficial Capacitor plugin for the Square Mobile Payments SDK for in-person payment processing with Square card readers.

**Package:** `@capawesome/capacitor-square-mobile-payments`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/square-mobile-payments/

## Installation

```bash
npm install @capawesome/capacitor-square-mobile-payments
npx cap sync
```

## Configuration

### Android

#### SDK Initialization

The SDK must be initialized in the `Application` class of the app. If the app already has a custom `Application` class (check the `android:name` attribute of the `application` tag in `android/app/src/main/AndroidManifest.xml`), add only the `MobilePaymentsSdk.initialize(...)` call and its import to that class. Otherwise create `android/app/src/main/java/<your-package>/MainApplication.java`. Replace `com.example.app` with the package of the app and `YOUR_SQUARE_APPLICATION_ID` with the Square Application ID:

```java
package com.example.app;

import android.app.Application;
import com.squareup.sdk.mobilepayments.MobilePaymentsSdk;

public class MainApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        MobilePaymentsSdk.initialize("YOUR_SQUARE_APPLICATION_ID", this);
    }
}
```

Register in `android/app/src/main/AndroidManifest.xml`:

```xml
<application
    android:name=".MainApplication"
    ...>
```

#### Variables

Optional variable in `android/variables.gradle`:

- `$squareMobilePaymentsSdkVersion` version of `com.squareup.sdk:mobile-payments-sdk` (default: `2.3.4`)

### iOS

#### SDK Initialization

Add to `ios/App/App/Info.plist`:

```xml
<key>SquareApplicationID</key>
<string>YOUR_SQUARE_APPLICATION_ID</string>
```

Replace `YOUR_SQUARE_APPLICATION_ID` with the Square Application ID. Never ship the placeholder.

Add the import and the initialization to `ios/App/App/AppDelegate.swift`. Keep the code that the `application(_:didFinishLaunchingWithOptions:)` method already holds:

```swift
import SquareMobilePaymentsSDK

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    if let squareAppID = Bundle.main.object(forInfoDictionaryKey: "SquareApplicationID") as? String,
       !squareAppID.isEmpty {
        MobilePaymentsSDK.initialize(
            applicationLaunchOptions: launchOptions,
            squareApplicationID: squareAppID
        )
    }
    return true
}
```

#### Build Phases

The `App` target needs a new Run Script Phase that runs the Square SDK setup script. It must be the last build phase. This step needs Xcode (Build Phases tab, `+`, New Run Script Phase), so ask the user to add it with this script:

```
FRAMEWORKS="${BUILT_PRODUCTS_DIR}/${FRAMEWORKS_FOLDER_PATH}"
"${FRAMEWORKS}/SquareMobilePaymentsSDK.framework/setup"
```

More details: https://developer.squareup.com/docs/mobile-payments-sdk/ios

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>We need Bluetooth access to connect to Square card readers.</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>We need your location to confirm payments are occurring in a supported Square location.</string>
<key>NSMicrophoneUsageDescription</key>
<string>We need microphone access to receive data from magstripe card readers.</string>
```

## Usage

### Initialize and authorize

```typescript
import { SquareMobilePayments } from '@capawesome/capacitor-square-mobile-payments';

await SquareMobilePayments.initialize({ locationId: 'YOUR_LOCATION_ID' });
await SquareMobilePayments.authorize({ accessToken: 'YOUR_ACCESS_TOKEN' });
```

### Process a payment

```typescript
import { SquareMobilePayments } from '@capawesome/capacitor-square-mobile-payments';

await SquareMobilePayments.startPayment({
  paymentParameters: {
    amountMoney: { amount: 100, currency: 'USD' },
    paymentAttemptId: crypto.randomUUID(),
  },
  promptParameters: {
    mode: 'DEFAULT',
    additionalMethods: ['KEYED'],
  },
});
```

### Listen for payment events

```typescript
import { SquareMobilePayments } from '@capawesome/capacitor-square-mobile-payments';

SquareMobilePayments.addListener('paymentDidFinish', (event) => {
  console.log('Payment completed:', event.payment.id);
});

SquareMobilePayments.addListener('paymentDidFail', (event) => {
  console.error('Payment failed:', event.message);
});

SquareMobilePayments.addListener('paymentDidCancel', (event) => {
  console.log('Payment cancelled');
});
```

## Notes

- Payment methods: TAP (NFC), DIP (chip), SWIPE (magstripe), KEYED (manual entry).
- Processing modes: `AUTO_DETECT`, `ONLINE_ONLY`, `OFFLINE_ONLY`.
- Reader management: `startPairing()`, `stopPairing()`, `isPairingInProgress()`, `getReaders()`, `forgetReader()`, `retryConnection()`.
- Reader events: `readerPairingDidBegin`, `readerPairingDidSucceed`, `readerPairingDidFail`, `readerWasAdded`, `readerWasRemoved`, `readerDidChange`, `availableCardInputMethodsDidChange`.
- Other methods: `isAuthorized()`, `deauthorize()`, `cancelPayment()`, `getAvailableCardInputMethods()`, `showSettings()`, `checkPermissions()` / `requestPermissions()`. `showMockReader()` and `hideMockReader()` only work in debug builds.
- iOS-specific: `linkAppleAccount()`, `relinkAppleAccount()`, `isAppleAccountLinked()` and `isDeviceCapable()` for Tap to Pay on iPhone.
- This plugin is not affiliated with or endorsed by Square, Inc.
