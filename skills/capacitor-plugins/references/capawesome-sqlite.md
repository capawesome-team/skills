# SQLite

Access SQLite databases with support for encryption, transactions, schema migrations, and ORM integration.

**Package:** `@capawesome-team/capacitor-sqlite`
**Platforms:** Android, iOS, Web, Electron
**Documentation:** https://capawesome.io/docs/sdks/capacitor/sqlite/
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-sqlite @sqlite.org/sqlite-wasm@3.51.2-build2
npx cap sync
```

Keep the exact version of `@sqlite.org/sqlite-wasm`. Version 0.5 and older of the plugin declare `>=3.51.2-build2`. npm treats every build of this package as a prerelease, so a newer build such as `3.54.1-build1` does not match this range and the install stops with `ERESOLVE`. Version 0.6 accepts every version, so the exact version fits it as well. The package is only used on the Web.

The command installs the newest version of the plugin. Version 0.6 and newer need Capacitor 9. In a Capacitor 8 project, install version 0.5 instead:

```bash
npm install @capawesome-team/capacitor-sqlite@0.5 @sqlite.org/sqlite-wasm@3.51.2-build2
```

## Plugin Version

The native setup depends on the version of the plugin. After the install, read the `version` field of `node_modules/@capawesome-team/capacitor-sqlite/package.json`.

| Plugin version | Capacitor version | Bundled SQLite on Android | iOS dependency manager | ProGuard rule |
| -------------- | ----------------- | ------------------------- | ---------------------- | ------------- |
| 0.6 and newer  | 9                 | AndroidX SQLite           | Swift Package Manager only | Ships with the plugin |
| 0.5            | 8                 | requery/sqlite-android    | CocoaPods or Swift Package Manager | Added by the app |

A section below that names a version applies only to that version. A section without a version applies to both. Version 0.6 is built for Capacitor 9, so the warning of Step 5 in `SKILL.md` about plugins without a release for Capacitor 9 does not apply to it. If the project moves from version 0.5 to 0.6, read "Upgrade from 0.5 to 0.6" at the end of this file.

## Configuration

Two choices decide the native setup. Ask the user one question at a time:

1. Is database encryption needed? (yes/no). Encryption uses SQLCipher and is only available on Android and iOS.
2. If no encryption: should the app bundle its own SQLite version instead of the system one? (yes/no). A bundled version is newer and the same on all devices.

Encryption and the bundled SQLite version cannot be combined on either platform. SQLCipher already bundles its own SQLite version.

**SQLCipher notices.** When SQLCipher is used, tell the user both points:

- The user is responsible for compliance with all export, re-export and import restrictions in all applicable countries. See https://discuss.zetetic.net/t/export-requirements-for-applications-using-sqlcipher/47.
- The SQLCipher Community Edition license requires that the SQLCipher copyright notice and license text are shown in a place the app user can reach, for example an "About" or "Licensing" screen. See https://www.zetetic.net/sqlcipher/license/.

### Android

#### Encryption

To use encryption, set `capawesomeCapacitorSqliteIncludeSqlcipher` to `true` in `android/variables.gradle`:

```diff
 ext {
+  capawesomeCapacitorSqliteIncludeSqlcipher = true // Default: false
 }
```

With version 0.6 and newer, this variable alone decides whether the plugin uses SQLCipher. Without it, `open(...)` with an `encryptionKey` and `changeEncryptionKey(...)` reject with a message that names the variable.

#### Bundled SQLite

By default the plugin uses the system SQLite version of the device.

**Version 0.6 and newer.** To bundle [AndroidX SQLite](https://developer.android.com/jetpack/androidx/releases/sqlite) (`androidx.sqlite:sqlite-bundled`) instead, set `capawesomeCapacitorSqliteIncludeBundledSqlite` to `true` in `android/variables.gradle`. No extra repository is needed:

```diff
 ext {
+  capawesomeCapacitorSqliteIncludeBundledSqlite = true // Default: false
 }
```

The build fails as long as the old variable `capawesomeCapacitorSqliteIncludeRequery` is set. Rename it.

**Version 0.5.** To bundle [requery/sqlite-android](https://github.com/requery/sqlite-android) instead, set `capawesomeCapacitorSqliteIncludeRequery` to `true` in `android/variables.gradle`:

```diff
 ext {
+  capawesomeCapacitorSqliteIncludeRequery = true // Default: false
 }
```

With version 0.5, also add the JitPack repository to the `repositories` block of `android/app/build.gradle`. Keep the lines that the block already holds:

```diff
 repositories {
+    maven { url 'https://jitpack.io' }
 }
```

#### Custom Extensions (optional)

App-bundled SQLite extensions are loaded with the `androidExtensions` option of `open(...)`. This needs the bundled SQLite backend (see Bundled SQLite), because the system SQLite cannot load extensions. The extension libraries (`.so` files) must be bundled with the app for each supported ABI. The `name` of an extension resolves to the native library, e.g. `sqlite_tokenizer_ar` resolves to `libsqlite_tokenizer_ar.so`.

With version 0.6 and newer, `open(...)` rejects with a message that names the variable if `androidExtensions` is set and the bundled SQLite is not enabled, or SQLCipher is enabled. It also rejects if the list names the same library more than once.

#### Proguard

**Version 0.6 and newer.** The plugin ships its rules. Add nothing to `android/app/proguard-rules.pro`.

**Version 0.5.** If the release build runs R8 (`minifyEnabled true` in `android/app/build.gradle`), add to `android/app/proguard-rules.pro`:

```
-keep class io.capawesome.capacitorjs.plugins.** { *; }
```

#### Variables

Optional variables in `android/variables.gradle`:

| Variable | Library | Default in 0.6 | Default in 0.5 |
| -------- | ------- | -------------- | -------------- |
| `$androidxSqliteVersion` | `androidx.sqlite:sqlite`, and in 0.6 also `androidx.sqlite:sqlite-bundled` | `2.7.1` | `2.6.2` |
| `$androidxSqliteFrameworkAndroidVersion` | `androidx.sqlite:sqlite-framework-android` | `2.7.1` | `2.6.2` |
| `$netZeteticSqlcipherVersion` | `net.zetetic:sqlcipher-android` | Not read | `4.12.0` |
| `$requeryVersion` | `com.github.requery:sqlite-android` | Not read | `3.49.0` |

### iOS

Check which dependency manager the project uses. If `ios/App/Podfile` exists, the project uses CocoaPods. Otherwise it uses Swift Package Manager.

Version 0.6 and newer support Swift Package Manager only. Do this check right after the install. If `ios/App/Podfile` exists, finish the Android and Web setup, skip Step 9 of `SKILL.md`, and tell the user that the iOS project must move to Swift Package Manager with the `capacitor-app-spm-migration` skill before the next `npx cap sync`. After the move, follow Swift Package Manager below.

#### CocoaPods

This section applies to version 0.5 only. Add the `Plain` pod to `ios/App/Podfile` under the comment `# Add your Pods here`. Never add it inside `def capacitor_pods`:

```diff
 target 'App' do
   capacitor_pods
   # Add your Pods here
+  pod 'CapawesomeTeamCapacitorSqlite/Plain', :path => '../../node_modules/@capawesome-team/capacitor-sqlite'
 end
```

For encryption, add the `SQLCipher` pod instead of the `Plain` pod:

```diff
 target 'App' do
   capacitor_pods
   # Add your Pods here
+  pod 'CapawesomeTeamCapacitorSqlite/SQLCipher', :path => '../../node_modules/@capawesome-team/capacitor-sqlite'
 end
```

#### Swift Package Manager

No additional setup is required for the default, which is the system SQLite version of iOS.

To bundle a newer SQLite version ([CSQLite](https://github.com/stephencelis/CSQLite) with FTS5 enabled), enable the `BundledSQLite` package trait in `capacitor.config.json` (or the same keys in `capacitor.config.ts`):

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "swiftToolsVersion": "6.1",
        "packageTraits": {
          "@capawesome-team/capacitor-sqlite": ["BundledSQLite"]
        }
      }
    }
  }
}
```

For encryption, enable the `SQLCipher` package trait instead. It cannot be combined with `BundledSQLite`:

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

SPM trait support requires Capacitor CLI 8.3.0+ and Xcode 16.3+ (Swift 6.1+). After a change of the package traits, run `npx cap sync ios`. If the change has no effect, Xcode must resolve the packages again and the build folder must be cleaned. Check the active SQLite version with `getVersion()`.

#### Custom Extensions (optional)

iOS cannot load SQLite extensions at runtime. An extension must be linked statically into the app and registered at startup with `sqlite3_auto_extension(...)` before any database is opened. The setup needs Xcode (a per-file compiler flag `-DSQLITE_CORE` and a bridging header). Follow the "Custom Extensions" section of the documentation and ask the user to do the Xcode steps.

### Web

The plugin uses the `@sqlite.org/sqlite-wasm` package. By default databases are stored through the `opfs` VFS. It needs a cross-origin isolated page, so the server must send the COOP/COEP headers shown below, in development and in production. If the server cannot send them, see "Can I use the plugin on the web without the COOP/COEP headers?" in the documentation.

#### Angular

If `angular.json` exists, copy the SQLite WASM module to the assets folder and set the headers for the dev server:

```diff
 {
   "projects": {
     "your-app-name": {
       "architect": {
         "build": {
           "options": {
             "assets": [
+              {
+                "glob": "**/*",
+                "input": "node_modules/@sqlite.org/sqlite-wasm/dist/",
+                "output": "/assets/sqlite-wasm/"
+              }
             ]
           }
         },
         "serve": {
+          "options": {
+            "headers": {
+              "Cross-Origin-Embedder-Policy": "require-corp",
+              "Cross-Origin-Opener-Policy": "same-origin"
+            }
+          }
         }
       }
     }
   }
 }
```

Then initialize the SQLite WASM module before the plugin is used, for example in `src/main.ts`:

```typescript
import { Capacitor } from '@capacitor/core';
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

const initialize = async () => {
  if (Capacitor.getPlatform() === 'web') {
    await Sqlite.initialize({
      worker: new Worker('/assets/sqlite-wasm/sqlite3-worker1.mjs', { type: 'module' }),
    });
  }
};
```

#### Vite

If `vite.config.ts` exists, add this configuration:

```typescript
import { defineConfig } from 'vite';

export default defineConfig({
  optimizeDeps: {
    exclude: ['@sqlite.org/sqlite-wasm'],
  },
  server: {
    headers: {
      'Cross-Origin-Embedder-Policy': 'require-corp',
      'Cross-Origin-Opener-Policy': 'same-origin',
    },
  },
});
```

#### Data persistence

On the Web the database lives in the Origin Private File System, and the browser may evict it. Safari deletes it after seven days without user interaction when the app runs in a browser tab. To lower the risk, call `navigator.storage.persist()` at a moment of real user engagement, such as after sign-in, and not on the first page load.

### Electron

Electron is only supported through the Capacitor Electron platform (`@capawesome/capacitor-electron`). Other Electron integrations are not supported.

```bash
npm install @capawesome/capacitor-electron
npx cap add @capawesome/capacitor-electron
cd electron && npm install && cd ..
```

The plugin uses the Node.js `node:sqlite` module. It requires Node.js 22.20 or later (Electron 39+). Databases are stored in the `userData` directory of Electron by default. A `path` with a subfolder (`app/mydb.db`) or an absolute path also works.

## Usage

### Open a database with migrations

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

const { databaseId } = await Sqlite.open({
  path: 'mydb.sqlite3',
  encryptionKey: 'secret', // Android and iOS only. Store the key with the Secure Preferences plugin.
  readOnly: false,
  upgradeStatements: [
    {
      version: 1,
      statements: [
        'CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT, age INTEGER)',
      ],
    },
    {
      version: 2,
      statements: ['ALTER TABLE users ADD COLUMN email TEXT'],
    },
  ],
  version: 2,
});
```

### Execute and query

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

await Sqlite.execute({
  databaseId,
  statement: 'INSERT INTO users (name, age) VALUES (?, ?)',
  values: ['Alice', 30],
});

const result = await Sqlite.query({
  databaseId,
  statement: 'SELECT * FROM users WHERE age > ?',
  values: [25],
});
console.log(result.columns);
console.log(result.rows);
```

### Transactions

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

await Sqlite.beginTransaction({ databaseId });
await Sqlite.execute({ databaseId, statement: 'INSERT INTO users (name, age) VALUES (?, ?)', values: ['Alice', 30] });
await Sqlite.execute({ databaseId, statement: 'INSERT INTO users (name, age) VALUES (?, ?)', values: ['Bob', 25] });
await Sqlite.commitTransaction({ databaseId });
```

### Close, change the key, and maintain

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

// Android and iOS only. Open the database with the current key first.
await Sqlite.changeEncryptionKey({ databaseId, encryptionKey: 'new-secret' });

const { version } = await Sqlite.getVersion(); // Version of the SQLite library in use
await Sqlite.vacuum({ databaseId }); // Rebuild the database file to reclaim space
await Sqlite.close({ databaseId });
```

### Handle errors

```typescript
import { Sqlite } from '@capawesome-team/capacitor-sqlite';

try {
  await Sqlite.open({ path: '/invalid/path/to.db' });
} catch (error) {
  // `error.data.sqliteCode` holds the SQLite result code, e.g. 14 for SQLITE_CANTOPEN.
  console.error(error.message, error.data?.sqliteCode);
}
```

## Notes

- Supports ORM integration with Drizzle (`@capawesome/capacitor-sqlite-drizzle`), Kysely (`@capawesome/capacitor-sqlite-kysely`), and TypeORM.
- Includes a built-in key-value store via `SqliteKeyValueStore` class.
- Supported data types: `NULL`, `INTEGER`, `REAL`, `TEXT`, `BLOB`. A BLOB value is passed as an array of numbers.
- `initialize()` is optional. Without it the plugin initializes itself with default settings on the first call. On Web it takes a `worker` (needed for Angular, see above) and the VFS that stores the databases. On Android and iOS it does nothing.
- Encryption (256 bit AES via SQLCipher) is only available on Android and iOS, with SPM and, in version 0.5, with CocoaPods. It is not supported on Electron or Web.
- Only one SQL statement runs per `execute(...)` or `query(...)` call on Android, iOS and Electron. Statements joined by `;` are not all executed. Call the method once per statement, inside a transaction if needed.
- On Android, a statement that returns rows must use `query(...)`. This includes `PRAGMA journal_mode = WAL`.
- On iOS, the number of `values` must match the number of parameters in the statement. Otherwise the app terminates.
- `rollbackTransaction()` rolls a transaction back. `closeAll()` closes all open databases, for example after a reload of the web app when the database identifiers are lost.

## Upgrade from 0.5 to 0.6

Version 0.6 needs Capacitor 9. Upgrade the app first with the `capacitor-app-upgrades` skill. Then apply the steps below in this order. Run the commands from the project root. Do not run `npx cap sync` or a native build before step 7.

1. **iOS dependency manager.** Version 0.6 supports Swift Package Manager only and ships no pod. If `ios/App/Podfile` exists, move the iOS project to Swift Package Manager with the `capacitor-app-spm-migration` skill before the install. The pods `CapawesomeTeamCapacitorSqlite/Plain` and `CapawesomeTeamCapacitorSqlite/SQLCipher` no longer exist. An app that used the `SQLCipher` pod enables the `SQLCipher` package trait as shown under Swift Package Manager.

2. **Install version 0.6.**

   ```bash
   npm install @capawesome-team/capacitor-sqlite@0.6
   ```

   If npm answers that the version does not exist, version 0.6 is not released yet. Tell the user and stop.

3. **Bundled SQLite on Android.** Search for the old variables:

   ```bash
   grep -n "capawesomeCapacitorSqliteIncludeRequery\|requeryVersion" android/variables.gradle
   ```

   If the command prints `capawesomeCapacitorSqliteIncludeRequery`, rename it in `android/variables.gradle`. The build fails as long as the old name is set. If it prints `requeryVersion`, remove that line, because the plugin no longer reads it:

   ```diff
    ext {
   -  capawesomeCapacitorSqliteIncludeRequery = true
   -  requeryVersion = '3.49.0'
   +  capawesomeCapacitorSqliteIncludeBundledSqlite = true
    }
   ```

4. **JitPack.** The plugin no longer needs the repository. Search for it:

   ```bash
   grep -rn "jitpack.io" android/build.gradle android/app/build.gradle
   ```

   Do not remove a line that the command prints, because another dependency of the app may need it. Tell the user that the SQLite plugin no longer needs JitPack and ask whether to remove the line.

5. **ProGuard rules.** The plugin ships its rules now. Remove the two `-dontwarn` lines of its optional backends from `android/app/proguard-rules.pro` if the file has them:

   ```diff
   --dontwarn io.requery.android.database.**
   --dontwarn net.zetetic.database.**
   ```

   The keep rule `-keep class io.capawesome.capacitorjs.plugins.** { *; }` also covers every other Capawesome plugin. List the Capawesome plugins of the project:

   ```bash
   grep -n '"@capawesome' package.json
   ```

   If the command prints only `@capawesome-team/capacitor-sqlite`, remove the keep rule from `android/app/proguard-rules.pro`. If it prints another plugin, keep the rule.

6. **SQLCipher on Android.** Search for the library and its version variable:

   ```bash
   grep -rn "net.zetetic\|netZeteticSqlcipherVersion\|capawesomeCapacitorSqliteIncludeSqlcipher" android/variables.gradle android/app/build.gradle
   ```

   - The plugin uses SQLCipher only if `capawesomeCapacitorSqliteIncludeSqlcipher` is `true` in `android/variables.gradle`. If the command prints a `net.zetetic:sqlcipher-android` dependency and no such variable, set the variable as shown under Encryption. Otherwise `open(...)` rejects every call with an `encryptionKey`.
   - If the command prints `netZeteticSqlcipherVersion`, tell the user that the plugin no longer reads it and now uses SQLCipher 4.21.0. Add the following constraint to `android/app/build.gradle` only if the user wants another version:

   ```groovy
   dependencies {
       constraints {
           implementation('net.zetetic:sqlcipher-android') {
               version {
                   strictly '<version>'
               }
           }
       }
   }
   ```

7. **Sync.** Run `npx cap sync`.

8. **Code of the app.** Some calls behave differently now. Search the web source code for them. Replace `src` with the folder of the web source code:

   ```bash
   grep -rn "beginTransaction\|changeEncryptionKey\|androidExtensions\|LOCALIZED\|android_metadata\|UNIMPLEMENTED\|error.message" src
   ```

   Compare each hit with the lists below and tell the user where the code relies on the old behavior.

   On Android, with every SQLite backend:

   - `changeEncryptionKey(...)` rejects if SQLCipher is not included. It no longer resolves without a change.

   On Android, only if the bundled SQLite is enabled:

   - `beginTransaction(...)` rejects if a transaction is already active on the database. Nested calls are no longer counted.
   - `execute(...)` and `query(...)` reject `values` of an unsupported type. `execute(...)` no longer binds them as `NULL`. Check that every value in `values` is a string, a number, a boolean, `null` or an array of numbers.
   - `open(...)` rejects if `androidExtensions` names the same library more than once, for example once per entry point. It also rejects with the message of the system linker if a library is missing.
   - The message of an SQLite error has another format, for example `Error code: 1, message: no such table: users`. `error.data.sqliteCode` is unchanged, so code must read the code from there and not from the message.
   - The `LOCALIZED` collation is no longer available, and a new database no longer gets an `android_metadata` table.

   On iOS:

   - `changeEncryptionKey(...)` no longer rejects with the code `UNIMPLEMENTED` for a missing option or an unknown database. It rejects with the message of the error and without a code.

Existing database files, also encrypted ones, can still be opened.
