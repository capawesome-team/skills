# Device

Exposes internal device information (model, OS version, unique IDs).

**Package:** `@capacitor/device`

**Platforms:** Android, iOS, Web
**Documentation:** https://capacitorjs.com/docs/apis/device

## Installation

```bash
npm install @capacitor/device@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

## Usage

```typescript
import { Device } from '@capacitor/device';

const info = await Device.getInfo();
const id = await Device.getId();
const battery = await Device.getBatteryInfo();
const { value } = await Device.getLanguageCode();
const { value: languageTag } = await Device.getLanguageTag();
```

## Notes

- `getId()` returns `{ identifier }`: a UUID on iOS, a 64-bit hex string on Android 8+, a random ID on web that is stored in localStorage.
- `getBatteryInfo()` returns `batteryLevel` (0-1) and `isCharging`.
- `getLanguageCode()` returns a two character code. `getLanguageTag()` returns an IETF BCP 47 tag.
- `getInfo()` returns `iOSVersion` only on iOS and `androidSDKVersion` only on Android. On iOS 16+ `name` is a generic device name unless the app has the matching entitlement.
