# Secure Storage → Capawesome Secure Preferences + SQLite

Migrate from `@ionic-enterprise/secure-storage` to `@capawesome-team/capacitor-secure-preferences` (key-value) and/or `@capawesome-team/capacitor-sqlite` (SQLite databases).

Ionic Secure Storage offered both key-value storage and SQLite database functionality. Determine which features the project uses and migrate accordingly — one or both plugins may be needed.

The public guide is [Alternative to the Ionic Secure Storage Plugin](https://capawesome.io/blog/alternative-to-ionic-secure-storage-plugin/). The API references are the [Secure Preferences](https://capawesome.io/docs/sdks/capacitor/secure-preferences.md) and [SQLite](https://capawesome.io/docs/sdks/capacitor/sqlite.md) plugin documentation.

Requirements of the Capawesome plugins:

- Capacitor 9 with version 0.5 of Secure Preferences and version 0.6 of SQLite, or Capacitor 8 with version 0.4 of Secure Preferences and version 0.5 of SQLite.
- Version 0.6 of SQLite supports Swift Package Manager only on iOS. If `ios/App/Podfile` exists, the iOS project must move to Swift Package Manager first with the `capacitor-app-spm-migration` skill.
- Secure Preferences and SQLite are two Premium SDKs. Each one that is used must be selected (Step 2 of `SKILL.md`).

## Feature Mapping

### Key-Value Storage

| Feature        | Ionic Secure Storage             | Capawesome Secure Preferences          |
| -------------- | -------------------------------- | -------------------------------------- |
| Create store   | `KeyValueStorage.create(...)`    | Not needed — ready to use immediately  |
| Set value      | `KeyValueStorage.set(key, val)`  | `SecurePreferences.set({ key, value })`|
| Get value      | `KeyValueStorage.get(key)`       | `SecurePreferences.get({ key })` → `{ value }` (`null` if the key does not exist) |
| Remove value   | `KeyValueStorage.remove(key)`    | `SecurePreferences.remove({ key })`    |
| List keys      | `KeyValueStorage.keys()`         | `SecurePreferences.keys()` → `{ keys }`|
| Clear store    | `KeyValueStorage.clear()`        | `SecurePreferences.clear()`            |

### SQLite Database

| Feature          | Ionic Secure Storage                     | Capawesome SQLite                              |
| ---------------- | ---------------------------------------- | ---------------------------------------------- |
| Open database    | `SQLite.create({ name, location })`      | `Sqlite.open({ path, encryptionKey, upgradeStatements })` → `{ databaseId }` |
| Execute SQL      | `db.executeSql(statement, values)`        | `Sqlite.execute({ databaseId, statement, values })` → `{ changes, rowId }` |
| Query data       | `db.transaction(tx => tx.executeSql(...))` | `Sqlite.query({ databaseId, statement, values })` → `{ columns, rows }` |
| Transactions     | `db.transaction(callback)`               | `Sqlite.beginTransaction({ databaseId })`, `Sqlite.commitTransaction({ databaseId })`, `Sqlite.rollbackTransaction({ databaseId })` |
| Schema migration | Manual                                   | Built-in via `upgradeStatements`               |
| Encryption       | Built-in (256-bit AES)                   | 256-bit AES via SQLCipher. Opt-in: SQLCipher must be included in the native projects, and `encryptionKey` must be passed to `Sqlite.open()`. Android and iOS only |

## Key Differences

- **No store creation for key-value**: Ionic Secure Storage requires `KeyValueStorage.create('encryption-key')`. Capawesome Secure Preferences is ready to use immediately. The encryption key is managed by the plugin (Android Keystore and iOS Keychain).
- **Object-based API**: Ionic Secure Storage uses positional arguments (`set(key, value)`). Capawesome uses objects (`set({ key, value })`).
- **String values only**: `SecurePreferences.set` stores strings. Serialize other values with `JSON.stringify` on write and `JSON.parse` on read.
- **Values stay on the device on iOS**: Version 0.5 of Secure Preferences stores values in the iOS Keychain for this device only. They are not restored on another device from a backup. The app must handle a missing value after the user moves to a new device.
- **Built-in schema migrations**: Capawesome SQLite supports `upgradeStatements` with version numbers, replacing manual `CREATE TABLE IF NOT EXISTS` patterns.
- **Promise-based queries**: Ionic Secure Storage uses callback-based transactions. Capawesome SQLite uses `async/await` throughout.
- **Rows are arrays**: `Sqlite.query()` returns `columns` (the column names) and `rows` (one array of values per row, in the order of `columns`). It does not return objects.
- **Explicit encryption opt-in**: A Capawesome SQLite database is only encrypted if SQLCipher is included and `encryptionKey` is set. See [step 2 of the SQLite migration](#2-enable-encryption).
- **Stored data is not carried over by itself**: The two plugins store data in different places and formats. See the next section.

## Choose a Data Strategy First

Ionic Secure Storage holds data on the devices of the users. Before changing any code, ask the user which strategy they want, once for the key-value data and once for the database:

- **Preserve existing data (gradual cutover).** Both plugins stay installed for a transition period. A release copies the data at runtime from the old plugin to the new one. After the users have opened that release, a later release removes Ionic Secure Storage. Choose this for data the app cannot fetch again.
- **Hard cutover (clean break).** The old data is dropped. Users start with an empty store or database. Choose this for data that the app can load again, for example a cache.

Confirm the choice. For a hard cutover, skip every step that is marked "preserve-data strategy only".

### One Package, Two Parts

The key-value API and the SQLite API come from the same package, `@ionic-enterprise/secure-storage`. The two parts can have different strategies. A part with the preserve-data strategy needs the package until its copy code is removed in a later release. These rules hold for every combination:

- **No step 1 uninstalls the package.** It is only uninstalled in the removal step of a part (step 8 for key-value, step 7 for SQLite).
- **The package stays installed as long as any source file imports it.** The removal steps check this with a search before the uninstall.
- **NEVER delete copy code to make a build pass.** Copy code that is deleted before it ran on the devices means lost data on every device.
- **NEVER uninstall the package in the same release that ships copy code.** The copy only runs on a device that opens that release.

## Step-by-Step Migration: Key-Value Storage

### 1. Install Capawesome Secure Preferences

Install the Capawesome Secure Preferences plugin using the `capacitor-plugins` skill or follow the installation instructions in the reference file `references/capawesome-secure-preferences.md` in the `capacitor-plugins` skill.

Do **not** uninstall `@ionic-enterprise/secure-storage` in this step, with either strategy. The package is uninstalled in step 8.

### 2. Migrate existing stored data (preserve-data strategy only)

> Skip this step for a hard cutover.

Copy the values once at runtime while both plugins are installed. Use the same `KeyValueStorage` calls and the same store key that the app already uses. The sketch below shows the flow:

```typescript
import { KeyValueStorage } from '@ionic-enterprise/secure-storage';
import { SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';

const MIGRATION_FLAG = 'secure-storage-key-value-migrated';

async function migrateKeyValueData(): Promise<void> {
  // 1. Skip if the copy already ran on this device.
  //    The flag lives in Secure Preferences, not in localStorage, which the system can clear.
  const { value: flag } = await SecurePreferences.get({ key: MIGRATION_FLAG });
  if (flag === 'true') {
    return;
  }

  // 2. Open the old store exactly as the app did before.
  await KeyValueStorage.create('my-secret-key');

  // 3. Copy every value that the new store does not hold yet.
  //    A value that is already in the new store is never overwritten.
  const keys = await KeyValueStorage.keys();
  for (const key of keys) {
    const { value: existingValue } = await SecurePreferences.get({ key });
    if (existingValue !== null) {
      continue;
    }
    const oldValue = await KeyValueStorage.get(key);
    if (oldValue === null || oldValue === undefined) {
      continue;
    }
    // Secure Preferences stores strings only.
    const value = typeof oldValue === 'string' ? oldValue : JSON.stringify(oldValue);
    await SecurePreferences.set({ key, value });
    // Read the value back before the old store is touched.
    const { value: copiedValue } = await SecurePreferences.get({ key });
    if (copiedValue !== value) {
      throw new Error(`The value of "${key}" was not copied.`);
    }
  }

  // 4. Empty the old store. A later run then finds nothing to copy.
  await KeyValueStorage.clear();

  // 5. Mark the copy complete.
  await SecurePreferences.set({ key: MIGRATION_FLAG, value: 'true' });
}
```

Keep this order: copy, read back, empty the old store, set the flag. It makes a second run harmless:

- A crash during the copy leaves the old store untouched. The next run copies the values that are still missing.
- A crash after `KeyValueStorage.clear()` leaves no flag. The next run finds an empty old store, copies nothing, and sets the flag.
- If the flag is lost later, for example because the app calls `SecurePreferences.clear()` on a sign-out, the next run also finds an empty old store. No old value comes back.

Rules for the call:

- Run `migrateKeyValueData()` early at app start and wait for it, before any code reads from or writes to Secure Preferences.
- If it rejects, do not go on to code that uses Secure Preferences in this app start. It runs again at the next app start. Ask the user what the app should show in that case, for example a retry screen.
- The flag is a normal entry of the store. Code that lists all keys with `SecurePreferences.keys()` sees `secure-storage-key-value-migrated` and must skip it.

Ask the user to test the copy on a real Android and a real iOS device before the release: install the current store version of the app, store data in it, update to the new build, and check that every value reads back the same as before. After the copy, the values only exist in the new store.

### 3. Remove store creation

```diff
-import { KeyValueStorage } from '@ionic-enterprise/secure-storage';
-
-await KeyValueStorage.create('my-secret-key');
+import { SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';
+
+// No store creation needed — ready to use immediately
```

For the preserve-data strategy, the `create` call stays inside `migrateKeyValueData()` only.

### 4. Replace set

**Before:**

```typescript
import { KeyValueStorage } from '@ionic-enterprise/secure-storage';

await KeyValueStorage.set('username', 'john_doe');
```

**After:**

```typescript
import { SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';

await SecurePreferences.set({ key: 'username', value: 'john_doe' });
```

### 5. Replace get

**Before:**

```typescript
import { KeyValueStorage } from '@ionic-enterprise/secure-storage';

const value = await KeyValueStorage.get('username');
```

**After:**

```typescript
import { SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';

const { value } = await SecurePreferences.get({ key: 'username' });
```

`value` is `null` if the key does not exist.

### 6. Replace remove and keys

**Before:**

```typescript
import { KeyValueStorage } from '@ionic-enterprise/secure-storage';

await KeyValueStorage.remove('username');
const keys = await KeyValueStorage.keys();
```

**After:**

```typescript
import { SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';

await SecurePreferences.remove({ key: 'username' });
const { keys } = await SecurePreferences.keys();
```

### 7. Replace clear

**Before:**

```typescript
import { KeyValueStorage } from '@ionic-enterprise/secure-storage';

await KeyValueStorage.clear();
```

**After:**

```typescript
import { SecurePreferences } from '@capawesome-team/capacitor-secure-preferences';

await SecurePreferences.clear();
```

### 8. Remove Ionic Secure Storage

The package serves the key-value part and the SQLite part. Uninstall it only when no source file imports it any more. This search shows the imports that are left. Run it in the project root:

```bash
grep -rn "@ionic-enterprise/secure-storage" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --exclude-dir=node_modules --exclude-dir=android --exclude-dir=ios .
```

**Hard cutover.** Run the search now.

- No match: uninstall the package.

  ```bash
  npm uninstall @ionic-enterprise/secure-storage
  npx cap sync
  ```

- A match that imports `KeyValueStorage`: steps 3 to 7 are not finished for that file. Finish them and search again.
- A match that imports `SQLite` or `SQLiteObject`: the SQLite part still uses the package, in its app code or in its copy code. Keep the package and do not touch that code. The package is uninstalled in step 7 of the SQLite migration.

**Preserve data.** Do not uninstall the package now. The release that ships `migrateKeyValueData()` needs it. The removal belongs to a later release, and the user decides when:

1. Tell the user: every device that never opens a release with the copy code loses its stored key-value data once the copy code or the old plugin is removed. The agent cannot measure how many devices have run the copy. The user decides when to remove them, for example after a minimum-version check has forced all users onto the transition release.
2. Stop here. Do the next two points only when the user asks for the removal, and never in the release that first ships the copy code.
3. Delete `migrateKeyValueData()`, its call, and its imports.
4. Run the search. No match: uninstall the package with the two commands above. A match: the SQLite part still needs the package. Keep it. It is uninstalled in step 7 of the SQLite migration.

## Step-by-Step Migration: SQLite Database

### 1. Install Capawesome SQLite

Install the Capawesome SQLite plugin using the `capacitor-plugins` skill or follow the installation instructions in the reference file `references/capawesome-sqlite.md` in the `capacitor-plugins` skill.

Do **not** uninstall `@ionic-enterprise/secure-storage` in this step, with either strategy. The package is uninstalled in step 7.

### 2. Enable encryption

Ionic Secure Storage encrypts its database. To keep the data encrypted, SQLCipher must be included in the native projects. The exact changes are in `references/capawesome-sqlite.md` of the `capacitor-plugins` skill and in the [Encryption](https://capawesome.io/docs/sdks/capacitor/sqlite.md#encryption) section of the plugin documentation. In short:

- **Android**: set `capawesomeCapacitorSqliteIncludeSqlcipher = true` in the `ext` block of `android/variables.gradle`.
- **iOS with CocoaPods** (`ios/App/Podfile` exists), only with version 0.5 of the plugin: add the `CapawesomeTeamCapacitorSqlite/SQLCipher` pod under the comment `# Add your Pods here`. Version 0.6 has no pods. With version 0.6, move the iOS project to Swift Package Manager first with the `capacitor-app-spm-migration` skill, then use the next point.
- **iOS with Swift Package Manager**: enable the `SQLCipher` package trait for `@capawesome-team/capacitor-sqlite` and set `experimental.ios.spm.swiftToolsVersion` to `'6.1'` in the Capacitor config. Package traits need that setting. This needs Capacitor CLI 8.3.0 or later and Xcode 16.3 or later. The Capacitor documentation warns that a Swift tools version of 6.0 or higher is not officially supported yet, so ask the user to test the iOS app after this change. Merge these keys into the existing config:

  ```json
  {
    "experimental": {
      "ios": {
        "spm": {
          "swiftToolsVersion": "6.1",
          "packageTraits": {
            "@capawesome-team/capacitor-sqlite": ["SQLCipher"]
          }
        }
      }
    }
  }
  ```

Tell the user two things about SQLCipher: its license asks for the copyright notice in a place that users of the app can reach, and encryption can fall under export rules. Both are described in the plugin documentation.

Encryption is only available on Android and iOS. On the web and on Electron, the database is not encrypted.

Do not hard-code the encryption key. Use the key that the app already used with Ionic Secure Storage, from the place where the app keeps it. If the app has no safe place for it, store it with `@capawesome-team/capacitor-secure-preferences`.

### 3. Replace database opening

**Before:**

```typescript
import { SQLite } from '@ionic-enterprise/secure-storage';

const db = await SQLite.create({
  name: 'database.db',
  location: 'default',
});
await db.executeSql(
  'CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, email TEXT)',
  []
);
```

**After:**

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

const { databaseId } = await Sqlite.open({
  path: 'database.db',
  encryptionKey,
  upgradeStatements: [
    {
      version: 1,
      statements: [
        'CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, email TEXT)',
      ],
    },
  ],
});
```

Keep the same schema. Put every later schema change into a new `upgradeStatements` entry with the next `version` number. Keep `databaseId` and pass it to every later call. Close the database with `Sqlite.close({ databaseId })` where the old code closed it.

For the preserve-data strategy with a runtime copy (step 6), change two things in this call:

- Give the new database another file name than the old one, for example `database-v2.db`. Both files then never collide.
- Add a table for the flag of the copy to the statements of `version: 1`:

  ```diff
         statements: [
           'CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, email TEXT)',
  +        'CREATE TABLE IF NOT EXISTS data_migrations (name TEXT PRIMARY KEY)',
         ],
  ```

### 4. Replace SQL execution

**Before:**

```typescript
import { SQLiteObject } from '@ionic-enterprise/secure-storage';

await db.executeSql('INSERT INTO users (name, email) VALUES (?, ?)', [name, email]);
```

**After:**

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

await Sqlite.execute({
  databaseId,
  statement: 'INSERT INTO users (name, email) VALUES (?, ?)',
  values: [name, email],
});
```

`Sqlite.execute()` runs one statement per call. It returns `changes` (the number of changed rows) and `rowId` (the ID of the last inserted row).

A transaction of the old code becomes:

```typescript
await Sqlite.beginTransaction({ databaseId });
try {
  await Sqlite.execute({ databaseId, statement: 'INSERT INTO users (name, email) VALUES (?, ?)', values: [name, email] });
  await Sqlite.commitTransaction({ databaseId });
} catch (error) {
  await Sqlite.rollbackTransaction({ databaseId });
  throw error;
}
```

### 5. Replace queries

**Before:**

```typescript
import { SQLiteObject } from '@ionic-enterprise/secure-storage';

const result = await new Promise((resolve) => {
  db.transaction((tx) => {
    tx.executeSql('SELECT * FROM users WHERE name LIKE ?', ['%John%'], (tx, result) => {
      resolve(result.rows);
    });
  });
});
```

**After:**

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

const result = await Sqlite.query({
  databaseId,
  statement: 'SELECT * FROM users WHERE name LIKE ?',
  values: ['%John%'],
});
// result.columns: ['id', 'name', 'email']
// result.rows: [[1, 'John Doe', 'john@example.com']]
const users = result.rows.map((row) =>
  Object.fromEntries(row.map((value, index) => [result.columns[index], value])),
);
```

Code that read a column from a row object of the old result now reads it from an entry of `users`, for example `users[0].name`.

### 6. Migrate existing stored data (preserve-data strategy only)

> Skip this step for a hard cutover.

There is no converter between the two plugins. Copy the rows once at runtime while both plugins are installed. The flag of the copy is a row in the new database. It is written in the same transaction as the copied rows, so the flag exists exactly when the copy is complete. Do not keep the flag in `localStorage`, which the system can clear.

The sketch below shows the flow for one table. `readAllUsersFromOldDatabase()` stands for the code that opens the old database with `SQLite.create(...)` and reads the rows, exactly as the app did before:

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

const MIGRATION_NAME = 'secure-storage-sqlite-copy';

// `databaseId` comes from `Sqlite.open(...)` of step 3.
async function migrateDatabase(databaseId: string): Promise<void> {
  // 1. Skip if the copy is already committed in the new database.
  const flag = await Sqlite.query({
    databaseId,
    statement: 'SELECT name FROM data_migrations WHERE name = ?',
    values: [MIGRATION_NAME],
  });
  if (flag.rows.length > 0) {
    return;
  }

  // 2. Read all rows from the old database.
  const oldUsers = await readAllUsersFromOldDatabase();

  // 3. Write the rows and the flag in one transaction.
  await Sqlite.beginTransaction({ databaseId });
  try {
    for (const user of oldUsers) {
      await Sqlite.execute({
        databaseId,
        statement: 'INSERT INTO users (id, name, email) VALUES (?, ?, ?)',
        values: [user.id, user.name, user.email],
      });
    }
    await Sqlite.execute({
      databaseId,
      statement: 'INSERT INTO data_migrations (name) VALUES (?)',
      values: [MIGRATION_NAME],
    });
    await Sqlite.commitTransaction({ databaseId });
  } catch (error) {
    await Sqlite.rollbackTransaction({ databaseId });
    throw error;
  }
}
```

Copy **all** tables of the app inside the one transaction of point 3, and keep the primary keys of the rows. This makes a second run harmless:

- A crash or an error before the commit leaves no copied row and no flag. The next run starts from the same state as the first one.
- After the commit, the flag row is there, and the copy never runs again. A cleared web storage changes nothing, because the flag is in the database.
- The old database is only read. It is never changed or deleted by the copy.

Rules for the call:

- Run `migrateDatabase()` early at app start and wait for it, right after `Sqlite.open(...)` and before any other code reads from or writes to the new database.
- If it rejects, do not go on to code that uses the new database in this app start. Rows that the app writes before the copy can collide with the copied rows. It runs again at the next app start. Ask the user what the app should show in that case, for example a retry screen.

Ask the user to test the copy on a real Android and a real iOS device with a database from the current store version of the app, before the release.

The SQLite plugin documentation names a second way: a database that Ionic Secure Storage created can generally be opened by the Capawesome plugin with the same encryption key, because both use SQLCipher. Use this way only if the user has verified it with a real database of the app on both platforms. `path` then points to the old database file. It takes a file name, or a file URI on Android and a file URL on iOS. With this way there is no copy code and no flag. The app keeps using the old database file, which stays on the device when the package is uninstalled. In step 7, follow the hard cutover branch.

### 7. Remove Ionic Secure Storage

The package serves the SQLite part and the key-value part. Uninstall it only when no source file imports it any more. This search shows the imports that are left. Run it in the project root:

```bash
grep -rn "@ionic-enterprise/secure-storage" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --exclude-dir=node_modules --exclude-dir=android --exclude-dir=ios .
```

**Hard cutover.** Run the search now.

- No match: uninstall the package.

  ```bash
  npm uninstall @ionic-enterprise/secure-storage
  npx cap sync
  ```

- A match that imports `SQLite` or `SQLiteObject`: steps 3 to 5 are not finished for that file. Finish them and search again.
- A match that imports `KeyValueStorage`: the key-value part still uses the package, in its app code or in `migrateKeyValueData()`. Keep the package and do not touch that code. The package is uninstalled in step 8 of the key-value migration.

**Preserve data.** Do not uninstall the package now. The release that ships `migrateDatabase()` needs it. The removal belongs to a later release, and the user decides when:

1. Tell the user: every device that never opens a release with the copy code loses its stored database once the copy code or the old plugin is removed. The agent cannot measure how many devices have run the copy. The user decides when to remove them, for example after a minimum-version check has forced all users onto the transition release.
2. Stop here. Do the next two points only when the user asks for the removal, and never in the release that first ships the copy code.
3. Delete `migrateDatabase()`, the code that reads the old database, their calls, and their imports. Keep the `data_migrations` table.
4. Run the search. No match: uninstall the package with the two commands above. A match: the key-value part still needs the package. Keep it. It is uninstalled in step 8 of the key-value migration.
