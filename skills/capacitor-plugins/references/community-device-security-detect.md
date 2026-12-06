# Device Security Detect

Capacitor community plugin for detecting device security status, including root/jailbreak detection and lock screen checks.

**Package:** `@capacitor-community/device-security-detect`

**Platforms:** Android, iOS
**Documentation:** https://github.com/capacitor-community/device-security-detect

## Installation

```bash
npm install @capacitor-community/device-security-detect@8
npx cap sync
```

This installs version 8, the version for Capacitor 8. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@7` for Capacitor 7 and `@6` for Capacitor 6. The plugin has no version 9. For a Capacitor 9 project, read the last note below first.

## Usage

```typescript
import { DeviceSecurityDetect } from '@capacitor-community/device-security-detect';

// Check if device is rooted (Android) or jailbroken (iOS)
const { value: isCompromised } = await DeviceSecurityDetect.isJailBreakOrRooted();
if (isCompromised) {
  console.warn('Device is rooted or jailbroken.');
}

// Check if PIN, password, or biometric lock is enabled
const { value: hasLock } = await DeviceSecurityDetect.pinCheck();
if (!hasLock) {
  console.warn('No secure lock mechanism detected.');
}
```

## Notes

- `isJailBreakOrRooted()` returns `true` if the device has been tampered with (rooted on Android, jailbroken on iOS).
- `pinCheck()` returns `true` if the user has set up a PIN, password, or biometric authentication on the device.
- The plugin has no version 9. Version 8 declares `@capacitor/core` `>=8.0.0`, so npm also installs it in a Capacitor 9 project. Its documentation does not name Capacitor 9. Tell the user before you rely on it there.
