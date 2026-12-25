# Zeroconf

Discover and advertise services on the local network using mDNS/DNS-SD (Zeroconf).

**Package:** `@capawesome-team/capacitor-zeroconf`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/zeroconf.md
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-zeroconf@0.2
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Permissions

No configuration is required. The plugin declares the permissions it needs in its own manifest, so nothing is added to `android/app/src/main/AndroidManifest.xml`.

Starting with Android 17 (API level 37), access to the local network needs the `ACCESS_LOCAL_NETWORK` permission. The plugin declares it. The app only has to request it at runtime with `requestPermissions()` once it targets SDK 37 or newer. The permission exists on Android 16 (API level 36) and newer. On older versions `checkPermissions()` and `requestPermissions()` always report `granted`. As an alternative, use the system picker (see below), which requires no permission at all.

### iOS

#### Privacy Descriptions

**Required.** Add to `ios/App/App/Info.plist`. Every service type the app discovers or advertises must be declared in `NSBonjourServices`; wildcards are not supported. Without these entries, iOS silently returns no results:

```xml
<key>NSLocalNetworkUsageDescription</key>
<string>The app needs access to the local network to find nearby devices.</string>
<key>NSBonjourServices</key>
<array>
  <string>_http._tcp</string>
</array>
```

Add one `<string>` entry for every service type the app uses. The plugin reads both entries at runtime and rejects `startDiscovery(...)`, `startAdvertising(...)` and `requestPermissions(...)` with an error that names the exact entry to add.

#### Entitlements

The `com.apple.developer.networking.multicast` entitlement is not required for normal use. Never add it by default. It is only needed to browse for service types that are not known at build time, and Apple must approve it.

## Usage

### Discover services

```typescript
import { Zeroconf } from '@capawesome-team/capacitor-zeroconf';

await Zeroconf.addListener('serviceFound', (event) => {
  console.log('Found:', event.service.name);
});
await Zeroconf.addListener('serviceResolved', (event) => {
  const { hostname, ipv4Addresses, port } = event.service;
  console.log('Resolved:', hostname, ipv4Addresses, port);
});
await Zeroconf.addListener('serviceLost', (event) => {
  console.log('Lost:', event.service.name);
});

const { id } = await Zeroconf.startDiscovery({ type: '_http._tcp' });
await Zeroconf.stopDiscoveryById({ id });
```

### Resolve a service manually

```typescript
import { Zeroconf } from '@capawesome-team/capacitor-zeroconf';

const { id } = await Zeroconf.startDiscovery({
  type: '_http._tcp',
  autoResolve: false,
});

const { service } = await Zeroconf.resolveServiceById({ id: serviceId });
```

### Advertise a service

```typescript
import { Zeroconf } from '@capawesome-team/capacitor-zeroconf';

const { id, name } = await Zeroconf.startAdvertising({
  name: 'My Service',
  port: 8080,
  type: '_http._tcp',
  txtRecord: { path: '/api' },
});

await Zeroconf.addListener('advertisingNameChange', (event) => {
  console.log('Renamed to:', event.name);
});

await Zeroconf.stopAdvertisingById({ id });
```

### Permissions

```typescript
import { Zeroconf } from '@capawesome-team/capacitor-zeroconf';

const { localNetwork } = await Zeroconf.checkPermissions();
if (localNetwork !== 'granted') {
  await Zeroconf.requestPermissions();
}

// If the permission was denied, send the user to the native app settings.
await Zeroconf.openAppSettings();
```

### Use the system picker (Android)

```typescript
import { Zeroconf } from '@capawesome-team/capacitor-zeroconf';

const { id } = await Zeroconf.startDiscovery({
  type: '_http._tcp',
  androidUsePicker: true,
});
```

## Notes

- Discovery and advertising only work while the app is in the foreground on both platforms. On iOS, `serviceLost` is emitted for all services when the app enters the background; discovery and advertising are restored automatically when it returns to the foreground.
- Service types must be of the form `_<service>._tcp` or `_<service>._udp` (a trailing dot is optional). Service type enumeration (`_services._dns-sd._udp`) and subtypes are not supported.
- `startAdvertising()` returns the actually registered name, which may differ from the requested one if the responder renamed the service because of a conflict. Later renames are delivered via `advertisingNameChange`.
- With `autoResolve: true` (default), a resolved service replaces the one from `serviceFound`; both carry the same `id`.
- Events: `serviceFound`, `serviceResolved`, `serviceUpdated`, `serviceLost`, `discoveryFailed`, `advertisingNameChange`.
- Several discoveries can run at the same time. Stop one with `stopDiscoveryById()` or all with `stopAllDiscoveries()`. The same holds for `stopAdvertisingById()` and `stopAllAdvertising()`.
- On iOS, there is no API to read the local network permission, so `checkPermissions()` returns `prompt` until a denial is observed and never returns `granted`. `requestPermissions()` only triggers the one-time system prompt.
- `androidUsePicker` requires Android 17 (SDK 37) or higher, returns only the service the user selected, and needs no permission. It is ignored on iOS.
- The Android emulator does not support mDNS, and the iOS Simulator does not enforce local network privacy. Test on real devices on the same network.
