# Torch

Switch the device flashlight on and off.

**Package:** `@capawesome/capacitor-torch`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/torch.md

## Installation

```bash
npm install @capawesome/capacitor-torch@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Permissions

Add to `android/app/src/main/AndroidManifest.xml` before the `<application>` tag:

```xml
<uses-permission android:name="android.permission.FLASHLIGHT"/>
```

## Usage

### Enable, disable, and toggle

```typescript
import { Torch } from '@capawesome/capacitor-torch';

await Torch.enable();
await Torch.disable();
await Torch.toggle();
```

### Check availability and status

```typescript
import { Torch } from '@capawesome/capacitor-torch';

const { isAvailable } = await Torch.isAvailable();
const { enabled } = await Torch.isEnabled();
```

## Notes

- On Web, the torch is controlled via the MediaStream API. Methods accept an optional `stream` parameter with a video track whose facing mode corresponds to the torch.
- Call `isAvailable()` first. On an Android or iOS device without a torch, `enable()`, `disable()`, `toggle()` and `isEnabled()` reject with the code `UNAVAILABLE`.
- On Web, `isAvailable()` resolves with `isAvailable: false` if the browser does not provide `navigator.mediaDevices`. In such a browser, `enable()`, `disable()`, `toggle()` and `isEnabled()` reject with `UNAVAILABLE`.
- The `$androidxCameraCoreVersion` variable in `android/variables.gradle` can override the default `androidx.camera:camera-core` version (default: `1.7.0`).
