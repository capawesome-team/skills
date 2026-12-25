# Bluetooth Low Energy

Capacitor plugin for Bluetooth Low Energy (BLE) communication in central and peripheral roles.

**Package:** `@capawesome-team/capacitor-bluetooth-low-energy`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/bluetooth-low-energy.md

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-bluetooth-low-energy@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Features

Add to `android/app/src/main/AndroidManifest.xml` before or after the `application` tag:

```xml
<uses-feature android:name="android.hardware.bluetooth_le" android:required="true" />
```

Set `android:required="false"` if the app can function without BLE.

#### Permissions

Add to `android/app/src/main/AndroidManifest.xml` before or after the `application` tag:

```xml
<!-- Required if you want to support Android 11 and below. -->
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
<!-- Required if you want to advertise as a BLE device. -->
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />
<!-- Required if you want to scan for BLE devices. -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<!-- Required if you want to be able to connect to paired Bluetooth devices. -->
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<!-- Required if you want to start a foreground service. -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

#### Services

Add **inside** the `application` tag in `android/app/src/main/AndroidManifest.xml`:

```xml
<service android:name="io.capawesome.capacitorjs.plugins.bluetoothle.BluetoothLowEnergyService" android:foregroundServiceType="connectedDevice" />
```

### iOS

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>The app needs access to Bluetooth peripherals to communicate with Bluetooth devices.</string>
```

#### Background BLE (optional)

To maintain BLE connections in the background, the `Background Modes` capability must be enabled with `bluetooth-central`. Add to `ios/App/App/Info.plist`:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>bluetooth-central</string>
</array>
```

If the `UIBackgroundModes` array already exists, add only the `<string>bluetooth-central</string>` entry to it.

## Usage

### Initialize and scan for devices

```typescript
import { BluetoothLowEnergy } from '@capawesome-team/capacitor-bluetooth-low-energy';

await BluetoothLowEnergy.initialize({ mode: 'central' });

BluetoothLowEnergy.addListener('deviceScanned', (event) => {
  console.log('Found device:', event.id, event.name);
});
await BluetoothLowEnergy.startScan();
```

### Connect and read a characteristic

```typescript
await BluetoothLowEnergy.connect({ deviceId: '00:00:00:00:00:00' });
await BluetoothLowEnergy.discoverServices({ deviceId: '00:00:00:00:00:00' });

const { value } = await BluetoothLowEnergy.readCharacteristic({
  characteristicId: '00002a00-0000-1000-8000-00805f9b34fb',
  deviceId: '00:00:00:00:00:00',
  serviceId: '00001800-0000-1000-8000-00805f9b34fb',
});
```

### Write to a characteristic

```typescript
await BluetoothLowEnergy.writeCharacteristic({
  characteristicId: '00002a00-0000-1000-8000-00805f9b34fb',
  deviceId: '00:00:00:00:00:00',
  serviceId: '00001800-0000-1000-8000-00805f9b34fb',
  value: [1, 2, 3],
});
```

### Listen for characteristic changes

```typescript
BluetoothLowEnergy.addListener('characteristicChanged', (event) => {
  console.log('Value changed:', event.value);
});
await BluetoothLowEnergy.startCharacteristicNotifications({
  characteristicId: '00002a00-0000-1000-8000-00805f9b34fb',
  deviceId: '00:00:00:00:00:00',
  serviceId: '00001800-0000-1000-8000-00805f9b34fb',
});
```

## Notes

- `initialize()` must be called before any other method. On iOS it prompts for Bluetooth permissions.
- Supports both central and peripheral roles (`mode: 'central'` or `mode: 'peripheral'`). The `mode` option of `initialize()` is only available on iOS.
- Foreground service keeps connections alive in the background (Android only, use `startForegroundService()`).
- Auto-reconnection supported via `autoReconnect: true` in `connect()` (Android, iOS 17.0+).
- Headless task support on Android for running native code on BLE events: create a Java class named `BluetoothLowEnergyHeadlessTask` in the same package as `MainActivity`. See the documentation page for the methods to implement.
- The `BluetoothLowEnergyUtils` object provides helpers like `convertBytesToHex()`. Import it and call its methods directly.
- Events: `deviceScanned`, `deviceConnected`, `deviceDisconnected`, `characteristicChanged`, `characteristicWriteRequest`.
- The `deviceScanned` event fires for every advertisement packet, so the same device is reported again with each of its packets. If the app needs one entry per device, keep the last event per `event.id`. Call `stopScan()` as soon as the device is found.
- On an Android device without Bluetooth LE, all methods except `isAvailable()` and `isExtendedAdvertisingAvailable()` reject with the error code `UNAVAILABLE`. Call `isAvailable()` first.
- On Android, `startScan()` rejects if Bluetooth is turned off. Check `isEnabled()` first.
