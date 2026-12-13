# SQLite

Capacitor plugin for native SQLite databases with optional encryption via SQLCipher.

**Package:** `@capacitor-community/sqlite`

**Platforms:** Android, iOS, Web
**Documentation:** https://github.com/capacitor-community/sqlite

## Installation

On iOS, version 9 of this plugin supports Swift Package Manager only. It does not support CocoaPods. If `ios/App/Podfile` exists, the project must move to Swift Package Manager first. Use the skill `capacitor-app-spm-migration` for that, then install this plugin. In a project with CocoaPods, `npx cap sync ios` fails because the plugin has no podspec.

```bash
npm install @capacitor-community/sqlite@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`.

For **Web** support, also install these two exact versions:

```bash
npm install --save-exact jeep-sqlite@2.8.0 sql.js@1.11.0
```

Then copy `node_modules/sql.js/dist/sql-wasm.wasm` to your app's assets folder:
- **Angular:** `src/assets/`
- **Vue/React:** `public/assets/`

The file `sql-wasm.wasm` must come from `sql.js` 1.11.0, the version that `jeep-sqlite` 2.8.0 is built with. A file from `sql.js` 1.13.0 or newer does not work. It fails with an error like `function import requires a callable`.

## Configuration

Add plugin configuration to `capacitor.config.ts`:

```typescript
plugins: {
  CapacitorSQLite: {
    iosDatabaseLocation: 'Library/CapacitorDatabase',
    iosExcludeFromBackup: false,
    iosIsEncryption: true,
    iosKeychainPrefix: 'your-app-prefix',
    iosBiometric: {
      biometricAuth: false,
      biometricTitle: 'Biometric login for capacitor sqlite',
    },
    androidIsEncryption: true,
    androidBiometric: {
      biometricAuth: false,
      biometricTitle: 'Biometric login for capacitor sqlite',
      biometricSubTitle: 'Log in using your biometric',
    },
  },
}
```

- `iosExcludeFromBackup` (boolean, default `false`): iOS only. With `false`, the folder of `iosDatabaseLocation` is part of iCloud and computer backups. Set it to `true` to keep the databases out of backups. The option only applies to a subfolder such as `Library/CapacitorDatabase`.

### Android

In `android/app/src/main/AndroidManifest.xml`, set on the `<application>` element:

```xml
<application
  android:allowBackup="false"
  android:fullBackupContent="false"
  android:dataExtractionRules="@xml/data_extraction_rules"
```

Create `android/app/src/main/res/xml/data_extraction_rules.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<data-extraction-rules>
    <cloud-backup>
      <exclude domain="root" />
      <exclude domain="database" />
      <exclude domain="sharedpref" />
      <exclude domain="external" />
    </cloud-backup>
    <device-transfer>
      <exclude domain="root" />
      <exclude domain="database" />
      <exclude domain="sharedpref" />
      <exclude domain="external" />
    </device-transfer>
</data-extraction-rules>
```

If you encounter `x files found with path 'build-data.properties'`, add to `android/app/build.gradle`:

```groovy
packagingOptions {
    exclude 'build-data.properties'
}
```

### iOS

No additional steps required. The project must use Swift Package Manager, see "Installation".

## Usage

```typescript
import { CapacitorSQLite, SQLiteConnection, SQLiteDBConnection } from '@capacitor-community/sqlite';

const sqlite = new SQLiteConnection(CapacitorSQLite);

// Create and open a connection
const db: SQLiteDBConnection = await sqlite.createConnection('mydb', false, 'no-encryption', 1, false);
await db.open();

// Execute SQL
await db.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)');

// Run a parameterized statement
await db.run('INSERT INTO users (name) VALUES (?)', ['Alice']);

// Query
const result = await db.query('SELECT * FROM users');
console.log(result.values);

// Close connection
await db.close();
await sqlite.closeConnection('mydb', false);
```

## Notes

- Uses SQLCipher for encryption on native platforms (even for unencrypted databases). This is subject to encryption export regulations.
- Web support is backed by `jeep-sqlite` (using `sql.js` and IndexedDB). Encrypted databases are not supported on Web.
- Supports database import/export via JSON, upgrade statements, and biometric authentication.
- Supports both read-write and read-only connections (read-only not available on Web).
- Supports transactions via `beginTransaction()`, `commitTransaction()`, and `rollbackTransaction()`.
- On iOS, the methods that read the encryption secret, for example `isSecretStored()`, reject while the Keychain cannot be read, for example while the device is locked.
- On Electron, `setEncryptionSecret()` and `changeEncryptionSecret()` resolve when the encrypted databases in the database folder use the new passphrase and the passphrase is saved. They reject when a database in this folder is encrypted with another passphrase. The saved passphrase then stays as it was.
- On Electron, `clearEncryptionSecret()` only removes the saved passphrase, as on Android and iOS. It does not decrypt the databases. Call `setEncryptionSecret()` with the same passphrase to open them again.
- On Electron, the plugin requires `electron-json-storage` 4.6.0 or newer in the `electron` folder of the app.
