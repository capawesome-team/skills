---
name: capawesome-cloud
description: "Guides the agent through setting up and using Capawesome Cloud for Capacitor and Cordova apps with the Capawesome CLI. Covers four workflows: (1) Live Updates: OTA updates via the @capawesome/capacitor-live-update (Android, iOS, Electron) or @capawesome/cordova-live-update plugin, channels, versioning, rollbacks, code signing, and analytics. (2) Native Builds: cloud builds for iOS and Android from a Git repository or from local files, signing certificates, environments, native configurations, artifacts, and share links. (3) Automations: builds that start inside Capawesome Cloud on a Git push or tag, with optional store submission or live update. (4) App Store Publishing: submissions to App Store Connect (TestFlight), Google Play, Huawei AppGallery, and Firebase App Distribution. Includes CI/CD integration for external pipelines. Do not use for non-Capacitor, non-Cordova mobile frameworks such as React Native or Flutter."
license: MIT
compatibility: "Requires Node.js, npm, network access, and a Capawesome Cloud account with an organization. Automations require a Git repository that is connected to the app. App store publishing requires a developer account of the target store."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capawesome-cloud
---

# Capawesome Cloud

Set up and manage live updates, native builds, automations, and app store publishing for Capacitor and Cordova apps using Capawesome Cloud and the Capawesome CLI (`@capawesome/cli`).

## Prerequisites

1. A [Capawesome Cloud](https://console.cloud.capawesome.io) account with an organization. The organization needs an active plan or trial. The plans are Standard, Advanced, and Enterprise. Every plan includes Live Updates, Native Builds, and App Store Publishing. Never state prices or included amounts from memory. Point the user to https://capawesome.io/pricing/.
2. A **Capacitor 6/7/8/9** or **Cordova** app. Notes:
   - **Live Updates**: supported on Capacitor (Android, iOS, and on Capacitor 8 or later the Electron desktop platform `@capawesome/capacitor-electron`) and on Cordova.
   - **Native Builds**: supported for Capacitor, Cordova, and native iOS/Android projects.
   - **App Store Publishing**: works with every native build of Capawesome Cloud.
3. Node.js and npm.
4. For **Automations**: the app is in a Git repository on GitHub, GitLab, Bitbucket, Azure DevOps, or Gitea, and the organization has a Git connection for it.
5. For **App Store Publishing**: a developer account of the target store and an app record in that store. Google Play also needs one version that was uploaded by hand.

## General Rules

### Run the CLI Without Terminal Questions

The CLI asks questions only when it runs in a terminal. An agent must never wait on a question. For every command:

1. Pass every required value as an option. `references/cli-commands.md` lists the required options of each command.
2. Add `--yes` when the command has it.
3. Add `--json` when the command has it and a later step needs the result.
4. Pass only options that the command lists in `references/cli-commands.md` or in its `--help` output.
5. Before the first use of a command, run it with `--help` and compare the options with this skill.

A build runs for several minutes. Start it with `--detached --json` and read its state with `apps:builds:get` as shown in `references/native-builds.md`. Do not block one shell call until the build ends unless the shell tool allows a wait of 30 minutes or more.

### Handle Secrets Safely

Secrets are API tokens, keystore passwords, `.p12` passwords, app-specific passwords, client secrets, and license keys.

- Never ask the user to paste a secret into the chat.
- Never write a secret as plain text into a command, a file that Git tracks, or the answer to the user.
- Pass a secret as a reference to an environment variable, for example `--password "$ANDROID_KEYSTORE_PASSWORD"`.
- Check that a variable is set without printing it: `test -n "$ANDROID_KEYSTORE_PASSWORD" && echo set || echo missing`.
- If the variable is missing in the agent shell, give the user the complete command and ask them to export the variable and run the command in their own terminal.
- For environment secrets use `--secret-file <FILE>` with a file that Git ignores. Do not use `--secret KEY=value`.

### Steps That Need the User

Tell the user at the start which of these steps apply. An agent cannot do them:

- Sign in to the CLI in a browser (Step 1).
- Create a Git connection in the Console when the organization has none (Native Builds, Automations).
- Create store credentials and signing files (certificates, API keys, service accounts).
- Install and test a build or a live update on a device.

Ask the user before these actions: `git commit`, `git push`, deleting anything in Capawesome Cloud, and a deployment to a production track or to App Review.

## MCP Server

The [Capawesome MCP server](https://capawesome.io/docs/ai/mcp/capawesome.md) serves the current Capawesome documentation, so it is always ahead of the guidance bundled with this skill. With an API token it also exposes the Capawesome Cloud management API.

- **If the Capawesome MCP tools are available**, call `search_docs` for the topic and read the matching page with `get_doc_page` before applying the guidance below. Where the two disagree, follow the documentation. The `cloud_*` tools can carry out the Capawesome Cloud steps of this skill as an alternative to the Capawesome CLI. Examples: `cloud_create_app`, `cloud_set_app_repository`, `cloud_create_app_build`, `cloud_get_job_logs`, `cloud_diagnose_job`, `cloud_create_app_automation`, `cloud_create_app_channel`, `cloud_create_app_deployment`. Use the CLI and not the MCP tools for everything that holds a secret (signing certificates, environment secrets, store credentials) and for everything that uploads local files (`apps:liveupdates:upload`, `apps:builds:create --path`). A value that is passed to an MCP tool becomes part of the conversation.
- **If they are not available**, mention once that the server can be added with the command below, then continue with this skill. Never block on it.

```bash
claude mcp add --transport http capawesome "https://mcp.capawesome.io/mcp"
```

The documentation tools need no account and no token. See the `capawesome-mcp` skill for full setup, including the Capawesome Cloud tools.

## Procedures

### Step 1: Check the CLI and Sign In

Check the CLI version:

```bash
npx --yes @capawesome/cli doctor
```

The first run of `npx @capawesome/cli` downloads the CLI and prints npm lines before the output of the command. In a shell with a terminal attached, `npx` asks `Ok to proceed? (y)` before it downloads a package. An agent cannot answer that, so put `--yes` right after `npx` for the first run. This `--yes` belongs to `npx` and stands before the package name.

Read the line `CLI version: <version>`. This skill matches version `4.30.0`. If the version is lower, run every command of this skill as `npx --yes @capawesome/cli@latest <command>`. Do not change a global installation without asking the user.

Check the login:

```bash
npx @capawesome/cli whoami
```

- Output `Logged in as <email>.`: continue with Step 2.
- Output `Not logged in.` or `Token is invalid. Please sign in again.`: the login needs the user. Ask the user to run this command in their own terminal and to confirm when it is done. The command asks questions and opens a browser, so an agent cannot run it:

```bash
npx @capawesome/cli login
```

Alternative for a machine without a browser: the user creates an API token at https://console.cloud.capawesome.io/settings/tokens. The user sets `CAPAWESOME_TOKEN` in the terminal or shell profile that starts the agent, then restarts the agent. The CLI reads `CAPAWESOME_CLOUD_TOKEN` and `CAPAWESOME_TOKEN` only when no login is stored.

If the output was `Token is invalid. Please sign in again.`, run `npx @capawesome/cli logout` first. A saved login wins over the variables, so a stale one keeps failing until it is removed.

Then run `npx @capawesome/cli whoami` again.

### Step 2: Select the Organization

If the user gave the ID of the organization, use it as `<ORGANIZATION_ID>` and do not list the organizations. Otherwise list them:

```bash
npx @capawesome/cli organizations:list --json
```

The output holds every organization that the account can see. Use only `id` and `name` of each entry. Do not repeat other fields to the user.

- The user named the organization: use the `id` of the entry with that name. Do not ask again.
- One entry: use its `id` as `<ORGANIZATION_ID>`.
- More than one entry: ask the user which organization to use. Show only the names.
- No entry: ask the user for a name, then run `npx @capawesome/cli organizations:create --name "<NAME>" --json` and read `id`.

### Step 3: Create or Select the App

First look for an app ID that the project already uses. Use the first one found as `<APP_ID>` and skip the creation:

- `appId` under `plugins.LiveUpdate` in `capacitor.config.ts` or `capacitor.config.json`.
- `appId` under `cloud.apps` in `capawesome.config.json`.
- The preference `APP_ID` in `config.xml` (Cordova).

Otherwise list the apps of the organization:

```bash
npx @capawesome/cli apps:list --organization-id <ORGANIZATION_ID> --json
```

Decide the name of the app first. A name that the user gave for the app wins. Without one, take the name from `appName` in the Capacitor configuration, from `<name>` in `config.xml`, or from `name` in `package.json`. If an app with this name is in the list, ask the user whether to use it. If not, create the app:

```bash
npx @capawesome/cli apps:create --name "<APP_NAME>" --organization-id <ORGANIZATION_ID> --type capacitor --json
```

Use `--type cordova` for a Cordova app, `--type android` or `--type ios` for a native project. The output is `{ "id": "<APP_ID>" }`. Use this ID in all later steps. The app page is `https://console.cloud.capawesome.io/apps/<APP_ID>`.

### Step 4: Identify the Workflow

Map the request of the user to a workflow. Ask only if the request fits none of the rows.

| Request of the user | Workflow |
| --- | --- |
| Ship web changes without a store release, OTA updates, hot updates | Live Updates |
| Build the iOS or Android app in the cloud, get an APK, AAB or IPA, build iOS without a Mac | Native Builds |
| Build on every push, on a branch, or on a tag. "Automation". No pipeline file wanted | Automations |
| Publish to the stores, TestFlight, Google Play, send a build to testers | App Store Publishing. Needs a signed build from Native Builds first |
| Trigger builds or updates from GitHub Actions, GitLab CI/CD, Azure DevOps, or Bitbucket Pipelines | CI/CD with an External Pipeline |

Several workflows can apply. Run them in this order: Live Updates or Native Builds, then App Store Publishing, then Automations.

### Live Updates

Read `references/live-updates.md` first. It detects the framework and routes to `references/live-updates-capacitor.md` or `references/live-updates-cordova.md`. The procedures cover:

- Installing and configuring the Live Update plugin
- Rollback protection with `ready()`
- Update logic (Always Latest, Manual Sync, Force Update)
- The iOS privacy manifest (only with version 8 or older of the plugin)
- Version handling with versioned channels or versioned bundles
- An optional test on a device, only when no released app holds the plugin yet
- Publishing the first bundle with `apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --yes --json`
- Shipping a new native build

Facts to keep in mind:

- Capawesome Cloud creates a channel named `default` for every new app.
- Installing the plugin and the edits in `android/` and `ios/` are native changes. Devices get live updates only after a new native build with these changes is installed. Tell the user.
- A test bundle must never be live on a channel that released apps read. The procedure tests only when no released app holds the plugin, and its publish step then replaces the test bundle with the clean web build. Never skip the publish step after a test.
- `apps:liveupdates:generatesigningkey` replaces an existing key pair without a question. Never run it before the check in `references/live-update-advanced-topics.md`.
- The Analytics page of the app shows applied, failed, and rolled back updates. See `references/live-update-advanced-topics.md`.

### Native Builds

Read `references/native-builds.md` for the full procedure. It covers:

- Choosing the build source: the connected Git repository (`--git-ref`) or the local folder (`--path`)
- Connecting the Git repository with `apps:link`
- The first unsigned build (Android `debug`, iOS `simulator`)
- Reading the build state, the logs, and the failure summary
- Downloading artifacts, running a build on an emulator or simulator, and share links
- Signing certificates, environments, native configurations, build hooks, and build settings
- Build presets, which save the settings of a build and start it again with `--preset`

Facts to keep in mind:

- A Git build uses the code that is pushed to the remote repository. Local changes that are not committed and pushed are not part of the build.
- Connecting Git is optional. `--path .` uploads the local folder instead.

### Automations

Read `references/automations.md` for the full procedure. An automation starts a build inside Capawesome Cloud when a branch is pushed or a tag is created. It needs no pipeline file and no stored API token. It covers:

- Checking that the Git repository is connected
- Creating the automation with `apps:automations:create`
- Trigger patterns, commit message filters, and skip keywords
- Attaching a certificate, an environment, a store destination, or Live Update channels
- Verifying, changing, and deleting an automation

Use an external pipeline (next section) only when the user asks for one, when the build must be a step of an existing pipeline, or when the repository uses a Git (HTTP/S) connection.

### App Store Publishing

Read `references/app-store-publishing.md` for the full procedure. It covers:

- Destinations for App Store Connect, Google Play, Huawei AppGallery, and Firebase App Distribution
- The credentials that the user must create
- Deploying a signed build with `apps:deployments:create`, or building and deploying in one command
- Release notes, TestFlight beta groups, and App Review
- Tracking a deployment

A store submission needs a signed build. If the app has no signing certificate yet, do the signing part of `references/native-builds.md` first.

### CI/CD with an External Pipeline

Use this when a pipeline outside of Capawesome Cloud starts the work with the CLI and an API token.

- Native builds: read `references/native-build-ci-cd-integrations.md`.
- Live updates: read `references/live-update-ci-cd-integrations.md`.

## Error Handling

### CLI

- `You must be logged in to run this command.` → Do Step 1.
- `You must provide ... when running in non-interactive environment.` → A required option is missing. Add it. See `references/cli-commands.md`.
- A command waits for input → Stop it. Run it again with all required options and `--yes`.
- `Your token is no longer valid. Please sign in again.` → Do Step 1.
- An option is not known to the CLI → The installed CLI is older than `4.30.0`. Use `npx --yes @capawesome/cli@latest <command>`.
- `npx` prints `Ok to proceed? (y)` and waits → Stop the command. Run it again with `--yes` right after `npx`: `npx --yes @capawesome/cli <command>`.

### Native Builds and Automations

- Build failed → Run `npx @capawesome/cli apps:builds:failure-summary --app-id <APP_ID> --build-id <BUILD_ID>` and read `references/build-troubleshooting.md`.
- `No <provider> git connection found in the organization.` → The user must create a Git connection in the Console. See `references/native-builds.md`.
- `Unsupported git provider for hostname` → `apps:link` does not know the host. See `references/native-builds.md`.
- The build does not contain a local change → The change is not pushed. Push it, or build with `--path .`.
- `invalid source release: 21` → Set the `JAVA_VERSION` variable to `17` or `21`. Read `references/build-troubleshooting.md`.
- `JavaScript heap out of memory` → Set the `NODE_OPTIONS` variable to `--max-old-space-size=4096`. Read `references/build-troubleshooting.md`.
- Missing signing certificate → Upload one with `apps:certificates:create`. Read `references/certificates-android.md` or `references/certificates-ios.md`.
- Expired provisioning profile → Create a new one and upload it again. Read `references/certificates-ios.md`.
- Web build step fails → Check that `package.json` has a `capawesome:build` or `build` script. Read `references/build-configuration.md`.
- An automation does not start a build → Read the troubleshooting part of `references/automations.md`.

### Live Updates

- `npx cap sync` fails (Capacitor) → Check that the plugin version matches the Capacitor version in `package.json`.
- No update reaches the device → Run `npx @capawesome/cli apps:devices:probe --app-id <APP_ID> --device-id <DEVICE_ID> --json`. Read the debugging part of `references/live-update-advanced-topics.md`.
- Bundles are not applied or the app goes back to the built-in bundle → `ready()` is not called before `readyTimeout`/`READY_TIMEOUT` ends. Call it early at app start (in Cordova inside the `deviceready` listener).
- No update with `autoUpdateStrategy: "background"` / `AUTO_UPDATE_STRATEGY=background` → The check runs at most every 15 minutes. Force-close and restart the app.
- **Cordova:** preference changes have no effect → Cordova reads preferences only when a platform is added. Run `cordova platform rm <platform>` and then `cordova platform add <platform>`.
- **Cordova:** updates never apply → The plugin needs the default WebView scheme. `config.xml` must not set `Scheme=file` or `AndroidInsecureFileModeEnabled=true`. Remove `cordova-plugin-ionic-webview`.
- **Electron:** `npx cap sync electron` does nothing → It resolves to the unrelated `electron` npm package. Run `npx cap sync @capawesome/capacitor-electron`.
- **Electron:** a `manifest` bundle is not delivered → Electron devices only receive `zip` bundles. Upload with the default `--artifact-type zip`.
- **Electron:** every release reports app version `0.0.0` → Raise `version` in `electron/package.json` for every desktop release.
- Read `references/live-update-plugin-api.md` for the SDK API and `references/live-update-faq.md` for compliance, billing, and limits.

### App Store Publishing

- Destination creation fails → Check the credentials. Read `references/apple-app-store-credentials.md` or `references/google-play-store-credentials.md`.
- Deployment failed → Run `npx @capawesome/cli apps:deployments:failure-summary --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>` and `npx @capawesome/cli apps:deployments:logs --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>`.
- iOS build does not appear in TestFlight → Apple needs time to process the build. Other causes: the build number was not raised, privacy descriptions are missing in `Info.plist`, or the account has too few rights.
- Google Play deployment fails → The first version must be uploaded by hand. The service account needs the Release permissions.
- Cancel a running deployment → `npx @capawesome/cli apps:deployments:cancel --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>`.
- More cases: read the troubleshooting part of `references/app-store-publishing.md`.

## Related Skills

- **`capawesome-cli`**: the full Capawesome CLI command reference, project configuration, and CI/CD details.
- **`capawesome-mcp`**: connect an MCP client to the hosted Capawesome MCP server for current documentation and Capawesome Cloud management.
- **`capacitor-plugins`**: install and configure Capacitor plugins, including `@capawesome/capacitor-live-update` and the Premium SDKs.
- **`capacitor-platforms`**: add and configure the `@capawesome/capacitor-electron` desktop platform that receives Live Updates.
- **`capacitor-app-development`**: general Capacitor development topics, CI/CD patterns, and troubleshooting.
- **`capacitor-in-app-purchases`**: set up in-app purchases and subscriptions before publishing to the stores.
- **`ionic-appflow-migration`**: migrate an Ionic Appflow project to Capawesome Cloud.
- **`capgo-cloud-migration`**: migrate a Capgo project to Capawesome Cloud.
