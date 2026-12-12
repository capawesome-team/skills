# Stripe Terminal

Stripe Terminal SDK bindings for Capacitor applications. Enables in-person payments with Stripe reader devices.

**Package:** `@capacitor-community/stripe-terminal`

**Platforms:** Android, iOS, Web
**Documentation:** https://docs.rdlabo.dev/projects/capacitor-stripe-terminal

## Installation

```bash
npm install @capacitor-community/stripe-terminal@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. It needs iOS 16.0 or later and Android `minSdkVersion` 26 or higher. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6. Version 8 needs iOS 15.0 or later and Android `minSdkVersion` 26 or higher.

Never put a Stripe secret key or a reusable connection token into the app.

## Configuration

### iOS

Add to `ios/App/App/Info.plist`:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Location access is required to accept payments.</string>
<key>NSBluetoothAlwaysUsageDescription</key>
<string>Bluetooth is used to connect to card readers.</string>
```

Only if the app must keep a Bluetooth reader connected in the background. Add `bluetooth-central` to the `UIBackgroundModes` array in `ios/App/App/Info.plist`:

```xml
<key>UIBackgroundModes</key>
<array>
  <string>bluetooth-central</string>
</array>
```

Tap to Pay also needs an entitlement from Apple and a supported device, OS version, country and Stripe account. See https://docs.rdlabo.dev/projects/capacitor-stripe-terminal/docs/tap-to-pay.

### Android

Add permissions to `android/app/src/main/AndroidManifest.xml`:

```diff
+ <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
+ <uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
+ <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
+ <uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
+ <uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />
+ <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

`discoverReaders()` rejects if `ACCESS_FINE_LOCATION` was not granted at runtime.

In a Capacitor 9 project, `minSdkVersion` in `android/variables.gradle` is 26 already and there is nothing to change. In a project with Capacitor 8 or older, raise `minSdkVersion` to 26 in `android/variables.gradle`. The diff shows the default of Capacitor 8 as the old value:

```diff
 ext {
-    minSdkVersion = 24
+    minSdkVersion = 26
 }
```

### Web

No additional steps are necessary. On Web only Internet readers are supported. `discoverReaders()` rejects for every other type.

## Usage

```typescript
import { StripeTerminal, TerminalConnectTypes, TerminalEventsEnum } from '@capacitor-community/stripe-terminal';

// Initialize with a token provider endpoint
await StripeTerminal.initialize({
  tokenProviderEndpoint: 'https://example.com/token',
  isTest: true,
});

// Discover readers
const { readers } = await StripeTerminal.discoverReaders({
  type: TerminalConnectTypes.TapToPay,
  locationId: 'tml_xxx',
});

// Connect to a reader
await StripeTerminal.connectReader({ reader: readers[0] });

// Collect payment
await StripeTerminal.collectPaymentMethod({ paymentIntent: 'pi_xxx' });

// Confirm payment
await StripeTerminal.confirmPaymentIntent();

// Disconnect reader
await StripeTerminal.disconnectReader();
```

### Manual Token Provider

```typescript
// Set up a listener before initialize()
StripeTerminal.addListener(TerminalEventsEnum.RequestedConnectionToken, async () => {
  const { token } = await (await fetch('https://example.com/token')).json();
  StripeTerminal.setConnectionToken({ token });
});

await StripeTerminal.initialize({ isTest: true });
```

## Notes

- Reader connection types: `Internet` (Web, iOS, Android), `Bluetooth` and `TapToPay` (iOS, Android), `Usb` and `HandOff` (Android only). For simulated readers pass `isTest: true` to `initialize()` with a supported type. Do not rely on `TerminalConnectTypes.Simulated` on iOS or Web.
- Register the `RequestedConnectionToken` listener before `initialize()`.
- `isTapToPayAccountLinked()` works on iOS 16.4+ only.
- `setReaderDisplay()` shows cart information on readers with a display screen. Call before `collectPaymentMethod()`.
- `clearReaderDisplay()` clears the reader screen.
- `setSimulatorConfiguration()` allows setting simulated reader state (e.g., `SimulateReaderUpdate.UpdateAvailable`) for testing.
- `setTapToPayUxConfiguration()` customizes the Tap to Pay screen appearance (Android only). Call after `initialize()` but before `connectReader()`.
- Device update events: `ReportAvailableUpdate`, `StartInstallingUpdate`, `ReaderSoftwareUpdateProgress`, `FinishInstallingUpdate`.
- Status events: `BatteryLevel`, `ReaderEvent`, `RequestDisplayMessage`, `RequestReaderInput`, `ConnectionStatusChange`, `PaymentStatusChange`.
- Reconnection events: `ReaderReconnectStarted`, `ReaderReconnectSucceeded`, `ReaderReconnectFailed`.
