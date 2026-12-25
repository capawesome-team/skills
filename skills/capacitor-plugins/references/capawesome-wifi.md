# Wi-Fi

Manage Wi-Fi connectivity: add, connect, disconnect networks, scan for available networks, and retrieve device info.

**Package:** `@capawesome-team/capacitor-wifi`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/wifi.md
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-wifi@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Permissions

Add to `android/app/src/main/AndroidManifest.xml` before or after the `application` tag. The permission is needed to read information about nearby Wi-Fi networks:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

### iOS

#### Entitlements

The app needs the **Access Wi-Fi Information** and **Hotspot** capabilities. Add their entitlements by the rule in [ios-entitlements.md](ios-entitlements.md). The entitlements file must contain both keys:

```xml
<key>com.apple.developer.networking.wifi-info</key>
<true/>
<key>com.apple.developer.networking.HotspotConfiguration</key>
<true/>
```

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>We need your location to request Wi-Fi information.</string>
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>We need your location to request Wi-Fi information.</string>
```

### Plugin Configuration

Optional configuration in `capacitor.config.ts`:

```typescript
/// <reference types="@capawesome-team/capacitor-wifi" />

import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    Wifi: {
      // Use the deprecated WifiManager API for connect() on Android. Default: false
      useWifiManager: false,
    },
  },
};

export default config;
```

## Usage

### Connect and disconnect

```typescript
import { Wifi } from '@capawesome-team/capacitor-wifi';

await Wifi.connect({
  ssid: 'MyNetwork',
  password: 'MyPassword',
  isHiddenSsid: false,
});

await Wifi.disconnect();
```

### Get network info

```typescript
import { Wifi } from '@capawesome-team/capacitor-wifi';

const { ssid } = await Wifi.getSsid();
const { address } = await Wifi.getIpAddress();
const { rssi } = await Wifi.getRssi();
const { enabled } = await Wifi.isEnabled();
```

### Scan for networks

```typescript
import { Wifi } from '@capawesome-team/capacitor-wifi';

await Wifi.addListener('networksScanned', (event) => {
  console.log('Networks:', event.networks);
});

await Wifi.startScan();
const { networks } = await Wifi.getAvailableNetworks();
```

## Notes

- `connect()` on Android does NOT add the network to known networks and does NOT route traffic through it. Use `addNetwork()` (Android SDK 30+, iOS) to add and route traffic. On iOS `connect()` behaves the same as `addNetwork()`.
- `checkPermissions()` and `requestPermissions()` handle the location permission.
- `disconnect()` on iOS only works for networks connected via this plugin and also removes the network from known networks.
- `getAvailableNetworks()`, `getRssi()`, `isEnabled()`, and `startScan()` are Android-only.
- On iOS 14+, `getSsid()` requires the network to have been connected via the plugin or the app to have precise location permission.
- Scan requests may be throttled on Android due to platform limitations.
- On an Android device without Wi-Fi, all methods reject with the error code `UNAVAILABLE`. The plugin has no `isAvailable()` method, so handle this error code where the methods are called.
