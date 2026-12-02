# Secure Preferences

Securely store key/value pairs such as passwords, tokens, or other sensitive information using the Android Keystore and iOS Keychain.

**Package:** `@capawesome-team/capacitor-secure-preferences`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/secure-preferences/
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-secure-preferences
npx cap sync
```

## Configuration

### Android

#### Backup Rules (optional)

No backup rule is required. The encryption key in the Android Keystore is never backed up. The encrypted values are part of Android Auto Backup by default, but they are unusable on another device without the key. Only add the rules below if the preferences file (`CAPAWESOME_SECURE_PREFERENCES.xml`) must stay out of the backup. If the app already has backup rule files, add the `<exclude>` line to them instead of creating new files.

For Android 11 and lower, add the `android:fullBackupContent` attribute to the `<application>` tag in `android/app/src/main/AndroidManifest.xml`:

```xml
<application
  android:fullBackupContent="@xml/full_backup_content">
</application>
```

Create `android/app/src/main/res/xml/full_backup_content.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<full-backup-content>
  <include domain="sharedpref" path="."/>
  <exclude domain="sharedpref" path="CAPAWESOME_SECURE_PREFERENCES.xml"/>
</full-backup-content>
```

For Android 12 and higher, add the `android:dataExtractionRules` attribute to the `<application>` tag in `android/app/src/main/AndroidManifest.xml`:

```xml
<application
  android:dataExtractionRules="@xml/data_extraction_rules">
</application>
```

Create `android/app/src/main/res/xml/data_extraction_rules.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<data-extraction-rules>
 <cloud-backup>
   <include domain="sharedpref" path="."/>
   <exclude domain="sharedpref" path="CAPAWESOME_SECURE_PREFERENCES.xml"/>
 </cloud-backup>
</data-extraction-rules>
```

#### Proguard

If using Proguard, add to `android/app/proguard-rules.pro`:

```
-keep class io.capawesome.capacitorjs.plugins.** { *; }
```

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
- On iOS, the values are stored as Keychain items. They are not synced to iCloud.
- `ErrorCode` values: `DECRYPTION_FAILED`, `KEY_INVALIDATED` (both Android only, since 0.4.0).
- On Android an uninstall removes all values. On iOS Keychain items survive an uninstall. To start empty after a reinstall, keep a marker with `@capacitor/preferences` and call `clear()` on the first launch when the marker is missing.
- Compatible with the Biometrics and SQLite plugins.
- To gate stored values behind biometric, device-passcode, or app-passcode authentication, use the Vault plugin (`references/capawesome-vault.md`) instead.
