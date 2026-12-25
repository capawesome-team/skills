# Secure Preferences

Securely store key/value pairs such as passwords, tokens, or other sensitive information using the Android Keystore and iOS Keychain.

**Package:** `@capawesome-team/capacitor-secure-preferences`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/secure-preferences.md
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-secure-preferences@0.5
npx cap sync
```

This installs version 0.5, the version for Capacitor 9. In a Capacitor 8 project, use `@0.4`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Android

#### Backup Rules (optional)

No backup rule is required. The encryption key in the Android Keystore is never backed up. The encrypted values are part of Android Auto Backup by default, but they are unusable on another device without the key.

If the preferences file (`CAPAWESOME_SECURE_PREFERENCES.xml`) must stay out of the backup, add one `<exclude domain="sharedpref" path="CAPAWESOME_SECURE_PREFERENCES.xml"/>` line to the backup rule files that the app already has. Never add an `<include>` line for this. One `<include>` line ends the default rule that backs up all files of the app. If the app has no backup rule files, tell the user and follow the [Android documentation](https://developer.android.com/identity/data/autobackup#IncludingFiles).

## Usage

### Store and retrieve a value

```typescript
import { SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';

await SecurePreferences.set({
  key: 'password',
  value: '123456',
});

const { value } = await SecurePreferences.get({
  key: 'password',
});
console.log(value);
```

### List keys and remove values

```typescript
import { SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';

const { keys } = await SecurePreferences.keys();
console.log(keys);

await SecurePreferences.remove({ key: 'password' });

await SecurePreferences.clear();
```

### Handle unreadable values (Android)

```typescript
import { ErrorCode, SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';

try {
  const { value } = await SecurePreferences.get({ key: 'refreshToken' });
} catch (error) {
  if (error.code === ErrorCode.DecryptionFailed) {
    // The value is unreadable. Remove it.
    await SecurePreferences.remove({ key: 'refreshToken' });
  } else if (error.code === ErrorCode.KeyInvalidated) {
    // All values are lost. Reset the store.
    await SecurePreferences.clear();
  } else {
    throw error;
  }
}
```

## Notes

- On Web, values are stored unencrypted in `localStorage`. This is for development purposes only and should not be used in production.
- On Android, the encryption key is stored in the Android Keystore and the encrypted values in a `SharedPreferences` file (`CAPAWESOME_SECURE_PREFERENCES.xml`).
- On iOS, the values are stored as Keychain items with the accessibility `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`. They are not synced to iCloud and they stay on the device. A backup does not restore them on another device, so the app must handle a missing value after the user moves to a new device. A value that a version before 0.5.0 stored can still be restored on another device until it is set again.
- On iOS, the values can only be read while the device is unlocked. On a locked device, `get(...)` rejects with the Keychain error. A `null` value means that the key does not exist.
- `ErrorCode` values: `DECRYPTION_FAILED`, `KEY_INVALIDATED` (both Android only, since 0.4.0).
- On Android an uninstall removes all values. On iOS Keychain items survive an uninstall. To start empty after a reinstall, keep a marker with `@capacitor/preferences` and call `clear()` on the first launch when the marker is missing.
- Compatible with the Biometrics and SQLite plugins.
- To gate stored values behind biometric, device-passcode, or app-passcode authentication, use the Vault plugin (`references/capawesome-vault.md`) instead.
