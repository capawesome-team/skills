---
name: capgo-cloud-migration
description: "Guides the agent through migrating an existing Capacitor project from Capgo to Capawesome Cloud. Detects Capgo usage (the @capgo/capacitor-updater plugin, CapacitorUpdater configuration, and @capgo/cli commands in CI/CD) and provides step-by-step migration: creating the app and channels in Capawesome Cloud, replacing the plugin with @capawesome/capacitor-live-update, mapping configuration options, API methods, and events, migrating update strategies, channels, rollouts, rollbacks, code signing, and CI/CD pipelines, and verifying the result. Includes a feature mapping and a Capgo CLI to Capawesome CLI command mapping. References the capawesome-cloud skill for detailed Capawesome Cloud setup procedures. Do not use for setting up Capawesome Cloud from scratch without an existing Capgo project, for migrating from Ionic Appflow (use the ionic-appflow-migration skill instead), or for non-Capacitor mobile frameworks."
license: MIT
compatibility: "Requires Node.js 20 or later, npm 10 or later, network access, access to the project repository, and a Capawesome Cloud account."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capgo-cloud-migration
---

# Capgo Cloud Migration

Migrate an existing Capacitor project from Capgo to Capawesome Cloud.

The public guide for this migration is [Migrating from Capgo to Capawesome Cloud](https://capawesome.io/blog/migrating-from-capgo-to-capawesome-cloud/). The Capawesome documentation is at [capawesome.io/docs/cloud](https://capawesome.io/docs/cloud.md). Where they disagree with this skill, follow them.

## Prerequisites

1. A **Capacitor 6, 7, 8, or 9** app that uses Capgo for live updates.
2. Node.js 20 or later and npm 10 or later.
3. Access to the source code repository of the project.
4. A [Capawesome Cloud](https://console.cloud.capawesome.io) account and an organization. The plans are listed on the [pricing page](https://capawesome.io/pricing/).

## General Rules

- Every Capawesome CLI command in this skill is given with the options that avoid terminal questions. Fill in every placeholder before running a command. Run a command with `--help` when an option is unclear.
- The shell of an agent is usually not a terminal. The CLI then asks no questions. It stops with an error when a required option is missing.
- Do not remove Capgo configuration, packages, or key files until the matching Capawesome Cloud feature is set up and verified.
- Read the Capacitor version from `package.json` (`@capacitor/core`) before any change. It decides which plugin version to install.
- The Capgo app ID is a native bundle ID (e.g. `com.example.app`). The Capawesome Cloud app ID is a UUID. Never copy the Capgo app ID into the Capawesome configuration.
- Never ask the user to paste a token, an API key, or a private key into the chat. Never open or print a private key file.
- Never write a price into the project or into a message to the user, and do not compare prices. Link to the [pricing page](https://capawesome.io/pricing/) instead.
- The plugin swap changes native code. It reaches users only with a new native build that goes through the stores. App versions that are already installed keep the Capgo plugin and keep getting their updates from Capgo.

## MCP Server

The [Capawesome MCP server](https://capawesome.io/docs/ai/mcp/capawesome.md) serves the current Capawesome documentation, so it is always ahead of the guidance bundled with this skill. With an API token it also exposes the Capawesome Cloud management API.

- **If the Capawesome MCP tools are available**, call `search_docs` for the topic and read the matching page with `get_doc_page` before applying the guidance below. Where the two disagree, follow the documentation. The `cloud_*` tools can carry out most Capawesome Cloud steps in this skill directly, as an alternative to the Capawesome CLI. Uploading a bundle is only possible with the CLI.
- **If they are not available**, mention once that the server can be added with the command below, then continue with this skill. Never block on it.

```bash
claude mcp add --transport http capawesome "https://mcp.capawesome.io/mcp"
```

The documentation tools need no account and no token. See the `capawesome-mcp` skill for full setup, including the Capawesome Cloud tools.

## Procedures

### Step 1: Detect Capgo Usage

Scan the project to find out which Capgo features are in use.

#### 1.1 Check for the Capgo Updater Plugin

Search for these signals:

1. `@capgo/capacitor-updater` in `package.json` (dependencies or devDependencies).
2. A `CapacitorUpdater` key inside the `plugins` object in `capacitor.config.ts` or `capacitor.config.json`.
3. Imports of `@capgo/capacitor-updater` in TypeScript/JavaScript source files.

If any signal is found, mark **Live Updates** as in use.

Record the current values of the `CapacitorUpdater` config (all optional):

- `appId` (Capgo app ID, a bundle ID like `com.example.app`)
- `autoUpdate` (`'off'`, `'atBackground'`, `'atInstall'`, `'onLaunch'`, `'always'`, or `'onlyDownload'`. `false` means `'off'` and `true` means `'atBackground'`. The default is `'atBackground'`)
- `directUpdate` (deprecated in Capgo in favor of the `autoUpdate` modes. `'atInstall'`, `'onLaunch'`, `'always'`, or `true`, which means `'always'`. The default is `false`)
- `autoSplashscreen` (default `false`. The Capgo documentation names it as required for the modes that apply an update at once)
- `defaultChannel`
- `appReadyTimeout` (in milliseconds, default `10000`)
- `autoDeletePrevious` (default `true`) and `autoDeleteFailed` (default `true`)
- `publicKey` (indicates end-to-end encryption is in use)
- `periodCheckDelay` (in seconds, at least `600`)
- `responseTimeout` (default `20`)
- `updateUrl` / `statsUrl` / `channelUrl` (indicates a self-hosted Capgo backend)

#### 1.2 Check for the Capgo CLI in CI/CD

Search for these signals:

1. `@capgo/cli` in `package.json` (usually devDependencies).
2. `capgo` or `@capgo/cli` commands (e.g. `bundle upload`, `channel set`) in CI/CD configuration files (e.g., `.github/workflows/*.yml`, `.gitlab-ci.yml`, `bitbucket-pipelines.yml`, `bitrise.yml`, `Jenkinsfile`, `azure-pipelines.yml`) and npm scripts.
3. A `CAPGO_API_KEY` (or similar) secret referenced in CI/CD files.

If any signal is found, mark **CI/CD** as in use and record every Capgo CLI command with its options.

#### 1.3 Check for Code Signing / Encryption

Search for these signals:

1. `.capgo_key_v2` or `.capgo_key_v2.pub` files in the project root (created by `npx @capgo/cli key create`). Check only whether the files exist. Do not open them.
2. A `publicKey` value in the `CapacitorUpdater` config.
3. `--key-v2` or `--key-data-v2` options on `bundle upload` commands in CI/CD.

If any signal is found, mark **Code Signing** as in use.

#### 1.4 Check for Capgo Native Builds

Search for `capgo build` commands (e.g. `build request`, `build credentials`) in CI/CD files or npm scripts. If found, mark **Native Builds** as in use.

#### 1.5 Record Channels

List the existing Capgo channels so they can be recreated in Capawesome Cloud:

```bash
npx @capgo/cli@latest channel list <CAPGO_APP_ID>
```

If the command fails (e.g. no API key available), ask the user to read the channel names and the default channel from the Capgo Console instead.

#### 1.6 Present Findings

Present the detected features (Live Updates, CI/CD, Code Signing, Native Builds) and the recorded configuration to the user. Ask the user to confirm which features to migrate.

### Step 2: Set Up Capawesome Cloud

#### 2.1 Check the CLI and the Login

```bash
npx @capawesome/cli whoami
```

The command prints `Logged in as <email>.` when a login exists. If it prints `Not logged in.`, ask the user to run `npx @capawesome/cli login` in their own terminal. The login opens a browser or takes a pasted token, so it needs a person. Wait for the user's confirmation, then run `whoami` again.

#### 2.2 Create an App

Skip this step if the user already has a Capawesome Cloud app ID.

Find the ID of the organization first. If the list holds more than one organization, ask the user which one to use:

```bash
npx @capawesome/cli organizations:list --json
```

Create the app:

```bash
npx @capawesome/cli apps:create --name "<APP_NAME>" --organization-id <ORGANIZATION_ID> --type capacitor --yes --json
```

The JSON output holds the `id` of the app. Save it as `<APP_ID>` for all later steps. It replaces the Capgo app ID everywhere. It is **not** the native bundle ID.

#### 2.3 Recreate Channels

Every new app already has a channel named `default`. Create one Capawesome Cloud channel for each Capgo channel from Step 1.5. `--ignore-errors` makes the command succeed when the channel already exists:

```bash
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL_NAME> --ignore-errors
```

If Capgo had a default channel (`--default` or `--state default`), make the same channel the default channel of the app. Devices that ask for no channel then get their updates from it:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --channel <CHANNEL_NAME>
```

Some Capgo channel settings have no channel-level equivalent in Capawesome Cloud:

- `--self-assign`: not needed. The Live Update SDK can ask for any channel with `sync({ channel })` or `setChannel()`, without a setting on the server.
- `--disable-auto-update` (blocks updates by version type): there is no bundle version to compare. Native compatibility is handled with versioned channels or with native version limits per bundle (`--android-min`, `--ios-min`, and related options of the upload). See [Binary-Compatible Changes](https://capawesome.io/docs/cloud/live-updates/binary-compatible-changes.md).
- `--ios`, `--android`, `--dev`, `--emulator`: there is no platform or device type switch per channel. Use separate channels. To put one test device on another channel, use `apps:devices:forcechannel`.

Read `references/feature-mapping.md` for the full list of Capgo features and their Capawesome Cloud counterparts.

### Step 3: Replace the Plugin

Skip Steps 3 to 6 if Live Updates was not detected or the user chose not to migrate it.

```bash
npm uninstall @capgo/capacitor-updater
```

Install the Capawesome plugin version that matches the Capacitor version of the project:

- **Capacitor 9**: `npm install @capawesome/capacitor-live-update@9`
- **Capacitor 8**: `npm install @capawesome/capacitor-live-update@8`
- **Capacitor 7**: `npm install @capawesome/capacitor-live-update@v7-lts`
- **Capacitor 6**: `npm install @capawesome/capacitor-live-update@v6-lts`

Do not use the `latest` tag and do not leave the version out. Version 9 of the plugin needs Capacitor 9.

The plugin has two native settings that this skill does not repeat. Apply them with the `capawesome-cloud` skill (Live Updates) or the `capacitor-plugins` skill (`references/capawesome-live-update.md`):

1. **iOS privacy manifest (only with version 8 or older of the plugin).** The plugin uses the `UserDefaults` API, which needs an entry in `PrivacyInfo.xcprivacy`. Version 9 of the plugin ships its own privacy manifest with this entry.
2. **Versioned channels.** A bundle must only reach native versions that can run it. Set this up before the first production release. It replaces Capgo's `--min-update-version` and `--disable-auto-update`. See [Binary-Compatible Changes](https://capawesome.io/docs/cloud/live-updates/binary-compatible-changes.md).

### Step 4: Update the Capacitor Configuration

Replace the `CapacitorUpdater` plugin config with `LiveUpdate` in `capacitor.config.ts` (or `capacitor.config.json`). Map the options as follows:

| Capgo (`CapacitorUpdater`) | Capawesome (`LiveUpdate`) | Notes |
|---|---|---|
| `appId` | `appId` | **Different value**. Use the Capawesome Cloud app ID (UUID) from Step 2 |
| `appReadyTimeout` | `readyTimeout` | Both in milliseconds. Capgo defaults to `10000`, Capawesome to `0` (off). Set `readyTimeout: 10000` to keep the automatic rollback |
| `autoDeletePrevious` | `autoDeleteBundles` | Capgo defaults to `true`, Capawesome to `false`. Set `autoDeleteBundles: true` |
| `autoDeleteFailed` | *(remove)* | Use `autoBlockRolledBackBundles: true`. It blocks a bundle that caused a rollback, so it is not installed again. It needs `readyTimeout` above `0` |
| `autoUpdate` | `autoUpdateStrategy` or code | See Step 6 |
| `directUpdate` | *(remove)* | Handled in code. See Step 6 |
| `autoSplashscreen` (+ `autoSplashscreenLoader`, `autoSplashscreenTimeout`) | *(remove)* | Handled in code. See the Force Update pattern in Step 6 |
| `defaultChannel` | `defaultChannel` | Same value |
| `periodCheckDelay` | *(remove)* | Handled in code. See Step 6 |
| `publicKey` | `publicKey` | **New value required**. Generate a new key pair in Step 7. Do not reuse the Capgo key |
| `resetWhenUpdate` | *(remove)* | The app goes back to the built-in bundle after a native update by itself |
| `responseTimeout` | `httpTimeout` | Capgo documents the default as `20` (20 seconds). Capawesome uses milliseconds (default `60000`). Multiply a value in seconds by 1000 |
| `statsUrl` | *(remove)* | Not needed. Capawesome Cloud records update checks by itself (see Live Update Analytics) |
| `updateUrl` / `channelUrl` | `serverDomain` | Only set it when the app must reach the API through a reverse proxy that the user runs. A domain without scheme and path. The default is `api.cloud.capawesome.io` |
| `version` | *(remove)* | The SDK uses the native version code |

All other Capgo options (`allowModifyUrl`, `allowModifyAppId`, `allowManualBundleError`, `allowPreview`, `persistCustomId`, `persistModifyUrl`, `allowSetDefaultChannel`, `keepUrlPathAfterReload`, `disableJSLogging`, `osLogging`, `shakeMenu`, `shakeMenuGesture`, `allowShakeChannelSelector`, `localS3`, `localHost`, `localWebHost`, `localSupa`, `localSupaAnon`, `localApi`, `localApiFiles`) have no equivalent — remove them.

**Example:**

```diff
 // capacitor.config.ts
 const config: CapacitorConfig = {
   plugins: {
-    CapacitorUpdater: {
-      appId: 'com.example.app',
-      autoUpdate: true,
-      defaultChannel: 'production',
-      appReadyTimeout: 10000,
-      autoDeletePrevious: true,
-      responseTimeout: 20
-    }
+    LiveUpdate: {
+      appId: '<CAPAWESOME_APP_ID>',
+      autoUpdateStrategy: 'background',
+      defaultChannel: 'production',
+      readyTimeout: 10000,
+      autoDeleteBundles: true,
+      autoBlockRolledBackBundles: true,
+      httpTimeout: 20000
+    }
   }
 };
```

### Step 5: Update Imports and API Calls

Search all TypeScript/JavaScript files for imports of `@capgo/capacitor-updater` and replace:

```diff
-import { CapacitorUpdater } from '@capgo/capacitor-updater';
+import { LiveUpdate } from '@capawesome/capacitor-live-update';
```

Replace **all** references to the `CapacitorUpdater` class with `LiveUpdate`. Read `references/api-mapping.md` for the complete method, event, and result-field mapping. The most common replacements:

**App ready notification.** `notifyAppReady()` becomes `ready()`. Call it as early as possible at app start, and always before `sync()` or any other method that changes the bundle:

```diff
-CapacitorUpdater.notifyAppReady();
+void LiveUpdate.ready();
```

**Check for updates and download, with version 9 or newer of the Live Update plugin.** Use one call, `downloadLatestBundle()`. It checks for the latest bundle, downloads it and verifies it. With these versions, `fetchLatestBundle()` returns `downloadUrl` only for a self-hosted bundle. For a bundle on Capawesome Cloud, the code of the next two changes would skip every update without an error. `bundleId` is `null` if there is no new bundle:

```diff
-const latest = await CapacitorUpdater.getLatest();
-if (latest.url) {
-  const bundle = await CapacitorUpdater.download({
-    url: latest.url,
-    version: latest.version
-  });
-}
+const { bundleId } = await LiveUpdate.downloadLatestBundle();
+if (bundleId) {
+  console.log('Update downloaded:', bundleId);
+}
```

The next two changes are only for version 8 or older of the plugin. Read the installed version with `npm ls @capawesome/capacitor-live-update`.

**Check for updates (version 8 or older).** `getLatest()` becomes `fetchLatestBundle()`. The result fields change (`version` → `bundleId`, `url` → `downloadUrl`). `bundleId` is `null` when no bundle is available:

```diff
-const latest = await CapacitorUpdater.getLatest();
-if (latest.url) {
-  console.log('Update available:', latest.version);
+const result = await LiveUpdate.fetchLatestBundle();
+if (result.bundleId && result.downloadUrl) {
+  console.log('Update available:', result.bundleId);
 }
```

**Download a bundle (version 8 or older).** `download()` becomes `downloadBundle()`. Pass the values that `fetchLatestBundle()` returned:

```diff
-const bundle = await CapacitorUpdater.download({
-  url: latest.url,
-  version: latest.version
-});
+await LiveUpdate.downloadBundle({
+  artifactType: result.artifactType,
+  bundleId: result.bundleId,
+  url: result.downloadUrl
+});
```

**Set the next bundle.** `next()` becomes `setNextBundle()`. Capgo's `set()` (apply at once) becomes `setNextBundle()` followed by `reload()`:

```diff
-await CapacitorUpdater.next({ id: bundle.id });
+await LiveUpdate.setNextBundle({ bundleId: result.bundleId });
```

```diff
-await CapacitorUpdater.set({ id: bundle.id });
+await LiveUpdate.setNextBundle({ bundleId: result.bundleId });
+await LiveUpdate.reload();
```

**Channel switching.** Pass the channel directly to `sync(...)` or `fetchLatestBundle(...)`. Use `setChannel({ channel })` only if the channel must be kept across app restarts. `setChannel({ channel: null })` replaces Capgo's `unsetChannel()`:

```diff
-await CapacitorUpdater.setChannel({ channel: 'beta', triggerAutoUpdate: true });
+await LiveUpdate.sync({ channel: 'beta' });
```

### Step 6: Migrate the Update Strategy

Map the recorded `autoUpdate` value to a Capawesome update strategy. A deprecated `directUpdate` value counts like the `autoUpdate` mode of the same name (`true` counts as `'always'`).

| Capgo `autoUpdate` | What Capgo does | Section of `references/update-strategies.md` |
|---|---|---|
| `true`, `'atBackground'` (default) | Downloads in the foreground, applies when the app goes to the background | 1. Background |
| `'atInstall'` | Applies at once only after a fresh install or a store update. Otherwise like `'atBackground'` | 1. Background. No option applies an update at once only after an install. Tell the user. If the user needs it, use 3. Force Update |
| `'onLaunch'` | Applies at once on a cold start. Otherwise like `'atBackground'` | 3. Force Update |
| `'always'` | Checks on every return to the foreground and applies at once | 2. Always Latest |
| `'onlyDownload'` | Downloads and never applies by itself | 4. Manual |
| `false`, `'off'` | No automatic checks | 4. Manual |

Read `references/update-strategies.md` and apply the section that the table names. It holds the code for each strategy. If `periodCheckDelay` was set, also apply its section 5.

Only the background strategy sets `autoUpdateStrategy: 'background'` in the config. For Force Update and Manual, remove `autoUpdateStrategy` from the `LiveUpdate` config of Step 4.

Then sync the native projects:

```bash
npx cap sync
```

### Step 7: Migrate Code Signing

Skip this step if Code Signing was not detected.

Capgo's key system (`.capgo_key_v2`) provides end-to-end encryption. Capawesome Cloud signs bundles with an RSA key pair, so that the app only applies bundles that come from the owner of the private key. The keys are **not** interchangeable. Generate a new key pair and write the private key to a path **outside the repository**:

```bash
npx @capawesome/cli apps:liveupdates:generatesigningkey --app-type capacitor --public-key-path public.pem --private-key-path <PRIVATE_KEY_PATH>
```

The command prints a `publicKey` snippet without line breaks. Put that value into the `LiveUpdate` config in `capacitor.config`:

```diff
     LiveUpdate: {
       appId: '<CAPAWESOME_APP_ID>',
+      publicKey: '-----BEGIN PUBLIC KEY-----...-----END PUBLIC KEY-----',
     }
```

Rules for the private key:

- Never open, print, or commit it. If it lies inside the repository, add its file name to `.gitignore`.
- Sign every upload with `--private-key <PRIVATE_KEY_PATH>` (see Step 8). The path must end in `.pem`.
- For CI/CD, the user stores it as a secret of the CI system.

To make sure that a channel only accepts signed bundles, mark it as protected. Use `--protected` on `apps:channels:create`, or for an existing channel:

```bash
npx @capawesome/cli apps:channels:update --app-id <APP_ID> --channel-id <CHANNEL_ID> --protected
```

Get the channel ID with `npx @capawesome/cli apps:channels:list --app-id <APP_ID> --json`.

Keep the `.capgo_key_v2` files until the migration is verified, then delete them (Step 10).

### Step 8: Update CI/CD Pipelines

Skip this step if CI/CD was not detected.

#### 8.1 Replace Authentication

The user creates a token in the [Capawesome Cloud Console](https://console.cloud.capawesome.io/settings/tokens) and stores it as a CI/CD secret named `CAPAWESOME_TOKEN`.

The Capawesome CLI reads the token from the environment variable `CAPAWESOME_TOKEN` (or `CAPAWESOME_CLOUD_TOKEN`) by itself. Expose the secret as an environment variable of the job and remove the Capgo login step. The token then never appears in a command:

```diff
+env:
+  CAPAWESOME_TOKEN: ${{ secrets.CAPAWESOME_TOKEN }}
 steps:
-  - run: npx @capgo/cli@latest login "$CAPGO_API_KEY"
```

The example uses the GitHub Actions syntax. Capgo commands often pass `--apikey` (or `-a`) inline. Remove those options too.

#### 8.2 Replace CLI Commands

Read `references/cli-mapping.md` and replace every recorded Capgo CLI command with its Capawesome CLI equivalent. Capgo takes the app as a bundle ID in a positional argument. Capawesome takes `--app-id <UUID>`.

**Example upload replacement:**

```diff
-npx @capgo/cli@latest bundle upload com.example.app --apikey "$CAPGO_API_KEY" --path ./dist --channel production
+npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path ./dist --channel production --yes
```

There is no equivalent for Capgo's `--bundle <VERSION>` option. Capawesome Cloud assigns the bundle ID itself. Use `--git-ref` to link a Git reference and `--custom-property key=value` for own metadata, for example a version number.

Pin the CLI version in a pipeline, for example `npx @capawesome/cli@4.30.0`.

### Step 9: Migrate Native Builds

Skip this step if Native Builds was not detected.

Capgo `build request` maps to Capawesome Cloud Native Builds, and store submission maps to App Store Publishing. Use the `capawesome-cloud` skill to set them up: Git connection, signing certificates, environments, and store destinations. Then replace the commands with the mapping in `references/cli-mapping.md`.

### Step 10: Test and Verify

#### 10.1 Verify Live Updates

Ask the user whether to test live updates. If yes:

1. Make a small, visible change in the app (e.g., append " - Migration Test" to a heading).
2. Build the web assets: `npm run build`.
3. Upload the bundle. `<WEB_ASSETS_DIR>` is the `webDir` of `capacitor.config` (e.g. `www` or `dist`):
   ```bash
   npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --channel <CHANNEL_NAME> --path <WEB_ASSETS_DIR> --yes
   ```
   Add `--private-key <PRIVATE_KEY_PATH>` if code signing is set up.
4. Revert the visible change, rebuild, and sync:
   ```bash
   npm run build && npx cap sync
   ```
5. The user runs the app on a device or emulator (`npx cap run android` or `npx cap run ios`). Do not use live reload for this test.
6. The user checks that the change from step 1 appears. With `autoUpdateStrategy: "background"`, force-close the app and open it again. The update is downloaded at the first start and applied at the next one.

#### 10.2 Clean Up

After all features are verified:

1. Confirm that `@capgo/capacitor-updater` and `@capgo/cli` are removed from `package.json`.
2. Confirm that the `CapacitorUpdater` config is removed from `capacitor.config.ts` or `capacitor.config.json`.
3. Ask the user before deleting `.capgo_key_v2` and `.capgo_key_v2.pub` from the project root (if present). Bundles for app versions that still use Capgo need the old key.
4. Remove Capgo CI/CD secrets (e.g. `CAPGO_API_KEY`) and any remaining `@capgo/cli` commands.
5. Tell the user to keep Capgo running until no installed app version uses the Capgo plugin any more.

## Error Handling

- `npx cap sync` fails after the plugin swap → Check that the installed `@capawesome/capacitor-live-update` version matches the Capacitor version in `package.json` (`@9` for 9, `@8` for 8, `@v7-lts` for 7, `@v6-lts` for 6).
- `CapacitorUpdater is not defined` or a similar runtime error → An import still points to `@capgo/capacitor-updater`, or the class name was not changed from `CapacitorUpdater` to `LiveUpdate`.
- The app goes back to the built-in bundle after an update → `LiveUpdate.ready()` is not called in time (the equivalent of Capgo's `notifyAppReady()`). Call it as the first step of the app start, or raise `readyTimeout`.
- No update is applied although a bundle was uploaded → Check that `appId` in the config is the Capawesome Cloud UUID (not the Capgo bundle ID) and that the upload went to the channel of the device (check with `getChannel()`). The **Analytics** page of the app in the Console shows why devices got no update.
- Updates are not found with `autoUpdateStrategy: "background"` → On resume, a check only runs if the last one is more than 15 minutes old. Force-close and restart the app.
- `downloadBundle()` rejects with `BUNDLE_ALREADY_EXISTS` → The bundle is already on the device. Check with `getBundles()` first.
- Signature verification fails → The bundle was signed with a key that does not belong to the `publicKey` of the app, or the Capgo key pair was reused. Generate a new key pair (Step 7), update `publicKey`, ship a new native build, and upload with `--private-key`.
- An upload to a protected channel fails → The bundle is not signed. Add `--private-key`.
- `setConfig is not a function` → The installed plugin release is outdated. Update to the latest release of the matching version (`@9` for Capacitor 9, `@8` for 8, `@v7-lts` for 7, `@v6-lts` for 6). All current releases of these versions include `setConfig()`.
- `fetchChannels()` returns no channels or an error → Channel discovery is off for the app. Turn it on with `npx @capawesome/cli apps:update --app-id <APP_ID> --channel-discovery true`.
- `You must provide ... when running in non-interactive environment` → A required option is missing. Add the option that the message names.
- A CI/CD pipeline fails after the migration → Check that the `CAPAWESOME_TOKEN` secret is set as an environment variable of the job and that every command passes `--app-id` with the Capawesome Cloud UUID.

## Related Skills

- **`capawesome-cloud`**: Setup of Live Updates, Native Builds, App Store Publishing, and Automations in Capawesome Cloud.
- **`capawesome-cli`**: Installation, authentication, and CI/CD usage of the Capawesome CLI.
- **`capacitor-plugins`**: Installation and platform configuration of `@capawesome/capacitor-live-update` and other plugins.
- **`ionic-appflow-migration`**: Use this skill instead if the project migrates from Ionic Appflow, not from Capgo.
- **`capawesome-mcp`**: Connect an MCP client to the hosted Capawesome MCP server for current documentation and Capawesome Cloud management.
