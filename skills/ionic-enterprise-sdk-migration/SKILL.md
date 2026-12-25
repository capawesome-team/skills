---
name: ionic-enterprise-sdk-migration
description: "Guides the agent through migrating Capacitor apps from the discontinued Ionic Enterprise SDK plugins (Auth Connect, Identity Vault, Secure Storage) to their Capawesome alternatives, the Premium SDKs OAuth, Vault, Biometrics, Secure Preferences, and SQLite. Covers dependency detection, access to the Premium SDKs (selection in the Capawesome Cloud Console and license key), side-by-side API mapping, code replacement, migration of stored data, and platform-specific configuration for each plugin pair. Do not use for migrating Capacitor apps or plugins to a newer version, for migrating from Ionic Appflow (use the ionic-appflow-migration skill instead), for setting up Capawesome Cloud, or for non-Capacitor mobile frameworks."
license: MIT
compatibility: "Requires a Capacitor 8 or 9 app, Node.js and npm, and a Capawesome Cloud organization that has selected the needed Premium SDKs and has a license key for the private npm registry."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/ionic-enterprise-sdk-migration
---

# Ionic Enterprise SDK Migration

Migrate Capacitor apps from the discontinued Ionic Enterprise SDK plugins to their Capawesome alternatives.

Ionic stopped selling its commercial products on February 11, 2025. Auth Connect, Identity Vault, and Secure Storage reach their end of life on **December 31, 2027**. After that date they get no updates and no support.

The public guide for this migration is [Alternatives to Ionic Enterprise Plugins](https://capawesome.io/blog/alternatives-to-ionic-enterprise-plugins/). Where it disagrees with this skill, follow the guide and the plugin documentation.

## Plugin Mapping

| Ionic Enterprise Plugin | Package | Capawesome Replacement | Package(s) | Documentation |
| ----------------------- | ------- | ---------------------- | ---------- | ------------- |
| Auth Connect | `@ionic-enterprise/auth` | OAuth | `@capawesome-team/capacitor-oauth` | [OAuth](https://capawesome.io/docs/sdks/capacitor/oauth.md) |
| Identity Vault | `@ionic-enterprise/identity-vault` | Vault (+ Biometrics) | `@capawesome-team/capacitor-vault` (+ `@capawesome-team/capacitor-biometrics`) | [Vault](https://capawesome.io/docs/sdks/capacitor/vault.md), [Biometrics](https://capawesome.io/docs/sdks/capacitor/biometrics.md) |
| Secure Storage (key-value) | `@ionic-enterprise/secure-storage` | Secure Preferences | `@capawesome-team/capacitor-secure-preferences` | [Secure Preferences](https://capawesome.io/docs/sdks/capacitor/secure-preferences.md) |
| Secure Storage (SQLite) | `@ionic-enterprise/secure-storage` | SQLite | `@capawesome-team/capacitor-sqlite` | [SQLite](https://capawesome.io/docs/sdks/capacitor/sqlite.md) |

All Capawesome replacement plugins are **Premium SDKs**. Premium SDKs are part of the Capawesome Cloud plans: the Standard plan includes one Premium SDK of the customer's choice, and the Advanced plan includes all of them. The offering was called Capawesome Insiders before. Never tell the user a price. Link to the [pricing page](https://capawesome.io/pricing/) instead.

## Prerequisites

1. A **Capacitor 8 or 9** app. All five replacement plugins need Capacitor 8 or later. Each of them has one version for Capacitor 9 and one for Capacitor 8 (see the table below). If `@capacitor/core` in `package.json` is older than 8, upgrade the app first with the `capacitor-app-upgrades` skill.
2. Node.js and npm installed.
3. A [Capawesome Cloud](https://console.cloud.capawesome.io) organization with a plan. The organization must select the needed Premium SDKs and create a license key (Step 2).

Plugin versions per Capacitor version. Always install a replacement plugin with its version, never with the `latest` tag and never without a version:

| Package | Capacitor 9 | Capacitor 8 |
| ------- | ----------- | ----------- |
| `@capawesome-team/capacitor-oauth` | `@0.2` | `@0.1` |
| `@capawesome-team/capacitor-vault` | `@0.3` | `@0.2` |
| `@capawesome-team/capacitor-biometrics` | `@0.6` | `@0.5` |
| `@capawesome-team/capacitor-secure-preferences` | `@0.5` | `@0.4` |
| `@capawesome-team/capacitor-sqlite` | `@0.6` | `@0.5` |

The versions for Capacitor 9 need Android API 26 and iOS 16.0 or later. The versions for Capacitor 9 of OAuth (0.2) and SQLite (0.6) support Swift Package Manager only on iOS. They do not support CocoaPods.

## Agent Behavior

- **Auto-detect dependencies.** Scan `package.json` for Ionic Enterprise packages before asking the user which plugins to migrate.
- **One plugin at a time.** Complete the full migration for one plugin before starting the next.
- **Use the `capacitor-plugins` skill for installation.** Delegate plugin installation and platform configuration to the `capacitor-plugins` skill. Only handle migration-specific steps (uninstall, code replacement, data migration) in this skill.
- **Preserve existing behavior.** When replacing API calls, keep the same functional behavior (e.g., same scopes, same redirect URLs, same stored keys, same database schema, same encryption).
- **Do not lose stored data.** Identity Vault and Secure Storage hold data on the devices of users. Uninstalling the old plugin before the data is copied makes that data unreachable. Ask the user for the data strategy first (Step 3). Never delete copy code to make a build pass. Never remove an old plugin in the release that ships its copy code. The user decides when it is removed.
- **Keep the license key out of sight.** Never ask the user to paste the license key into the chat. Never put it into a command or into a file that is committed.

## MCP Server

The [Capawesome MCP server](https://capawesome.io/docs/ai/mcp/capawesome.md) serves the current Capawesome documentation, so it is always ahead of the guidance bundled with this skill.

- **If the Capawesome MCP tools are available**, call `search_docs` for the topic and read the matching page with `get_doc_page` before applying the guidance below. Where the two disagree, follow the documentation.
- **If they are not available**, mention once that the server can be added with the command below, then continue with this skill. Never block on it.

```bash
claude mcp add --transport http capawesome "https://mcp.capawesome.io/mcp"
```

The documentation tools need no account and no token. See the `capawesome-mcp` skill for full setup, including the Capawesome Cloud tools.

## Procedures

### Step 1: Detect Ionic Enterprise Dependencies

Read `package.json` and check for these packages:

- `@ionic-enterprise/auth` → Auth Connect
- `@ionic-enterprise/identity-vault` → Identity Vault
- `@ionic-enterprise/secure-storage` → Secure Storage

If none are found, inform the user that no Ionic Enterprise plugins were detected and stop.

Then find out which Premium SDKs the migration needs. Search the source files (not `node_modules`) for the imports:

| Found in the code | Premium SDK that is needed |
|---|---|
| Any import from `@ionic-enterprise/auth` | OAuth |
| `Vault` imported from `@ionic-enterprise/identity-vault` | Vault |
| `Device` imported from `@ionic-enterprise/identity-vault` | Biometrics (in addition to Vault) |
| `KeyValueStorage` imported from `@ionic-enterprise/secure-storage` | Secure Preferences |
| `SQLite` or `SQLiteObject` imported from `@ionic-enterprise/secure-storage` | SQLite |

Check the Capacitor version (`@capacitor/core` in `package.json`). If it is below 8, stop and tell the user that the app must be upgraded first (see Prerequisites). The major version decides the plugin versions (see the table in Prerequisites).

In a Capacitor 9 app that needs OAuth or SQLite, check whether `ios/App/Podfile` exists. If it does, the iOS project uses CocoaPods. Tell the user that the iOS project must move to Swift Package Manager with the `capacitor-app-spm-migration` skill before OAuth or SQLite is installed. Skip this check if the project has no `ios/` folder.

If more than one plugin is found, list them and ask the user which one to migrate first, or whether to migrate all of them one after the other.

### Step 2: Get Access to the Premium SDKs

The license key of an organization installs only the Premium SDKs that the organization has selected. Do these steps in this order:

1. **Tell the user which Premium SDKs are needed.** Use the list from Step 1.
2. **The user selects the Premium SDKs.** This is done on the **Billing** page of the [Capawesome Cloud Console](https://console.cloud.capawesome.io/organizations/_/billing), under **Premium SDKs**. Every plan needs this selection, also a plan that includes all Premium SDKs. Owners, Admins, and Billing members can change it. If the migration needs more Premium SDKs than the plan of the user includes, point the user to the [pricing page](https://capawesome.io/pricing/). Do not name a price.
3. **The user creates a license key.** This is done on the **License keys** page of the [Capawesome Cloud Console](https://console.cloud.capawesome.io/organizations/_/license-keys). Owners and Admins can create one. A key that already exists works as soon as the selection is saved.
4. **Configure the npm registry.** Follow **Step 4 of the `capacitor-plugins` skill**. It checks the npm configuration and gives the user the two commands that set up the registry `https://npm.registry.capawesome.io` for the `@capawesome-team` scope with the license key. The user runs them in their own terminal. In its part 4.2 send only the third step. The user did the first two already. Do not repeat that setup here.

Wait for the user's confirmation of steps 2 and 3 before continuing. See [Getting Started with Premium SDKs](https://capawesome.io/docs/cloud/license-keys/setup.md) and [License Keys](https://capawesome.io/docs/cloud/license-keys.md).

### Step 3: Migrate Each Plugin

For each detected Ionic Enterprise plugin, read the matching reference file and follow its steps:

- **Auth Connect** → Read `references/auth-connect-migration.md`.
- **Identity Vault** → Read `references/identity-vault-migration.md`. Before changing code, ask the user whether to **preserve existing stored data** (keep both plugins installed for a transition period and migrate data at runtime) or make a **hard cutover** (drop the old data and switch at once). The chosen strategy changes which steps run. See the strategy section in the reference file.
- **Secure Storage** → Read `references/secure-storage-migration.md`. Before changing code, ask the user the same question for the stored key-value data and for the database. The two answers can differ. Both parts come from one package, so the reference file says when that package may be uninstalled. See its strategy section.

Each reference file contains:

1. Feature mapping table (Ionic API → Capawesome API)
2. Key differences to be aware of
3. Step-by-step code replacement with before/after examples

For plugin installation and platform-specific configuration (Android permissions, iOS plist entries, Proguard rules, etc.), use the `capacitor-plugins` skill. Its reference files describe the versions for Capacitor 9 and name the version to install in a Capacitor 8 project.

### Step 4: Search for Remaining Ionic Enterprise Imports

After all migrations, search the code base for remaining Ionic Enterprise imports. Run this in the project root:

```bash
grep -rn "@ionic-enterprise" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --exclude-dir=node_modules --exclude-dir=android --exclude-dir=ios .
```

Replace every match with the matching Capawesome import, with one exception: the copy code of the preserve-data strategy (`migrateIdentityVaultData()`, `migrateKeyValueData()`, `migrateDatabase()`, and the code that reads the old database). Its imports must stay as they are until the user asks for the removal.

### Step 5: Clean Up and Verify

1. Uninstall only the Ionic Enterprise packages that no source file imports any more. Run the search of Step 4 again. For each of these packages that is still in `package.json` and has **no** match, run `npm uninstall <package>`:

   - `@ionic-enterprise/auth`
   - `@ionic-enterprise/identity-vault`
   - `@ionic-enterprise/secure-storage`

> **Preserve-data exception:** A package with the preserve-data strategy still has a match, because its copy code imports it. It stays installed. The old plugin can only hand over the old data while both plugins are installed. NEVER delete copy code to get rid of a match. Tell the user: every device that never opens a release with the copy code loses its stored data once the copy code or the old plugin is removed. The user decides when to remove them, for example after a minimum-version check has forced all users onto the transition release. The removal is done in a later release, with the removal step of the reference file.

2. Sync the project:

```bash
npx cap sync
```

3. Build the app for every platform of the project and fix build errors.
4. Ask the user to test login, unlock, and data access on a real Android and a real iOS device. The web implementations of Vault and Secure Preferences store data unencrypted and are for development only.

## Error Handling

- **`npm install` fails with `404` for a `@capawesome-team/*` package**: The registry is not configured for the `@capawesome-team` scope, so npm asks the public registry. Do part 4 of Step 2.
- **`npm install` fails with `401 Unauthorized` and "Not authenticated."**: The license key is wrong, or the organization has not selected any Premium SDK yet. Both cases give the same message. Ask the user to check the key and the selection on the Billing page (Step 2).
- **`npm install` fails with `403 Forbidden` and "This Premium SDK is not selected for your organization."**: The user selects the SDK on the Billing page (Step 2). A Member asks an Owner, an Admin, or a Billing member.
- **`npm install` fails with a peer dependency conflict on `@capacitor/core`**: The plugin version does not fit the Capacitor version of the app. Install the version from the table in Prerequisites. If the app is on Capacitor 7 or older, upgrade it first with the `capacitor-app-upgrades` skill.
- **Identity Vault session management**: The Capawesome Vault plugin locks itself with the `lockAfterBackgrounded` option and sends `lock` and `unlock` events. These map to Identity Vault's `lockAfterBackgrounded`, `onLock`, and `onUnlock`. Custom passcode vaults map to `VaultType.CustomPasscode`, but the app passes the passcode to `Vault.setPasscode()` and `Vault.unlock()` instead of answering `onPasscodeRequested`. See `references/identity-vault-migration.md`.
- **Secure Storage encryption**: Ionic Secure Storage encrypts its database by default. The Capawesome SQLite plugin only encrypts a database if SQLCipher is included in the native projects and an `encryptionKey` is passed to `Sqlite.open()`. See `references/secure-storage-migration.md`.
- **Web platform limitations**: Capawesome Vault and Secure Preferences store values unencrypted in `localStorage` on the web. This is for development only. SQLite encryption is only available on Android and iOS.

## Related Skills

- **`capacitor-plugins`**: Used for plugin installation, the Premium SDK registry setup (its Step 4), and platform configuration.
- **`capacitor-app-upgrades`**: Upgrade an app on Capacitor 7 or older before this migration.
- **`capacitor-app-spm-migration`**: Move the iOS project from CocoaPods to Swift Package Manager. Version 0.2 of OAuth and version 0.6 of SQLite need it.
- **`ionic-appflow-migration`**: If the project also uses Ionic Appflow (Live Updates, Native Builds, App Store Publishing), use this skill to migrate to Capawesome Cloud.
- **`capawesome-mcp`**: Connect an MCP client to the hosted Capawesome MCP server for current documentation and Capawesome Cloud management.
