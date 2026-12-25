# Network

Read the current network status and listen for connectivity changes.

**Package:** `@capawesome/capacitor-network`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/network.md

## Installation

```bash
npm install @capawesome/capacitor-network@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

The plugin already declares the `android.permission.ACCESS_NETWORK_STATE` permission in its manifest, so no additional permissions or configuration are required on any platform.

## Usage

```typescript
import { Network, ConnectionType } from '@capawesome/capacitor-network';

const status = await Network.getStatus();
// status.connected: boolean
// status.connectionType: ConnectionType
// status.internetReachable: boolean | null (Android only)
// status.constrained: boolean | null (Data Saver on Android, Low Data Mode on iOS)
// status.expensive: boolean | null (metered Wi-Fi or cellular, null on Web)
// status.ultraConstrained: boolean | null (Android and iOS 26+)

// Android only.
const { enabled } = await Network.isAirplaneModeEnabled();
```

```typescript
// Listen for status changes (device is only observed while a listener is attached).
const handle = await Network.addListener('networkStatusChange', (status) => {
  console.log('Connected:', status.connected, 'Type:', status.connectionType);
});

await handle.remove();
// or: await Network.removeAllListeners();
```

`ConnectionType` values: `WIFI`, `CELLULAR`, `ETHERNET`, `VPN`, `SATELLITE` (Android only), `NONE`, `UNKNOWN`.

### Satellite networks (optional, Android)

Android only uses constrained satellite networks for apps that say they are optimized for them. Only if the app is built for very low bandwidth, add this element inside the `application` element in `android/app/src/main/AndroidManifest.xml`. Replace `PACKAGE_NAME` with the package name of the app:

```xml
<meta-data
  android:name="android.telephony.PROPERTY_SATELLITE_DATA_OPTIMIZED"
  android:value="PACKAGE_NAME"
/>
```

The plugin does not add this element itself.

## Notes

- `constrained`, `expensive` and `ultraConstrained` are `false` without a connection and `null` where the platform cannot tell.
- On iOS a carrier satellite connection is reported as `CELLULAR` with `ultraConstrained` set to `true`. On Android satellite networks are always ultra-constrained. Other bandwidth-constrained networks need Android 16 (API level 36) or U Extensions 16 or later.
- Detecting an ultra-constrained network on iOS needs no entitlement. Sending data over it does. The plugin adds no entitlements.
- `internetReachable` reports verified internet access and is only available on Android. It is `null` on iOS and Web, where connectivity does not guarantee reachability.
- `isAirplaneModeEnabled()` is only available on Android.
- The device is only observed while at least one `networkStatusChange` listener is attached.
