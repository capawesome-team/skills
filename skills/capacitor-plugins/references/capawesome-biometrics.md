# Biometrics

Capacitor plugin for biometric authentication (face recognition, fingerprint, iris).

**Package:** `@capawesome-team/capacitor-biometrics`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/biometrics.md

**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-biometrics@0.6
npx cap sync
```

This installs version 0.6, the version for Capacitor 9. In a Capacitor 8 project, use `@0.5`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Variables

Optionally define in `android/variables.gradle`:

- `$androidxBiometricVersion` version of `androidx.biometric:biometric` (default: `1.4.0`)

### iOS

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NSFaceIDUsageDescription</key>
<string>This app uses Face ID for authentication.</string>
```

## Usage

### Authenticate

```typescript
import { Biometrics, ErrorCode } from '@capawesome-team/capacitor-biometrics';

try {
  await Biometrics.authenticate({
    title: 'Authentication Required',
    subtitle: 'Please authenticate to continue',
    cancelButtonText: 'Cancel',
    iosFallbackButtonText: 'Use Passcode',
    allowDeviceCredential: true,
  });
  // Authentication successful
} catch (error) {
  if (error.code === ErrorCode.UserCanceled) {
    console.log('User canceled');
  } else if (error.code === ErrorCode.NotEnrolled) {
    console.log('No biometric enrolled');
  } else if (error.code === ErrorCode.Unavailable) {
    console.log('Biometric not available');
  }
}
```

### Check availability and enrollment

```typescript
const { isAvailable } = await Biometrics.isAvailable();
const { isEnrolled } = await Biometrics.isEnrolled();
const { hasDeviceCredential } = await Biometrics.hasDeviceCredential();
const { isAllowed } = await Biometrics.isAllowed(); // user granted biometric permission
const { isLockedOut } = await Biometrics.isLockedOut(); // temporarily locked after failed attempts
const { strengthLevel } = await Biometrics.getBiometricStrengthLevel(); // Android only
const { biometricType } = await Biometrics.getBiometricType(); // highest-priority type
const { types } = await Biometrics.getBiometricTypes(); // all available types
const { authenticationType } = await Biometrics.getAuthenticationType(); // Android only
```

### Other operations

```typescript
await Biometrics.cancelAuthentication(); // Android SDK 29+, iOS
await Biometrics.enroll(); // Android only
```

## Enums

- **`BiometricType`**: `Face` (`'FACE'`), `Fingerprint` (`'FINGERPRINT'`), `Iris` (`'IRIS'`), `None` (`'NONE'`)
- **`AuthenticationType`**: `Biometric` (`'BIOMETRIC'`), `DeviceCredential` (`'DEVICE_CREDENTIAL'`), `Unknown` (`'UNKNOWN'`)
- **`BiometricStrength`**: `Strong` (`'STRONG'`), `Weak` (`'WEAK'`)

## Notes

- On Web, `isAvailable()` resolves with `isAvailable: false`. All other methods are only available on Android and iOS. Guard their calls on Web, for example with `Capacitor.isNativePlatform()`.
- `allowDeviceCredential` lets users fall back to PIN/password if biometrics fail (default: `false`).
- `androidBiometricStrength` can be `Strong` or `Weak` (default: `Weak`). On Android API 28-29, it is always `Weak` when `allowDeviceCredential` is `true`.
- On iOS, the first authentication prompt will ask for biometric permission.
- `biometricType` priority: Face > Iris > Fingerprint when multiple are available.
- `isLockedOut()` reports temporary lockout after too many failed attempts; on Android lockout is only recognized after failed attempts.
- This plugin authenticates the user but does not store secrets. Pair it with the Vault or Secure Preferences plugin to store credentials behind biometric authentication.
