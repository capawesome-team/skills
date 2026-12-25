# CLI Commands Reference

Reference for every command of the Capawesome CLI (`@capawesome/cli`) version **4.30.0**.

Usage: `npx @capawesome/cli <command> [options]`

Public reference: https://capawesome.io/docs/cloud/cli/commands.md

## Contents

- Rules for a Run Without Terminal Questions
- Authentication
- Organizations
- Apps
- Automations
- Build Presets
- Builds
- Certificates
- Channels
- Native Configurations
- Deployments
- Destinations
- Devices
- Environments
- Live Updates
- API and Utility
- Deprecated Commands

## Rules for a Run Without Terminal Questions

The CLI asks questions only when standard input and standard output are both a terminal and the `CI` environment variable is not set. In every other shell a missing required value ends the command with an error and exit code `1`. An agent shell can be either kind. Follow these rules in both cases:

1. Pass every value listed under **Required** for a command.
2. Add `--yes` where the command has it. It skips confirmation questions and optional questions.
3. Add `--json` where the command has it and the result is needed for a later step.
4. Pass only options that the command lists. Not every command has `--yes` or `--json`.
5. Never pass a secret as plain text. Use an environment variable reference such as `--password "$ANDROID_KEYSTORE_PASSWORD"`.
6. `apps:builds:create` and `apps:deployments:create` wait for the job unless `--detached` is set. When the job fails, they ask in a terminal whether to explain the failure. Avoid the question with `--detached` or with `--failure-summary`.

Output rules:

- Commands that only read (`apps:list`, `apps:builds:get`, `apps:channels:list` and similar) print only JSON when `--json` is set.
- Commands that do work (`apps:builds:create`, `apps:liveupdates:upload`, `apps:liveupdates:create`, `apps:deployments:create`) print progress lines first. The JSON object is the last block of the output and starts with a line that holds only `{`.
- Exit code `0` means success. Any other exit code means failure.
- Every command accepts `--help`.

Check the installed version:

```bash
npx --yes @capawesome/cli doctor
```

The first run downloads the CLI and prints npm lines first. In a terminal `npx` asks `Ok to proceed? (y)` before a download. The `--yes` right after `npx` avoids that question. It belongs to `npx`, not to the CLI.

The output holds the line `CLI version: <version>`. If the version is lower than `4.30.0`, run the commands as `npx --yes @capawesome/cli@latest <command>`. This uses the newest release and does not change the installed copy.

## Authentication

The CLI reads its token in this order: the token stored by `login`, then the environment variable `CAPAWESOME_CLOUD_TOKEN`, then the environment variable `CAPAWESOME_TOKEN`.

### whoami

```bash
npx @capawesome/cli whoami
```

Prints `Logged in as <email>.` and exits with `0`. Prints `Not logged in.` or `Token is invalid. Please sign in again.` and exits with `1`.

### login

```bash
npx @capawesome/cli login
npx @capawesome/cli login --token "$CAPAWESOME_TOKEN"
```

Options:

- `--token`: API token. Create one at https://console.cloud.capawesome.io/settings/tokens.

Without `--token` the command asks questions and opens a browser. It needs a terminal with a person in front of it. In a shell without a terminal it fails with `You must provide a token when running in non-interactive environment.`

### logout

```bash
npx @capawesome/cli logout
```

## Organizations

### organizations:list

```bash
npx @capawesome/cli organizations:list --json
```

Options: `--json`, `--limit`, `--offset`. Prints an array of organizations. Each entry holds `id` and `name`.

### organizations:get

```bash
npx @capawesome/cli organizations:get --organization-id <ORGANIZATION_ID> --json
```

Required: `--organization-id`. Options: `--json`.

### organizations:create

```bash
npx @capawesome/cli organizations:create --name "<NAME>" --json
```

Required: `--name`. Options: `--json`. JSON output: `{ "id": "<ORGANIZATION_ID>" }`.

## Apps

### apps:create

```bash
npx @capawesome/cli apps:create --name "<APP_NAME>" --organization-id <ORGANIZATION_ID> --type capacitor --json
```

Required: `--name`, `--organization-id`.

Options:

- `--json`: Print `{ "id": "<APP_ID>" }`.
- `--link`: Connect the new app to the local Git repository. Same effect as `apps:link` after the creation.
- `--name`: Name of the app.
- `--organization-id`: ID of the organization.
- `--type`: `android`, `capacitor`, `cordova` or `ios`. Defaults to `capacitor`.
- `--yes`, `-y`: Skip the question about connecting a Git repository.

### apps:list

```bash
npx @capawesome/cli apps:list --organization-id <ORGANIZATION_ID> --json
```

Required: `--organization-id`. Options: `--json`, `--limit`, `--offset`. Each entry holds `id`, `name`, `organizationId` and `type`.

### apps:get

```bash
npx @capawesome/cli apps:get --app-id <APP_ID> --json
```

Required: `--app-id`. Options: `--json`.

### apps:update

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --stack macos-tahoe --json
```

Required: `--app-id`.

Options:

- `--channel`: Name of the default Live Update channel. An empty string clears it.
- `--channel-discovery`: `true` or `false`. Turns channel discovery on or off.
- `--configuration`: Name of the default native configuration. An empty string clears it.
- `--environment`: Name of the default environment. An empty string clears it.
- `--json`: Print the updated app.
- `--name`: New name of the app.
- `--next-build-number`: Next build number. Must be greater than the latest build number.
- `--stack`: Default build stack. `macos-sequoia`, `macos-tahoe` or `macos-golden-gate`. An empty string restores the Capawesome Cloud default.
- `--type`: `android`, `capacitor`, `cordova` or `ios`.

### apps:link

```bash
npx @capawesome/cli apps:link --app-id <APP_ID>
```

Connects the Git repository of the current folder to the app. Run it inside the project folder.

Required: `--app-id`.

Options:

- `--app-id`: ID of the app.
- `--git-connection-id`: ID of the Git connection to use. Defaults to the first Git connection of the organization for the Git provider of the repository. The first one can be a broken one or the one of another account. Choose the connection as shown in Step 2 of `native-builds.md` and pass its ID.

Behavior:

- Reads the repository from `git remote get-url origin`.
- Knows these hosts: `github.com`, `gitlab.com`, `bitbucket.org`, `dev.azure.com`, `ssh.dev.azure.com` and `<name>.visualstudio.com`. Any other host fails with `Unsupported git provider for hostname "<host>".`
- Fails with `No <provider> git connection found in the organization.` when the organization has no Git connection for the provider. The message holds the Console URL where a person creates the connection.
- Prints `Repository connected successfully.`

### apps:unlink

```bash
npx @capawesome/cli apps:unlink --app-id <APP_ID> --yes
```

Required: `--app-id`. Options: `--yes`, `-y`.

### apps:transfer

```bash
npx @capawesome/cli apps:transfer --app-id <APP_ID> --organization-id <TARGET_ORGANIZATION_ID> --yes
```

Required: `--app-id`, `--organization-id`. Options: `--yes`, `-y`.

### apps:delete

```bash
npx @capawesome/cli apps:delete --app-id <APP_ID> --yes
```

Required: `--app-id`. Options: `--yes`, `-y`. Ask the user before running it.

### apps:import

Imports apps from an Ionic Appflow export.

```bash
npx @capawesome/cli apps:import --file <EXPORT_ZIP> --organization-id <ORGANIZATION_ID> --ionic-app-type capacitor --dry-run --json
```

Required: `--file`, `--organization-id`.

Options:

- `--dry-run`: Preview the import. Creates nothing.
- `--file`: Path to the export file (`.zip`).
- `--include`: Name or ID of an app to import. Repeat it or pass a comma-separated list. Defaults to all apps.
- `--ionic-app-type`: `capacitor` or `cordova`. The real type of apps that were exported with the type `ionic`. Pass it to avoid a question per app.
- `--json`: Output in JSON format.
- `--organization-id`: ID of the organization to import into.

## Automations

Read `automations.md` for the procedure.

### apps:automations:create

```bash
npx @capawesome/cli apps:automations:create \
  --app-id <APP_ID> \
  --name "<AUTOMATION_NAME>" \
  --platform android \
  --type debug \
  --trigger-type branch \
  --trigger-pattern "release/*" \
  --json
```

Required: `--app-id`, `--name`, `--trigger-type`, `--platform`. The platform is taken from the app when the app type is `android` or `ios`.

Options:

- `--certificate`: Name of the signing certificate for the build.
- `--channel`: Name of a Live Update channel to deploy to. Web only. Repeat it or pass a comma-separated list.
- `--commit-message-pattern`: Only trigger for commits whose message matches this pattern. Branch triggers only.
- `--configuration`: Name of the native configuration. Android and iOS only.
- `--destination`: Name of the destination to deploy to. Android and iOS only.
- `--environment`: Name of the environment for the build.
- `--json`: Print `{ "id": "<AUTOMATION_ID>" }`.
- `--name`: Name of the automation.
- `--platform`: `android`, `ios` or `web`.
- `--stack`: `macos-sequoia`, `macos-tahoe` or `macos-golden-gate`.
- `--trigger-pattern`: Only trigger for branches or tags that match this pattern. A leading `!` excludes. Repeat it for more patterns. Defaults to all.
- `--trigger-type`: `branch` or `tag`.
- `--type`: `app-store`, `ad-hoc`, `debug`, `development`, `enterprise`, `release` or `simulator`.

### apps:automations:list

```bash
npx @capawesome/cli apps:automations:list --app-id <APP_ID> --json
```

Required: `--app-id`. Options: `--json`, `--limit`, `--offset`, `--platform` (`android`, `ios` or `web`).

Each entry holds `id`, `name`, `enabled`, `platform`, `triggerType`, `triggerPatterns`, `commitMessagePattern`, `buildType`, `buildStack`, `appCertificateId`, `appChannelIds`, `appConfigurationId`, `appDestinationId`, `appEnvironmentId` and `lastTriggeredAt`.

### apps:automations:get

```bash
npx @capawesome/cli apps:automations:get --app-id <APP_ID> --name "<AUTOMATION_NAME>" --json
```

Required: `--app-id` and one of `--automation-id` or `--name`. Options: `--json`.

### apps:automations:update

```bash
npx @capawesome/cli apps:automations:update --app-id <APP_ID> --automation-id <AUTOMATION_ID> --trigger-pattern "release/*" --json
```

Required: `--app-id`, `--automation-id`.

Options: the same as `apps:automations:create`. `--name` sets a new name. It does not select the automation. An empty string clears `--certificate`, `--channel`, `--commit-message-pattern`, `--configuration`, `--destination`, `--environment`, `--stack`, `--trigger-pattern` and `--type`. JSON output: `{ "id": "<AUTOMATION_ID>" }`.

### apps:automations:delete

```bash
npx @capawesome/cli apps:automations:delete --app-id <APP_ID> --name "<AUTOMATION_NAME>" --yes
```

Required: `--app-id` and one of `--automation-id` or `--name`. Options: `--yes`, `-y`.

## Build Presets

A build preset saves the settings of a build under a name, for one platform. The name is unique per platform, so a lookup by name also needs `--platform`. Start a build from a preset with `apps:builds:create --preset`.

### apps:buildpresets:create

```bash
npx @capawesome/cli apps:buildpresets:create \
  --app-id <APP_ID> \
  --name "<BUILD_PRESET_NAME>" \
  --platform android \
  --type release \
  --git-ref main \
  --json
```

Required: `--app-id`, `--name`, `--platform`. The platform is taken from the app when the app type is `android` or `ios`. It cannot be changed later.

Options:

- `--certificate`: Name of the signing certificate for the build.
- `--channel`: Name of a Live Update channel to deploy to. Web only. Repeat it or pass a comma-separated list.
- `--configuration`: Name of the native configuration. Android and iOS only.
- `--destination`: Name of the destination to deploy to. Android and iOS only.
- `--environment`: Name of the environment for the build.
- `--git-ref`: Git branch, tag or commit SHA to build.
- `--json`: Print `{ "id": "<BUILD_PRESET_ID>" }`.
- `--name`: Name of the build preset.
- `--platform`: `android`, `ios` or `web`.
- `--stack`: `macos-sequoia`, `macos-tahoe` or `macos-golden-gate`.
- `--type`: `app-store`, `ad-hoc`, `debug`, `development`, `enterprise`, `release` or `simulator`.

### apps:buildpresets:list

```bash
npx @capawesome/cli apps:buildpresets:list --app-id <APP_ID> --json
```

Required: `--app-id`. Options: `--json`, `--limit`, `--offset`, `--platform` (`android`, `ios` or `web`).

Each entry holds `id`, `name`, `platform`, `gitRef`, `buildType`, `buildStack`, `appCertificateId`, `appChannelIds`, `appConfigurationId`, `appDestinationId` and `appEnvironmentId`.

### apps:buildpresets:get

```bash
npx @capawesome/cli apps:buildpresets:get --app-id <APP_ID> --name "<BUILD_PRESET_NAME>" --platform android --json
```

Required: `--app-id` and one of `--build-preset-id` or `--name`. `--name` needs `--platform`. Options: `--json`.

### apps:buildpresets:update

```bash
npx @capawesome/cli apps:buildpresets:update --app-id <APP_ID> --build-preset-id <BUILD_PRESET_ID> --git-ref release --json
```

Required: `--app-id`, `--build-preset-id`.

Options: the same as `apps:buildpresets:create`, without `--platform`. `--name` sets a new name. It does not select the build preset. An empty string clears `--certificate`, `--channel`, `--configuration`, `--destination`, `--environment`, `--git-ref`, `--stack` and `--type`. JSON output: `{ "id": "<BUILD_PRESET_ID>" }`.

### apps:buildpresets:delete

```bash
npx @capawesome/cli apps:buildpresets:delete --app-id <APP_ID> --name "<BUILD_PRESET_NAME>" --platform android --yes
```

Required: `--app-id` and one of `--build-preset-id` or `--name`. `--name` needs `--platform`. Options: `--yes`, `-y`.

## Builds

Read `native-builds.md` for the procedure.

### apps:builds:create

```bash
npx @capawesome/cli apps:builds:create \
  --app-id <APP_ID> \
  --platform android \
  --type debug \
  --git-ref main \
  --detached \
  --json \
  --yes
```

Required: `--app-id`, `--platform` and exactly one source: `--git-ref`, `--path` or `--url`. The platform is taken from the app when the app type is `android` or `ios`.

Options:

- `--aab`: Download the AAB file after the build. Android only. An optional file path may follow.
- `--apk`: Download the APK file after the build. Android only. An optional file path may follow.
- `--app`: Download the APP file, a zipped `.app` bundle. iOS simulator builds only. An optional file path may follow.
- `--app-id`: ID of the app.
- `--certificate`: Name of the signing certificate.
- `--channel`: Name of a Live Update channel to deploy to. Web only. Repeat it or pass a comma-separated list.
- `--configuration`: Name of the native configuration. Android and iOS only.
- `--destination`: Name of the destination to deploy to after the build. Android and iOS only.
- `--detached`: Exit right after the build is created. Do not wait for the end.
- `--environment`: Name of the environment.
- `--failure-summary`: Ask Capawesome Cloud Assist for a failure summary if the build fails.
- `--form-factor`: `mobile`, `watch`, `tv` or `automotive`. Selects the Android artifact that `--apk` and `--aab` download.
- `--git-ref`: Git branch, tag or commit SHA to build.
- `--ipa`: Download the IPA file after the build. iOS only. An optional file path may follow.
- `--json`: Print `{ "id": "<BUILD_ID>", "numberAsString": "<BUILD_NUMBER>" }` as the last block. With `--share` the object also holds `appBuildShare`.
- `--path`: Path to local source files to upload. A folder with a `package.json` file or a zip file. Experimental.
- `--platform`: `android`, `ios` or `web`.
- `--preset`: Name of the build preset to take the build settings from. It is found by this name and the platform of the build. Every other option replaces the value of the preset for this build. An option cannot remove a value of the preset. A preset with a destination cannot be combined with `--detached`.
- `--release-notes`: Release notes for the deployment (default text). Needs `--destination`.
- `--release-notes-file`: Path to a JSON file with release notes by locale, for example `{"default": "…", "de-DE": "…"}`. Needs `--destination`.
- `--release-notes-locale`: Translated release notes as `<locale>=<text>`. Repeat it for more locales. Needs `--destination`.
- `--share`: Create a public share link after the build succeeds.
- `--share-description`: Text for testers on the share page. Needs `--share`.
- `--share-expires-in-days`: Days until the share link expires. Needs `--share`.
- `--stack`: `macos-sequoia`, `macos-tahoe` or `macos-golden-gate`.
- `--type`: Android: `debug` or `release`. iOS: `simulator`, `development`, `ad-hoc`, `app-store` or `enterprise`. Web needs no type. Defaults to `debug` on Android and `simulator` on iOS.
- `--url`: URL of a zip file to use as build source. Experimental.
- `--variable`: Ad hoc environment variable as `key=value`. Repeat it for more.
- `--variable-file`: Path to a file with ad hoc environment variables in `.env` format.
- `--yes`, `-y`: Skip the questions about environment, certificate and native configuration.
- `--zip`: Download the zip file after the build. Web only. An optional file path may follow.

Rules:

- `--git-ref`, `--path` and `--url` exclude each other.
- `--detached` cannot be combined with `--apk`, `--aab`, `--ipa`, `--app`, `--zip`, `--destination`, `--failure-summary` or `--share`.
- `--channel` and `--destination` exclude each other. `--channel` works only with `--platform web`. `--destination` and `--configuration` do not work with `--platform web`.
- Without `--detached` the command prints the build log and waits. It exits with `1` when the build ends as `failed`, `canceled`, `rejected` or `timed_out`.
- The command prints `Build ID`, `Build Number` and `Build URL` (`https://console.cloud.capawesome.io/apps/<APP_ID>/builds/<BUILD_ID>`).

### apps:builds:get

```bash
npx @capawesome/cli apps:builds:get --app-id <APP_ID> --build-id <BUILD_ID> --json
```

Required: `--app-id`, `--build-id`. Options: `--json`.

With `--json` the output holds the build and its job. Read the state from `job.status`. Values: `queued`, `pending`, `in_progress`, `succeeded`, `failed`, `canceled`, `rejected`, `timed_out`. Other fields: `id`, `numberAsString`, `platform`, `type`, `gitRef`, `packageName`, `job.statusMessage`, `job.finishedAt`, `job.totalTimeInSeconds`.

### apps:builds:list

```bash
npx @capawesome/cli apps:builds:list --app-id <APP_ID> --platform android --limit 5 --json
```

Required: `--app-id`. Options: `--json`, `--limit`, `--number-as-string` (filter by build number), `--offset`, `--platform` (`android`, `ios` or `web`). With `--json` each build holds its job.

### apps:builds:logs

```bash
npx @capawesome/cli apps:builds:logs --app-id <APP_ID> --build-id <BUILD_ID>
```

Required: `--app-id`, `--build-id`. Prints the log of a finished build. For a running build it prints new lines until the build ends.

### apps:builds:failure-summary

```bash
npx @capawesome/cli apps:builds:failure-summary --app-id <APP_ID> --build-id <BUILD_ID>
```

Required: `--app-id` and one of `--build-id` or `--build-number`. Prints an explanation of a failed build from Capawesome Cloud Assist (AI). It can take up to a minute.

### apps:builds:download

```bash
npx @capawesome/cli apps:builds:download --app-id <APP_ID> --build-id <BUILD_ID> --apk ./app-debug.apk
```

Required: `--app-id`, `--build-id` and at least one artifact option.

Options:

- `--aab`: Download the AAB artifact. Android only. An optional file path may follow.
- `--apk`: Download the APK artifact. Android only. An optional file path may follow.
- `--app`: Download the APP artifact, a zipped `.app` bundle. iOS simulator builds only. An optional file path may follow.
- `--form-factor`: `mobile`, `watch`, `tv` or `automotive`. Without it the first artifact in this order is used.
- `--ipa`: Download the IPA artifact. iOS only. An optional file path may follow.
- `--zip`: Download the ZIP artifact. Web only. An optional file path may follow.

Fails when the build has not succeeded or when the artifact option does not fit the platform of the build.

### apps:builds:run

```bash
npx @capawesome/cli apps:builds:run --app-id <APP_ID> --build-id <BUILD_ID> --target-name "Pixel 8 Pro"
```

Downloads a succeeded build, starts a local Android emulator or iOS simulator, installs the app and launches it.

Required: `--app-id`, one of `--build-id` or `--build-number`, and one of `--target` or `--target-name`.

Options:

- `--build-number`: Number of the build, for example `42`.
- `--target`: ID of the target device. AVD ID on Android, UDID on iOS.
- `--target-name`: Name of the target device, for example `Pixel 8 Pro` or `iPhone 17 Pro`.
- `--target-name-sdk-version`: SDK version of the target device when `--target-name` is used, for example `35` for Android API 35 or `26.5` for iOS 26.5.

Rules: Android builds of type `debug` or `release` run on an emulator. iOS builds run only when the type is `simulator` and the machine is a Mac. Web builds cannot run.

### apps:builds:share

```bash
npx @capawesome/cli apps:builds:share --app-id <APP_ID> --build-id <BUILD_ID> --expires-in-days 7 --json
```

Required: `--app-id` and one of `--build-id` or `--build-number`.

Options: `--description`, `--expires-in-days`, `--json`. JSON output: `{ "id", "qrCodeUrl", "webUrl", "expiresAt" }`. Only succeeded builds can be shared.

### apps:builds:unshare

```bash
npx @capawesome/cli apps:builds:unshare --app-id <APP_ID> --build-id <BUILD_ID> --yes
```

Required: `--app-id` and one of `--build-id` or `--build-number`. Options: `--yes`, `-y`.

### apps:builds:cancel

```bash
npx @capawesome/cli apps:builds:cancel --app-id <APP_ID> --build-id <BUILD_ID>
```

Required: `--app-id`, `--build-id`.

## Certificates

### apps:certificates:create

```bash
npx @capawesome/cli apps:certificates:create \
  --app-id <APP_ID> \
  --name "<CERTIFICATE_NAME>" \
  --platform android \
  --file <PATH_TO_KEYSTORE> \
  --password "$ANDROID_KEYSTORE_PASSWORD" \
  --key-alias <KEY_ALIAS> \
  --key-password "$ANDROID_KEY_PASSWORD" \
  --yes \
  --json
```

Required: `--app-id`, `--name`, `--platform`, `--file`. Android and iOS also need `--password`. Android also needs `--key-alias`. The platform is taken from the app when the app type is `android` or `ios`.

Options:

- `--file`: Path to the certificate file. `.jks` or `.keystore` for Android, `.p12` for iOS, `.pem` for Web.
- `--json`: Print `{ "id": "<CERTIFICATE_ID>" }`.
- `--key-alias`: Key alias. Android only.
- `--key-password`: Key password. Android only.
- `--name`: Name of the certificate.
- `--password`: Password of the keystore or of the `.p12` file.
- `--platform`: `android`, `ios` or `web`.
- `--provisioning-profile`: Path to a `.mobileprovision` file. iOS only. Repeat it for more profiles.
- `--type`: Deprecated. The certificate type is detected automatically. Do not pass it.
- `--yes`, `-y`: Skip the optional questions for the key password and the provisioning profile.

### apps:certificates:list

```bash
npx @capawesome/cli apps:certificates:list --app-id <APP_ID> --platform ios --json
```

Required: `--app-id`. Options: `--json`, `--limit`, `--offset`, `--platform` (`android`, `ios` or `web`), `--type` (`development` or `production`).

### apps:certificates:get

```bash
npx @capawesome/cli apps:certificates:get --app-id <APP_ID> --name "<CERTIFICATE_NAME>" --platform android --json
```

Required: `--app-id` and either `--certificate-id` or both `--name` and `--platform`. Options: `--json`, `--type`.

### apps:certificates:update

```bash
npx @capawesome/cli apps:certificates:update --app-id <APP_ID> --certificate-id <CERTIFICATE_ID> --name "<NEW_NAME>"
```

Required: `--app-id`, `--certificate-id`. Options: `--key-alias`, `--key-password`, `--name`, `--password`. `--type` is deprecated.

### apps:certificates:delete

```bash
npx @capawesome/cli apps:certificates:delete --app-id <APP_ID> --name "<CERTIFICATE_NAME>" --platform android --yes
```

Required: `--app-id` and either `--certificate-id` or both `--name` and `--platform`. Options: `--type`, `--yes`, `-y`.

## Channels

### apps:channels:create

```bash
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL_NAME> --json
```

Required: `--app-id`, `--name`.

Options:

- `--ignore-errors`: Exit with `0` even when the creation fails, for example because the channel exists. Use it in pipelines.
- `--json`: Print `{ "id": "<CHANNEL_ID>" }`.
- `--name`: Name of the channel.
- `--protected`: Protect the channel. A protected channel only accepts signed bundles.
- `--expires-in-days`: Deprecated. Do not pass it.

### apps:channels:list

```bash
npx @capawesome/cli apps:channels:list --app-id <APP_ID> --json
```

Required: `--app-id`. Options: `--json`, `--limit`, `--offset`.

### apps:channels:get

```bash
npx @capawesome/cli apps:channels:get --app-id <APP_ID> --name <CHANNEL_NAME> --json
```

Required: `--app-id` and one of `--channel-id` or `--name`. Options: `--json`.

### apps:channels:update

```bash
npx @capawesome/cli apps:channels:update --app-id <APP_ID> --channel-id <CHANNEL_ID> --name <NEW_NAME>
```

Required: `--app-id`, `--channel-id`. Options: `--name`, `--protected`.

### apps:channels:pause

```bash
npx @capawesome/cli apps:channels:pause --app-id <APP_ID> --channel <CHANNEL_NAME>
```

Required: `--app-id`, `--channel`. Devices of a paused channel get no update.

### apps:channels:resume

```bash
npx @capawesome/cli apps:channels:resume --app-id <APP_ID> --channel <CHANNEL_NAME>
```

Required: `--app-id`, `--channel`.

### apps:channels:delete

```bash
npx @capawesome/cli apps:channels:delete --app-id <APP_ID> --name <CHANNEL_NAME> --yes
```

Required: `--app-id` and one of `--channel-id` or `--name`. Options: `--yes`, `-y`.

## Native Configurations

A native configuration sets the app name and the package name of a native build.

### apps:configurations:create

```bash
npx @capawesome/cli apps:configurations:create --app-id <APP_ID> --name staging --display-name "My App (Staging)" --package-name com.example.app.staging --json
```

Required: `--app-id`, `--name`.

Options:

- `--display-name`: App name that is shown on the home screen.
- `--json`: Print `{ "id": "<CONFIGURATION_ID>" }`.
- `--name`: Name of the native configuration.
- `--package-name`: Package name of the app. Application ID on Android, bundle ID on iOS.

### apps:configurations:list

```bash
npx @capawesome/cli apps:configurations:list --app-id <APP_ID> --json
```

Required: `--app-id`. Options: `--json`, `--limit`, `--offset`.

### apps:configurations:get

```bash
npx @capawesome/cli apps:configurations:get --app-id <APP_ID> --name staging --json
```

Required: `--app-id` and one of `--configuration-id` or `--name`. Options: `--json`.

### apps:configurations:update

```bash
npx @capawesome/cli apps:configurations:update --app-id <APP_ID> --configuration-id <CONFIGURATION_ID> --display-name "My App" --json
```

Required: `--app-id`, `--configuration-id`. Options: `--display-name`, `--json`, `--name`, `--package-name`. An empty string clears `--display-name` or `--package-name`.

### apps:configurations:delete

```bash
npx @capawesome/cli apps:configurations:delete --app-id <APP_ID> --name staging --yes
```

Required: `--app-id` and one of `--configuration-id` or `--name`. Options: `--yes`, `-y`.

## Deployments

A deployment sends a build to a destination (Android and iOS) or to a Live Update channel (Web).

### apps:deployments:create

```bash
npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --destination "<DESTINATION_NAME>" --json
```

Required: `--app-id`, one of `--build-id` or `--build-number`, and `--destination` for an Android or iOS build or `--channel` for a Web build.

Options:

- `--build-id`: ID of the build to deploy.
- `--build-number`: Number of the build to deploy, for example `42`.
- `--channel`: Name of the channel to deploy to. Web only.
- `--destination`: Name of the destination to deploy to. Android and iOS only.
- `--detached`: Exit right after the deployment is created.
- `--failure-summary`: Ask Capawesome Cloud Assist for a failure summary if the deployment fails.
- `--json`: Print `{ "id": "<DEPLOYMENT_ID>" }` as the last block.
- `--release-notes`: Release notes (default text). Android and iOS only.
- `--release-notes-file`: Path to a JSON file with release notes by locale. The file must hold a `default` key. Cannot be combined with the other two release notes options.
- `--release-notes-locale`: Translated release notes as `<locale>=<text>`. Repeat it for more locales. Needs `--release-notes`.

Behavior: for an Android or iOS build the command waits for the end of the deployment and exits with `1` when it fails. With `--detached` it does not wait. For a Web build it never waits. The command prints `Deployment ID` and `Deployment URL` (`https://console.cloud.capawesome.io/apps/<APP_ID>/deployments/<DEPLOYMENT_ID>`).

### apps:deployments:get

```bash
npx @capawesome/cli apps:deployments:get --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID> --json
```

Required: `--app-id`, `--deployment-id`. Options: `--json`. With `--json` the output holds the build (`appBuild`) and the job. Read the state from `job.status`.

### apps:deployments:list

```bash
npx @capawesome/cli apps:deployments:list --app-id <APP_ID> --limit 5 --json
```

Required: `--app-id`. Options: `--build-id`, `--channel-id`, `--destination-id`, `--json`, `--limit`, `--offset`.

### apps:deployments:logs

```bash
npx @capawesome/cli apps:deployments:logs --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
```

Required: `--app-id`, `--deployment-id`.

### apps:deployments:failure-summary

```bash
npx @capawesome/cli apps:deployments:failure-summary --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
```

Required: `--app-id`, `--deployment-id`.

### apps:deployments:cancel

```bash
npx @capawesome/cli apps:deployments:cancel --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
```

Required: `--app-id`, `--deployment-id`.

## Destinations

Read `app-store-publishing.md` for the procedure.

### apps:destinations:create

```bash
npx @capawesome/cli apps:destinations:create \
  --app-id <APP_ID> \
  --name "<DESTINATION_NAME>" \
  --platform android \
  --type google-play \
  --android-package-name <PACKAGE_NAME> \
  --google-play-track internal \
  --android-build-artifact-type aab \
  --android-release-status draft \
  --google-service-account-key-file <PATH_TO_JSON_KEY> \
  --json
```

Always required: `--app-id`, `--name`, `--platform`. The platform is taken from the app when the app type is `android` or `ios`. Pass `--type` as well. In a shell without a terminal it defaults to `google-play` for Android and `apple-app-store-connect` for iOS.

Required per type:

| `--type` | Platform | Required options |
| --- | --- | --- |
| `apple-app-store-connect` with API key | `ios` | `--apple-team-id`, `--apple-api-key-file`, `--apple-api-key-id`, `--apple-issuer-id` |
| `apple-app-store-connect` with password | `ios` | `--apple-team-id`, `--apple-id`, `--apple-app-id`, `--apple-app-password` |
| `google-play` | `android` | `--google-play-track`, `--android-package-name`, `--android-build-artifact-type`, `--android-release-status`, `--google-service-account-key-file` |
| `huawei-appgallery` | `android` | `--huawei-app-id`, `--huawei-client-id`, `--huawei-client-secret`, `--android-build-artifact-type`, `--android-release-status` |
| `firebase-app-distribution` | `android` or `ios` | `--firebase-app-id`, `--google-service-account-key-file`, and `--android-build-artifact-type` on Android. Also pass `--firebase-tester-group`. In a terminal the CLI asks for it otherwise. |

Options:

- `--json`: Print `{ "id": "<DESTINATION_ID>" }`.
- `--name`: Name of the destination.
- `--platform`: `android` or `ios`.
- `--type`: `apple-app-store-connect`, `firebase-app-distribution`, `google-play` or `huawei-appgallery`. The value `app-store-connect` is deprecated.
- `--android-build-artifact-type`: `aab` or `apk`.
- `--android-package-name`: Android package name.
- `--android-release-status`: `completed` or `draft`.
- `--google-play-track`: Google Play track, for example `internal`, `alpha`, `beta` or `production`.
- `--google-service-account-key-file`: Path to the Google service account key JSON file.
- `--apple-api-key-file`: Path to the Apple API key (`.p8`) file.
- `--apple-api-key-id`: Apple API Key ID.
- `--apple-app-id`: Apple App ID (the numeric Apple-ID of the app).
- `--apple-app-password`: Apple app-specific password.
- `--apple-beta-group`: Name of an external TestFlight beta group. Repeat it or pass a comma-separated list. Needs an API key.
- `--apple-id`: Apple ID (email address).
- `--apple-issuer-id`: Apple Issuer ID.
- `--apple-reject-if-possible`: Cancel a submission that waits for review before the new build is submitted. Pass `false` to turn it off.
- `--apple-release-type`: `manual` or `after-approval`.
- `--apple-submit-for-review`: Submit the build for App Review after the upload. Pass `false` to turn it off. Needs an API key.
- `--apple-team-id`: Apple Team ID.
- `--default-language`: Language of the default release notes text, for example `en-US`. Google Play and Huawei AppGallery only.
- `--firebase-app-id`: Firebase app ID.
- `--firebase-tester-group`: Alias of a Firebase tester group. Repeat it or pass a comma-separated list.
- `--huawei-app-id`: Huawei AppGallery app ID.
- `--huawei-client-id`: Huawei AppGallery Connect API client ID.
- `--huawei-client-secret`: Huawei AppGallery Connect API client secret.

### apps:destinations:list

```bash
npx @capawesome/cli apps:destinations:list --app-id <APP_ID> --json
```

Required: `--app-id`. Options: `--json`, `--limit`, `--offset`, `--platform` (`android` or `ios`).

### apps:destinations:get

```bash
npx @capawesome/cli apps:destinations:get --app-id <APP_ID> --name "<DESTINATION_NAME>" --platform ios --json
```

Required: `--app-id` and either `--destination-id` or both `--name` and `--platform`. Options: `--json`.

### apps:destinations:update

```bash
npx @capawesome/cli apps:destinations:update --app-id <APP_ID> --destination-id <DESTINATION_ID> --google-play-track production
```

Required: `--app-id`, `--destination-id`. `--name` sets a new name. It does not select the destination.

Options: `--name`, `--android-build-artifact-type`, `--android-package-name`, `--android-release-status`, `--app-apple-api-key-id`, `--app-google-service-account-key-id`, `--apple-api-key-id`, `--apple-app-id`, `--apple-app-password`, `--apple-beta-group`, `--apple-id`, `--apple-issuer-id`, `--apple-reject-if-possible`, `--apple-release-type`, `--apple-submit-for-review`, `--apple-team-id`, `--default-language`, `--firebase-app-id`, `--firebase-tester-group`, `--google-play-track`, `--huawei-app-id`, `--huawei-client-id`, `--huawei-client-secret`.

Pass `--apple-beta-group=` or `--firebase-tester-group=` to remove all groups. Pass `--default-language=` to clear the language. The command has no option for a new `.p8` file or a new service account key file. Replace a key file on the Destinations page of the Capawesome Cloud Console, or create a new destination.

### apps:destinations:delete

```bash
npx @capawesome/cli apps:destinations:delete --app-id <APP_ID> --name "<DESTINATION_NAME>" --platform ios --yes
```

Required: `--app-id` and either `--destination-id` or both `--name` and `--platform`. Options: `--yes`, `-y`.

## Devices

A device is one installation of the app that has checked for a live update.

### apps:devices:probe

```bash
npx @capawesome/cli apps:devices:probe --app-id <APP_ID> --device-id <DEVICE_ID> --json
```

Checks whether a device would receive a live update. Required: `--app-id`, `--device-id`. Options: `--json`. The JSON output holds `result` (`available`, `up_to_date` or `skipped`), `reason` (set when the result is `skipped`), `channelName` and `bundle` (`{ "id" }` or `null`).

### apps:devices:forcechannel

```bash
npx @capawesome/cli apps:devices:forcechannel --app-id <APP_ID> --device-id <DEVICE_ID> --channel <CHANNEL_NAME>
```

Required: `--app-id`, `--device-id`, `--channel`. Repeat `--device-id` for more devices. A forced channel wins over every channel that the app sets.

### apps:devices:unforcechannel

```bash
npx @capawesome/cli apps:devices:unforcechannel --app-id <APP_ID> --device-id <DEVICE_ID>
```

Required: `--app-id`, `--device-id`. Repeat `--device-id` for more devices.

### apps:devices:delete

```bash
npx @capawesome/cli apps:devices:delete --app-id <APP_ID> --device-id <DEVICE_ID> --yes
```

Required: `--app-id`, `--device-id`. Options: `--yes`, `-y`.

## Environments

Read `environments.md` for the procedure.

### apps:environments:create

```bash
npx @capawesome/cli apps:environments:create --app-id <APP_ID> --name production --json
```

Required: `--app-id`, `--name`. Options: `--json`. JSON output: `{ "id": "<ENVIRONMENT_ID>" }`.

### apps:environments:list

```bash
npx @capawesome/cli apps:environments:list --app-id <APP_ID> --json
```

Required: `--app-id`. Options: `--json`, `--limit`, `--offset`.

### apps:environments:get

```bash
npx @capawesome/cli apps:environments:get --app-id <APP_ID> --name production --json
```

Required: `--app-id` and one of `--environment-id` or `--name`. Options: `--json`.

### apps:environments:set

```bash
npx @capawesome/cli apps:environments:set --app-id <APP_ID> --name production --variable "API_URL=https://api.example.com" --secret-file .env.secrets
```

Required: `--app-id`, one of `--environment-id` or `--name`, and at least one variable or secret.

Options:

- `--variable`: Variable as `key=value`. Repeat it for more.
- `--variable-file`: Path to a file with variables in `.env` format.
- `--secret`: Secret as `key=value`. Repeat it for more.
- `--secret-file`: Path to a file with secrets in `.env` format.

### apps:environments:unset

```bash
npx @capawesome/cli apps:environments:unset --app-id <APP_ID> --name production --variable API_URL --secret API_KEY
```

Required: `--app-id` and one of `--environment-id` or `--name`. Options: `--variable` (key to remove, repeatable), `--secret` (key to remove, repeatable).

### apps:environments:delete

```bash
npx @capawesome/cli apps:environments:delete --app-id <APP_ID> --name production --yes
```

Required: `--app-id` and one of `--environment-id` or `--name`. Options: `--yes`, `-y`.

## Live Updates

Read `live-updates.md` for the procedure.

### apps:liveupdates:upload

Uploads a locally built bundle and deploys it to a channel.

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --yes --json
```

Required: `--app-id`, `--path`. Always pass `--channel` as well. Without it the bundle goes to the default channel of the app.

Options:

- `--android-eq`: The exact Android version of the native binary that already includes this bundle. A version name (`versionName`) such as `1.2.3`, or a version code (`versionCode`) if the app still uses version codes. Devices on that version do not download it while they run their built-in bundle.
- `--android-max`: The maximum Android version that the bundle supports. A version name (`versionName`) such as `1.2.3`, or a version code (`versionCode`) if the app still uses version codes.
- `--android-min`: The minimum Android version that the bundle supports. A version name (`versionName`) such as `1.2.3`, or a version code (`versionCode`) if the app still uses version codes.
- `--app-id`: ID of the app.
- `--artifact-type`: `zip` or `manifest`. Defaults to `zip`.
- `--channel`: Name of the channel to deploy the bundle to.
- `--custom-property`: Custom property as `key=value`. Repeat it for more. At most 10.
- `--electron-eq`: The exact Electron app version (`version` in `electron/package.json`) of the native binary that already includes this bundle. Devices on that version do not download it while they run their built-in bundle. Format `major[.minor[.patch]]`. No prerelease suffix.
- `--electron-max`: The maximum Electron app version that the bundle supports. Format `major[.minor[.patch]]`.
- `--electron-min`: The minimum Electron app version that the bundle supports. Format `major[.minor[.patch]]`.
- `--git-ref`: Git branch, tag or commit SHA to link with the bundle.
- `--ios-eq`: The exact iOS version of the native binary that already includes this bundle. A version name (`CFBundleShortVersionString`) such as `1.2.3`, or a version code (`CFBundleVersion`) if the app still uses version codes. Devices on that version do not download it while they run their built-in bundle.
- `--ios-max`: The maximum iOS version that the bundle supports. A version name (`CFBundleShortVersionString`) such as `1.2.3`, or a version code (`CFBundleVersion`) if the app still uses version codes.
- `--ios-min`: The minimum iOS version that the bundle supports. A version name (`CFBundleShortVersionString`) such as `1.2.3`, or a version code (`CFBundleVersion`) if the app still uses version codes.
- `--json`: Print `{ "appBuildId": "<BUILD_ID>", "appBuildArtifactId": "<BUNDLE_ID>" }` as the last block.
- `--path`: Path to the bundle. A folder that holds `index.html` (for example `dist` or `www`) or a zip file.
- `--private-key`: Private key to sign the bundle. A path to a `.pem` file or the key content.
- `--rollout-percentage`: Integer from `0` to `100`. Share of devices that get the bundle. Defaults to `100`.
- `--yes`, `-y`: Skip the question about the channel and the final confirmation.
- `--commit-message`, `--commit-ref`, `--commit-sha`, `--expires-in-days`: Deprecated. Do not pass them.

The command prints `Build Artifact ID` and, when the bundle was deployed, `Deployment URL`.

### apps:liveupdates:create

Builds the web assets on Capawesome Cloud and deploys the result to one or more channels. Uses build minutes. Always waits for the end of the build.

```bash
npx @capawesome/cli apps:liveupdates:create --app-id <APP_ID> --git-ref main --channel <CHANNEL_NAME> --yes --json
```

Required: `--app-id`, at least one `--channel`, and exactly one source: `--git-ref`, `--path` or `--url`.

Options:

- `--android-eq`, `--android-max`, `--android-min`: Same meaning as for `apps:liveupdates:upload`.
- `--certificate`: Name of the Web signing certificate for the build.
- `--channel`: Name of a channel to deploy to. Repeat it or pass a comma-separated list.
- `--custom-property`: Custom property as `key=value`. Repeat it for more.
- `--environment`: Name of the environment for the build.
- `--git-ref`: Git branch, tag or commit SHA to build.
- `--ios-eq`, `--ios-max`, `--ios-min`: Same meaning as for `apps:liveupdates:upload`.
- `--json`: Print `{ "appBuildId", "appBuildNumberAsString", "appDeploymentIds" }` as the last block. The keys `buildId`, `buildNumberAsString` and `deploymentIds` are deprecated copies.
- `--path`: Path to a local source folder with a `package.json` file. Experimental.
- `--rollout-percentage`: Integer from `0` to `100`. Defaults to `100`.
- `--stack`: `macos-sequoia`, `macos-tahoe` or `macos-golden-gate`.
- `--url`: URL of a zip file to use as build source. Experimental.
- `--variable`: Ad hoc environment variable as `key=value`. Repeat it for more.
- `--variable-file`: Path to a file with ad hoc environment variables in `.env` format.
- `--yes`, `-y`: Skip the questions about environment and certificate.

### apps:liveupdates:register

Registers the URL of a self-hosted bundle and deploys it to a channel.

```bash
npx @capawesome/cli apps:liveupdates:register --app-id <APP_ID> --url https://example.com/bundle.zip --channel <CHANNEL_NAME> --yes --json
```

Required: `--app-id`, `--url`. Always pass `--channel` as well.

Options: `--android-eq`, `--android-max`, `--android-min`, `--channel`, `--custom-property`, `--electron-eq`, `--electron-max`, `--electron-min`, `--git-ref`, `--ios-eq`, `--ios-max`, `--ios-min`, `--json`, `--private-key`, `--rollout-percentage`, `--yes` with the same meaning as for `apps:liveupdates:upload`, plus:

- `--path`: Path to the local zip file. Only used to sign the bundle together with `--private-key`.
- `--url`: URL of the self-hosted bundle file. Must start with `https://`.

JSON output: `{ "appBuildId", "appBuildArtifactId" }`.

### apps:liveupdates:rollback

```bash
npx @capawesome/cli apps:liveupdates:rollback --app-id <APP_ID> --channel <CHANNEL_NAME> --steps 1
```

Required: `--app-id`, `--channel`, `--steps`. `--steps` is an integer from `1` to `5`. It is the number of deployments to go back. The command creates a new deployment with the older build.

### apps:liveupdates:rollout

```bash
npx @capawesome/cli apps:liveupdates:rollout --app-id <APP_ID> --channel <CHANNEL_NAME> --percentage 50
```

Required: `--app-id`, `--channel`, `--percentage`. `--percentage` is an integer from `0` to `100`. It changes the rollout of the active build of the channel.

### apps:liveupdates:setnativeversions

```bash
npx @capawesome/cli apps:liveupdates:setnativeversions --app-id <APP_ID> --build-id <BUILD_ID> --android-min 1.2.0 --ios-min 1.2.0
```

Sets native version constraints on an existing web build. Required: `--app-id`, `--build-id`. Options: `--android-eq`, `--android-max`, `--android-min`, `--ios-eq`, `--ios-max`, `--ios-min`.

### apps:liveupdates:bundle

```bash
npx @capawesome/cli apps:liveupdates:bundle --input-path <WEB_ASSETS_DIR> --output-path ./bundle.zip --overwrite
```

Generates a manifest file and compresses the web assets into a zip file. Needs no login. Required: `--input-path`. Options: `--output-path` (defaults to `./bundle.zip`), `--overwrite`, `--skip-manifest`.

### apps:liveupdates:generatemanifest

```bash
npx @capawesome/cli apps:liveupdates:generatemanifest --path <WEB_ASSETS_DIR>
```

Generates a manifest file for delta updates. Needs no login. Required: `--path`.

### apps:liveupdates:generatesigningkey

```bash
npx @capawesome/cli apps:liveupdates:generatesigningkey --app-type capacitor --private-key-path private.pem --public-key-path public.pem
```

Generates an RSA key pair for code signing. Needs no login.

The command replaces existing key files without a question. First check that no key exists: `ls private.pem public.pem` (or the paths passed to the command). If a file exists, stop and ask the user. A lost private key means that released apps with the old public key accept no signed update any more until a new native release. The full check is in "Code Signing" in `live-update-advanced-topics.md`.

Options:

- `--app-type`: `capacitor` or `cordova`. Prints the matching configuration snippet. Pass it to avoid a question.
- `--key-size`: `2048`, `3072` or `4096`. Defaults to `2048`.
- `--private-key-path`: Path for the private key. Defaults to `private.pem`.
- `--public-key-path`: Path for the public key. Defaults to `public.pem`.

## API and Utility

### api

Sends one request to the Capawesome Cloud API and prints the response body. Use it for an endpoint that no other command covers. The CLI adds the token and the base URL.

```bash
npx @capawesome/cli api '/v1/organizations/<ORGANIZATION_ID>/git-connections?restricted=false'
```

Required: the path of the API as first argument, for example `/v1/apps`. It may hold a query string. Quote it.

Options:

- `--body-path`: JSON file to send as the request body, or `-` for standard input.
- `--method`: `DELETE`, `GET`, `PATCH`, `POST` or `PUT`. Defaults to `GET`, or to `POST` when `--body-path` is passed.

API reference: https://api.cloud.capawesome.io/docs

### doctor

```bash
npx @capawesome/cli doctor
```

Prints the Node.js version, the npm version, the CLI version and the operating system.

## Deprecated Commands

These commands print a notice and exit with `1`. Do not use them.

| Deprecated command | Use instead |
| --- | --- |
| `apps:bundles:create` | `apps:liveupdates:upload`, `apps:liveupdates:create` or `apps:liveupdates:register` |
| `apps:bundles:update` | `apps:liveupdates:rollout` or `apps:liveupdates:setnativeversions` |
| `apps:bundles:delete` | The CLI has no replacement. |
| `manifests:generate` | `apps:liveupdates:generatemanifest` |
