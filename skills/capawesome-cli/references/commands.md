# CLI Commands Reference

Every command of `@capawesome/cli` version 4.33.0, with every option.

Usage: `npx @capawesome/cli <command> [options]`

This file is long. Search it for the heading of the command, for example `### apps:builds:create`. Do not read it from top to bottom.

The installed version can differ from this file. `npx @capawesome/cli <command> --help` prints the options of the installed version. If the two disagree, follow `--help`. The CLI rejects an option that it does not know.

## Contents

- How the CLI Asks Questions
- How to Read the Tables
- Find IDs
- Secrets in Options
- JSON Output and Exit Codes
- Authentication: `login`, `logout`, `whoami`
- Apps: `apps:create`, `apps:delete`, `apps:get`, `apps:import`, `apps:link`, `apps:list`, `apps:transfer`, `apps:unlink`, `apps:update`
- Automations: `apps:automations:create`, `apps:automations:delete`, `apps:automations:get`, `apps:automations:list`, `apps:automations:update`
- Build Presets: `apps:buildpresets:create`, `apps:buildpresets:delete`, `apps:buildpresets:get`, `apps:buildpresets:list`, `apps:buildpresets:update`
- Builds: `apps:builds:cancel`, `apps:builds:create`, `apps:builds:download`, `apps:builds:failure-summary`, `apps:builds:get`, `apps:builds:list`, `apps:builds:logs`, `apps:builds:run`, `apps:builds:share`, `apps:builds:unshare`
- Certificates: `apps:certificates:create`, `apps:certificates:delete`, `apps:certificates:get`, `apps:certificates:list`, `apps:certificates:update`
- Channels: `apps:channels:create`, `apps:channels:delete`, `apps:channels:get`, `apps:channels:list`, `apps:channels:pause`, `apps:channels:resume`, `apps:channels:update`
- Native Configurations: `apps:configurations:create`, `apps:configurations:delete`, `apps:configurations:get`, `apps:configurations:list`, `apps:configurations:update`
- Deployments: `apps:deployments:cancel`, `apps:deployments:create`, `apps:deployments:failure-summary`, `apps:deployments:get`, `apps:deployments:list`, `apps:deployments:logs`
- Destinations: `apps:destinations:create`, `apps:destinations:delete`, `apps:destinations:get`, `apps:destinations:list`, `apps:destinations:update`
- Devices: `apps:devices:delete`, `apps:devices:forcechannel`, `apps:devices:probe`, `apps:devices:unforcechannel`
- Environments: `apps:environments:create`, `apps:environments:delete`, `apps:environments:get`, `apps:environments:list`, `apps:environments:set`, `apps:environments:unset`
- Live Updates: `apps:liveupdates:bundle`, `apps:liveupdates:create`, `apps:liveupdates:generatemanifest`, `apps:liveupdates:generatesigningkey`, `apps:liveupdates:register`, `apps:liveupdates:rollback`, `apps:liveupdates:rollout`, `apps:liveupdates:setnativeversions`, `apps:liveupdates:upload`
- Organizations: `organizations:create`, `organizations:get`, `organizations:list`
- Utility: `api`, `doctor`
- Deprecated Commands and Options

## How the CLI Asks Questions

The CLI asks a question in the terminal only when all three conditions are true:

1. stdin is a terminal.
2. stdout is a terminal.
3. The environment variable `CI` is not set.

In every other case a missing required value ends the command with exit code 1 and an error such as `You must provide an app ID when running in non-interactive environment.`

An agent cannot answer a terminal question. Apply these rules to every command:

- Use the form in the code block of the command. It passes every required value as an option.
- Add `--yes` where the command has it. It skips confirmation questions and optional questions.
- Add `--json` where the command has it. Read IDs from the JSON output.
- If a command still waits for input, stop it. Run it again with `CI=true` in front: `CI=true npx @capawesome/cli <command> [options]`. The CLI then prints the missing value and exits. It does not ask.

Two questions appear in many commands. The tables name them like this:

- **App question:** `Which organization do you want to use?` followed by `Which app do you want to use?`. Asked when `--app-id` is missing.
- **Login question:** `Do you want to login now?`. Asked when the command needs a token and none is found. Every command needs a token except `login`, `logout`, `whoami`, `doctor`, `apps:liveupdates:bundle`, `apps:liveupdates:generatemanifest` and `apps:liveupdates:generatesigningkey`.

## How to Read the Tables

- **Type** `boolean` is a flag. Write it without a value: `--json`.
- **Type** `string[]` can be repeated: `--device-id <ID_1> --device-id <ID_2>`. Where the table says "comma-separated", one value with commas works too.
- **Type** `string (UUID)` is checked by the CLI. Any other value ends the command with an error.
- **Required** `Yes` means the command cannot run without the value. The last column gives the question that a terminal asks when the value is missing.
- **Required** `No` with a question in the last column means: a terminal asks an optional question unless `--yes` is set.
- A value in `<ANGLE_BRACKETS>` is a placeholder. Replace it.

## Find IDs

| Needed value | Command |
| --- | --- |
| `<ORGANIZATION_ID>` | `npx @capawesome/cli organizations:list --json` |
| `<APP_ID>` | `npx @capawesome/cli apps:list --organization-id <ORGANIZATION_ID> --json` |
| `<BUILD_ID>` | `npx @capawesome/cli apps:builds:list --app-id <APP_ID> --json` |
| `<CHANNEL_ID>` | `npx @capawesome/cli apps:channels:get --app-id <APP_ID> --name <CHANNEL_NAME> --json` |
| `<DEPLOYMENT_ID>` | `npx @capawesome/cli apps:deployments:list --app-id <APP_ID> --json` |
| `<AUTOMATION_ID>` | `npx @capawesome/cli apps:automations:get --app-id <APP_ID> --name <AUTOMATION_NAME> --json` |
| `<BUILD_PRESET_ID>` | `npx @capawesome/cli apps:buildpresets:list --app-id <APP_ID> --json` |
| `<CERTIFICATE_ID>` | `npx @capawesome/cli apps:certificates:list --app-id <APP_ID> --json` |
| `<CONFIGURATION_ID>` | `npx @capawesome/cli apps:configurations:get --app-id <APP_ID> --name <CONFIGURATION_NAME> --json` |
| `<DESTINATION_ID>` | `npx @capawesome/cli apps:destinations:list --app-id <APP_ID> --json` |
| `<ENVIRONMENT_ID>` | `npx @capawesome/cli apps:environments:get --app-id <APP_ID> --name <ENVIRONMENT_NAME> --json` |

Every object in the JSON output has an `id` field.

## Secrets in Options

Some options take a secret: `--token`, `--password`, `--key-password`, `--apple-app-password`, `--huawei-client-secret`, `--secret` and `--private-key`.

- Never write the secret value into the command. The command lands in the shell history.
- Pass a reference to an environment variable: `--password "$ANDROID_KEYSTORE_PASSWORD"`. The user sets the variable in the terminal or shell profile that starts the agent, then restarts the agent. If that is not possible, give the command to the user to run in their own terminal.
- For environment secrets use `--secret-file <path>` with a file that Git ignores. Do not use `--secret KEY=value`.
- `--private-key` takes the path to a `.pem` file or the key content. Locally pass the path. In CI the content from a secret variable is fine.
- Never ask the user to paste a secret into the chat.

## JSON Output and Exit Codes

- The CLI exits with code 0 on success and with a code other than 0 on failure.
- `*:get`, `*:list` and `apps:devices:probe` print only JSON when `--json` is set. Pipe them straight into `jq`.
- `apps:builds:create`, `apps:deployments:create`, `apps:liveupdates:create`, `apps:liveupdates:upload` and `apps:liveupdates:register` print progress lines first and the JSON object last. Take only the JSON block:

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --git-ref main --detached --json --yes | sed -n '/^{/,$p' | jq -r '.id'
```

## Authentication

### login

Sign in. Read `SKILL.md` step 2 before running it.

```bash
npx @capawesome/cli login --token "$CAPAWESOME_TOKEN"
```

This form is for a CI/CD pipeline. On a local machine the user runs `npx @capawesome/cli login` in their own terminal. With `CAPAWESOME_TOKEN` set and no saved login, no `login` call is needed at all.

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--token` | string | No | API token. Without it a terminal asks `How would you like to authenticate Capawesome CLI?` with the choices `Login with a web browser` and `Paste an authentication token`. Without a terminal the command fails with `You must provide a token when running in non-interactive environment.` |

The token is saved in the secure storage of the operating system (macOS Keychain, Windows Credential Manager, Linux Secret Service). Where no such storage exists, it is saved in the user configuration file of the CLI.

The CLI looks for a token in this order:

1. The token saved by `login`.
2. The environment variable `CAPAWESOME_CLOUD_TOKEN`.
3. The environment variable `CAPAWESOME_TOKEN`.

A saved login wins over both variables. With one of the variables set and no saved login, no `login` call is needed.

### logout

Sign out and delete the saved token. No options. No question.

```bash
npx @capawesome/cli logout
```

### whoami

Print the signed-in user. No options. No question.

```bash
npx @capawesome/cli whoami
```

| Output | Exit code | Meaning |
| --- | --- | --- |
| `Logged in as <email>.` | 0 | A valid token was found. |
| `Not logged in.` | 1 | No token was found. |
| `Token is invalid. Please sign in again.` | 1 | The token was rejected. |

## Apps

### apps:create

Create an app.

```bash
npx @capawesome/cli apps:create --name "<APP_NAME>" --organization-id <ORGANIZATION_ID> --json --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--name` | string | Yes | Name of the app. Asks `Enter the name of the app:`. |
| `--organization-id` | string | Yes | Organization that gets the app. Asks `Which organization do you want to use?`. |
| `--type` | `android`, `capacitor`, `cordova`, `ios` | No | Type of the app. Default: `capacitor`. |
| `--link` | boolean | No | Connect the new app to the local Git repository. Runs `apps:link` for the new app. |
| `--json` | boolean | No | Print `{ "id": "<APP_ID>" }`. |
| `--yes`, `-y` | boolean | No | Skip the question `Do you want to connect a git repository?`. |

### apps:delete

Delete an app.

```bash
npx @capawesome/cli apps:delete --app-id <APP_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this app?`. |

### apps:get

Print one app. This command never asks. It fails with `You must provide an app ID.` when `--app-id` is missing.

```bash
npx @capawesome/cli apps:get --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | ID of the app. No question. |
| `--json` | boolean | No | Print the app as JSON. |

### apps:import

Import apps from an Ionic Appflow export. See the `ionic-appflow-migration` skill for the full procedure.

The export file holds secrets in plain text (environment secrets, keystore and `.p12` passwords, service account keys). Never open, unzip or inspect it. Only pass its path to this command and read the printed summary.

```bash
npx @capawesome/cli apps:import --file <PATH_TO_EXPORT_ZIP> --organization-id <ORGANIZATION_ID> --include "<APP_NAME_OR_ID>" --ionic-app-type capacitor --dry-run --json
```

Remove `--dry-run` to create the apps.

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--file` | string | Yes | Path to the export file. Must be a `.zip` file. Asks `Enter the path to the export file (.zip):`. |
| `--organization-id` | string | Yes | Organization that gets the apps. Asks `Which organization do you want to import the apps into?`. |
| `--include` | string[] | No | Import only these apps, by name or ID. Repeatable or comma-separated. Default: all apps. Without it a terminal asks `Which apps do you want to import?` when the export holds more than one app. |
| `--ionic-app-type` | `capacitor`, `cordova` | No | Real type of apps that were exported with the type `ionic`. Without it a terminal asks for each such app. Without a terminal such apps are skipped. |
| `--dry-run` | boolean | No | Show what would be imported. Create nothing. |
| `--json` | boolean | No | Print the summary as JSON. |

The command exits with code 1 when at least one resource could not be imported.

### apps:link

Connect the Git repository of the current folder to an app. Run it inside the Git repository. The CLI reads the remote `origin` and finds the provider, the owner and the repository name from its URL.

```bash
npx @capawesome/cli apps:link --app-id <APP_ID>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--git-connection-id` | string | No | Git connection of the organization to use. Default: the first Git connection of the organization for the Git provider of the repository. |

- Supported remote hosts: `github.com`, `gitlab.com`, `bitbucket.org`, `dev.azure.com` and `<name>.visualstudio.com`. Any other host ends the command with `Unsupported git provider for hostname`.
- The organization needs a Git connection for that provider. If none exists, the command fails and prints the page of the Capawesome Cloud Console where a human creates it (`https://console.cloud.capawesome.io/organizations/_/git`).
- The command has no `--json` and no `--yes`. It asks nothing when `--app-id` is set.

### apps:list

List the apps of an organization.

```bash
npx @capawesome/cli apps:list --organization-id <ORGANIZATION_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--organization-id` | string | Yes | Asks `Which organization do you want to use?`. |
| `--limit` | number | No | Maximum number of apps. |
| `--offset` | number | No | Number of apps to skip. |
| `--json` | boolean | No | Print the apps as a JSON array. |

### apps:transfer

Move an app to another organization.

```bash
npx @capawesome/cli apps:transfer --app-id <APP_ID> --organization-id <TARGET_ORGANIZATION_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | Asks `Which organization does the app belong to?` and then `Which app do you want to use?`. |
| `--organization-id` | string | Yes | Target organization. Asks `Which organization do you want to transfer the app to?`. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to transfer this app?`. |

### apps:unlink

Disconnect the Git repository from an app.

```bash
npx @capawesome/cli apps:unlink --app-id <APP_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to disconnect the repository?`. |

### apps:update

Change the settings of an app. Only the options that are passed change.

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --name "<NEW_NAME>" --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--name` | string | No | New name of the app. |
| `--type` | `android`, `capacitor`, `cordova`, `ios` | No | Type of the app. |
| `--channel` | string | No | Name of the default Live Update channel. An empty string (`--channel ""`) clears it. |
| `--channel-discovery` | `true`, `false` | No | Turn channel discovery on or off. |
| `--configuration` | string | No | Name of the default native configuration. An empty string clears it. |
| `--environment` | string | No | Name of the default environment. An empty string clears it. |
| `--next-build-number` | number (integer) | No | Next build number. Must be greater than the latest build number. |
| `--stack` | `macos-sequoia`, `macos-tahoe`, `macos-golden-gate` | No | Default build stack for builds that name no stack. An empty string restores the default of Capawesome Cloud. |
| `--json` | boolean | No | Print the updated app as JSON. |

## Automations

An automation starts a build inside Capawesome Cloud when a branch or a tag is pushed. No external CI is needed. The app must be connected to a Git repository first (`apps:link`). Capawesome Cloud registers a webhook on the repository when the automation is created.

### apps:automations:create

Create an automation.

```bash
npx @capawesome/cli apps:automations:create --app-id <APP_ID> --name "<AUTOMATION_NAME>" --platform android --type debug --trigger-type branch --trigger-pattern "release/*" --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--name` | string | Yes | Name of the automation. Unique per app. Asks `Enter the name of the automation:`. |
| `--trigger-type` | `branch`, `tag` | Yes | Git event that starts the build. Asks `Select what triggers the automation:`. |
| `--platform` | `android`, `ios`, `web` | Yes for apps of type `capacitor` or `cordova` | Platform of the build. Taken from the app type for apps of type `android` or `ios`. Asks `Select the platform for the build:`. |
| `--type` | `app-store`, `ad-hoc`, `debug`, `development`, `enterprise`, `release`, `simulator` | No | Build type. Always pass it for Android and iOS. Android uses `debug` or `release`. iOS uses the other values. |
| `--trigger-pattern` | string[] | No | Branch or tag names that start the build. Repeatable. Up to 10 patterns. Default: every branch or tag. See the pattern rules below. |
| `--commit-message-pattern` | string | No | Start the build only when the commit message matches. Branch triggers only. |
| `--certificate` | string | No | Name of the signing certificate. |
| `--environment` | string | No | Name of the environment. |
| `--configuration` | string | No | Name of the native configuration. Android and iOS only. |
| `--destination` | string | No | Name of the store destination to deploy to after the build. Android and iOS only. |
| `--channel` | string[] | No | Name of a Live Update channel to deploy to after the build. Web only. Repeatable or comma-separated. |
| `--stack` | `macos-sequoia`, `macos-tahoe`, `macos-golden-gate` | No | Build stack. Default: the default build stack of the app. |
| `--json` | boolean | No | Print `{ "id": "<AUTOMATION_ID>" }`. |

Pattern rules:

- A pattern matches the full branch or tag name.
- `*` matches any characters except `/`. `**` matches any characters including `/`.
- A pattern that starts with `!` excludes the names it matches. Example: `--trigger-pattern "v*" --trigger-pattern "!v*-*"` matches `v1.0.0` and skips `v1.0.0-rc.1`.
- Always put a pattern in quotes. The shell expands `*` otherwise.

### apps:automations:delete

Delete an automation. This also removes the webhook that the automation registered on the repository.

```bash
npx @capawesome/cli apps:automations:delete --app-id <APP_ID> --automation-id <AUTOMATION_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--automation-id` | string | One of the two | ID of the automation. |
| `--name` | string | One of the two | Name of the automation. If both are missing, asks `Select the automation to delete:`. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this automation?`. |

### apps:automations:get

Print one automation.

```bash
npx @capawesome/cli apps:automations:get --app-id <APP_ID> --name "<AUTOMATION_NAME>" --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--automation-id` | string | One of the two | ID of the automation. |
| `--name` | string | One of the two | Name of the automation. If both are missing, asks `Select the automation:`. |
| `--json` | boolean | No | Print the automation as JSON. |

### apps:automations:list

List the automations of an app.

```bash
npx @capawesome/cli apps:automations:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--platform` | `android`, `ios`, `web` | No | List only automations for this platform. |
| `--limit` | number | No | Maximum number of automations. |
| `--offset` | number | No | Number of automations to skip. |
| `--json` | boolean | No | Print the automations as a JSON array. |

### apps:automations:update

Change an automation. Only the options that are passed change. The automation is selected by ID only. `--name` sets a new name.

```bash
npx @capawesome/cli apps:automations:update --app-id <APP_ID> --automation-id <AUTOMATION_ID> --trigger-pattern "release/*" --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--automation-id` | string | Yes | ID of the automation. Asks `Select the automation to update:`. |
| `--name` | string | No | New name of the automation. |
| `--trigger-type` | `branch`, `tag` | No | Git event that starts the build. |
| `--platform` | `android`, `ios`, `web` | No | Platform of the build. |
| `--type` | `app-store`, `ad-hoc`, `debug`, `development`, `enterprise`, `release`, `simulator` | No | Build type. An empty string clears it. |
| `--trigger-pattern` | string[] | No | New list of patterns. Repeatable. An empty string (`--trigger-pattern ""`) removes all patterns. |
| `--commit-message-pattern` | string | No | Commit message filter. An empty string clears it. |
| `--certificate` | string | No | Name of the signing certificate. An empty string clears it. |
| `--environment` | string | No | Name of the environment. An empty string clears it. |
| `--configuration` | string | No | Name of the native configuration. An empty string clears it. |
| `--destination` | string | No | Name of the store destination. An empty string clears it. |
| `--channel` | string[] | No | Live Update channels. Repeatable or comma-separated. An empty string clears them. |
| `--stack` | `macos-sequoia`, `macos-tahoe`, `macos-golden-gate` | No | Build stack. An empty string uses the default build stack of the app. |
| `--json` | boolean | No | Print `{ "id": "<AUTOMATION_ID>" }`. |

An automation is turned on or off in the Capawesome Cloud Console only. The CLI has no option for it.

## Build Presets

A build preset saves the settings of a build under a name: platform, Git reference, build type, build stack, environment, native configuration, signing certificate, and the store destination or the Live Update channels. It belongs to one app and one platform. The name is unique per platform, so every lookup by name also needs `--platform`. Start a build from a preset with `apps:builds:create --preset`.

### apps:buildpresets:create

Create a build preset.

```bash
npx @capawesome/cli apps:buildpresets:create --app-id <APP_ID> --name "<BUILD_PRESET_NAME>" --platform android --type release --git-ref main --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--name` | string | Yes | Name of the build preset. Unique per app and platform. Asks `Enter the name of the build preset:`. |
| `--platform` | `android`, `ios`, `web` | Yes for apps of type `capacitor` or `cordova` | Platform of the build. Taken from the app type for apps of type `android` or `ios`. Cannot be changed later. Asks `Select the platform for the build:`. |
| `--git-ref` | string | No | Branch, tag or commit SHA to build. |
| `--type` | `app-store`, `ad-hoc`, `debug`, `development`, `enterprise`, `release`, `simulator` | No | Build type. Android uses `debug` or `release`. iOS uses the other values. |
| `--certificate` | string | No | Name of the signing certificate. |
| `--environment` | string | No | Name of the environment. |
| `--configuration` | string | No | Name of the native configuration. Android and iOS only. |
| `--destination` | string | No | Name of the store destination to deploy to after the build. Android and iOS only. |
| `--channel` | string[] | No | Name of a Live Update channel to deploy to after the build. Web only. Repeatable or comma-separated. |
| `--stack` | `macos-sequoia`, `macos-tahoe`, `macos-golden-gate` | No | Build stack. Default: the default build stack of the app. |
| `--json` | boolean | No | Print `{ "id": "<BUILD_PRESET_ID>" }`. |

### apps:buildpresets:delete

Delete a build preset.

```bash
npx @capawesome/cli apps:buildpresets:delete --app-id <APP_ID> --build-preset-id <BUILD_PRESET_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--build-preset-id` | string | One of the two | ID of the build preset. |
| `--name` | string | One of the two | Name of the build preset. Needs `--platform`. If both are missing, asks `Select the build preset to delete:`. |
| `--platform` | `android`, `ios`, `web` | With `--name` | Platform of the build preset. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this build preset?`. |

### apps:buildpresets:get

Print one build preset.

```bash
npx @capawesome/cli apps:buildpresets:get --app-id <APP_ID> --name "<BUILD_PRESET_NAME>" --platform android --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--build-preset-id` | string | One of the two | ID of the build preset. |
| `--name` | string | One of the two | Name of the build preset. Needs `--platform`. If both are missing, asks `Select the build preset:`. |
| `--platform` | `android`, `ios`, `web` | With `--name` | Platform of the build preset. |
| `--json` | boolean | No | Print the build preset as JSON. |

### apps:buildpresets:list

List the build presets of an app.

```bash
npx @capawesome/cli apps:buildpresets:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--platform` | `android`, `ios`, `web` | No | List only build presets for this platform. |
| `--limit` | number | No | Maximum number of build presets. |
| `--offset` | number | No | Number of build presets to skip. |
| `--json` | boolean | No | Print the build presets as a JSON array. |

### apps:buildpresets:update

Change a build preset. Only the options that are passed change. The build preset is selected by ID only. `--name` sets a new name. The platform cannot be changed.

```bash
npx @capawesome/cli apps:buildpresets:update --app-id <APP_ID> --build-preset-id <BUILD_PRESET_ID> --git-ref release --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--build-preset-id` | string | Yes | ID of the build preset. Asks `Select the build preset to update:`. |
| `--name` | string | No | New name of the build preset. |
| `--git-ref` | string | No | Branch, tag or commit SHA to build. An empty string clears it. |
| `--type` | `app-store`, `ad-hoc`, `debug`, `development`, `enterprise`, `release`, `simulator` | No | Build type. An empty string clears it. |
| `--certificate` | string | No | Name of the signing certificate. An empty string clears it. |
| `--environment` | string | No | Name of the environment. An empty string clears it. |
| `--configuration` | string | No | Name of the native configuration. An empty string clears it. |
| `--destination` | string | No | Name of the store destination. An empty string clears it. |
| `--channel` | string[] | No | Live Update channels. Repeatable or comma-separated. An empty string clears them. |
| `--stack` | `macos-sequoia`, `macos-tahoe`, `macos-golden-gate` | No | Build stack. An empty string uses the default build stack of the app. |
| `--json` | boolean | No | Print `{ "id": "<BUILD_PRESET_ID>" }`. |

## Builds

### apps:builds:cancel

Cancel a queued or running build. The command asks for no confirmation.

```bash
npx @capawesome/cli apps:builds:cancel --app-id <APP_ID> --build-id <BUILD_ID>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--build-id` | string (UUID) | Yes | Asks `Which build do you want to cancel:`. |

### apps:builds:create

Start a build for Android, iOS or Web on Capawesome Cloud.

A build runs for several minutes. The time limit of an agent shell can end a waiting command before the build is done. An agent starts the build with `--detached` and reads its state afterwards.

Start a build from Git:

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --git-ref main --detached --json --yes
```

Start a build from the local folder, without a Git connection:

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --path . --detached --json --yes
```

Read the state of the build until `job.status` is final. See `apps:builds:get`:

```bash
npx @capawesome/cli apps:builds:get --app-id <APP_ID> --build-id <BUILD_ID> --json
```

Form that waits for the build. Use it only where no time limit ends the command, for example in a CI/CD pipeline:

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --git-ref main --failure-summary --json --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--platform` | `android`, `ios`, `web` | Yes for apps of type `capacitor` or `cordova` | Taken from the app type for apps of type `android` or `ios`. Asks `Select the platform for the build:`. |
| `--git-ref` | string | One source is required | Branch, tag or commit SHA to build. Not together with `--path` or `--url`. If all three are missing, asks `Enter the Git reference (branch, tag, or commit SHA):`. |
| `--path` | string | One source is required | Local source to upload. A folder that holds a `package.json` file, or a `.zip` file. Not together with `--git-ref` or `--url`. |
| `--url` | string | One source is required | URL of a zip file to use as the source. Not together with `--git-ref` or `--path`. |
| `--preset` | string | No | Name of the build preset to take the build settings from. The preset is found by this name and the platform of the build. Every other option replaces the value of the preset for this build. An option cannot remove a value of the preset. With `--preset` a terminal does not ask the three `Do you want to select …?` questions. A preset with a store destination cannot be combined with `--detached`. See `apps:buildpresets:create`. |
| `--type` | string | No | Android: `debug` or `release`. iOS: `simulator`, `development`, `ad-hoc`, `app-store` or `enterprise`. Web: no type. Default: `debug` for Android, `simulator` for iOS. |
| `--certificate` | string | No | Name of the signing certificate. Without it a terminal asks `Do you want to select a certificate?`. |
| `--environment` | string | No | Name of the environment. Without it a terminal asks `Do you want to select an environment?`. |
| `--configuration` | string | No | Name of the native configuration. Android and iOS only. Default: the default native configuration of the app. Without it a terminal asks `Do you want to select a native configuration?`. |
| `--destination` | string | No | Name of the destination to deploy to after the build. Android and iOS only. Not together with `--detached` or `--channel`. |
| `--channel` | string[] | No | Name of a channel to deploy to after the build. Web only. Repeatable or comma-separated. Not together with `--destination`. |
| `--stack` | `macos-sequoia`, `macos-tahoe`, `macos-golden-gate` | No | Build stack. Default: the default build stack of the app. |
| `--variable` | string[] | No | Extra environment variable for this build, as `key=value`. Repeatable. |
| `--variable-file` | string | No | Path to a file with extra environment variables in `.env` format. |
| `--apk` | boolean or string | No | Download the APK after the build. Android only. A file path is optional. Not together with `--detached`. |
| `--aab` | boolean or string | No | Download the AAB after the build. Android only. A file path is optional. Not together with `--detached`. |
| `--ipa` | boolean or string | No | Download the IPA after the build. iOS only. A file path is optional. Not together with `--detached`. |
| `--app` | boolean or string | No | Download the zipped `.app` bundle after the build. iOS builds of type `simulator` only. A file path is optional. Not together with `--detached`. |
| `--zip` | boolean or string | No | Download the zip after the build. Web only. A file path is optional. Not together with `--detached`. |
| `--form-factor` | `mobile`, `watch`, `tv`, `automotive` | No | Which Android artifact `--apk` and `--aab` download. Default: the first that exists in the order `mobile`, `watch`, `tv`, `automotive`. |
| `--release-notes` | string | No | Release notes for the deployment, default text. Needs `--destination`. |
| `--release-notes-locale` | string[] | No | Translated release notes as `<locale>=<text>`, for example `de-DE=Fehlerbehebungen`. Repeatable. Needs `--destination` and `--release-notes`. |
| `--release-notes-file` | string | No | Path to a JSON file with release notes by locale, for example `{"default": "Bug fixes", "de-DE": "Fehlerbehebungen"}`. The key `default` is required. Needs `--destination`. Not together with the two options above. |
| `--share` | boolean | No | Create a public share link after the build succeeds. Not together with `--detached`. |
| `--share-description` | string | No | Text for testers on the share page. Needs `--share`. |
| `--share-expires-in-days` | number (integer, 1 or more) | No | Days until the share link expires. Needs `--share`. |
| `--detached` | boolean | No | Exit as soon as the build is created. Do not wait for it. |
| `--failure-summary` | boolean | No | Print an AI summary of the failure when the build fails (Capawesome Cloud Assist). Not together with `--detached`. Without it a terminal asks `Do you want Capawesome Cloud Assist to explain what went wrong?` after a failed build. |
| `--json` | boolean | No | Print `{ "id": "<BUILD_ID>", "numberAsString": "<BUILD_NUMBER>" }` as the last output. With `--share` the object also holds `appBuildShare` with `id`, `qrCodeUrl`, `webUrl` and `expiresAt`. |
| `--yes`, `-y` | boolean | No | Skip the three questions about certificate, environment and native configuration. |

Behavior:

- Without `--detached` the command waits, prints the build log and exits with code 1 when the build fails, is canceled, is rejected or times out.
- With `--detached` the command exits with code 0 as soon as the build is queued. Read the result later with `apps:builds:get --json` in the field `job.status`.
- `--detached` cannot be combined with `--destination`, `--share`, `--failure-summary` or an artifact option. After a detached build has succeeded, use `apps:builds:download`, `apps:builds:share` or `apps:deployments:create`. After it has failed, use `apps:builds:failure-summary`.
- A build from `--git-ref` uses the code that is pushed to the repository. Changes that exist only in the local folder are not part of it. Commit and push first, or use `--path`.
- A build from `--path` uploads the folder as a zip. Files that `.gitignore` excludes are left out. Such a build shows no Git data, cannot be started again from the Console and cannot be used by automations.
- `--path` and `--url` print a warning that the option is experimental. The build still runs.

### apps:builds:download

Download the artifacts of a build that has succeeded.

```bash
npx @capawesome/cli apps:builds:download --app-id <APP_ID> --build-id <BUILD_ID> --apk ./app-debug.apk
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--build-id` | string (UUID) | Yes | Asks `Select the build you want to download:`. |
| `--apk` | boolean or string | At least one artifact option | Download the APK. Android builds only. A file path is optional. |
| `--aab` | boolean or string | At least one artifact option | Download the AAB. Android builds only. A file path is optional. |
| `--ipa` | boolean or string | At least one artifact option | Download the IPA. iOS builds only. A file path is optional. |
| `--app` | boolean or string | At least one artifact option | Download the zipped `.app` bundle. iOS builds of type `simulator` only. A file path is optional. |
| `--zip` | boolean or string | At least one artifact option | Download the zip. Web builds only. A file path is optional. If no artifact option is set, asks `Which artifact type(s) do you want to download:`. |
| `--form-factor` | `mobile`, `watch`, `tv`, `automotive` | No | Which Android artifact to download. Default: the first that exists in the order `mobile`, `watch`, `tv`, `automotive`. |

Without a file path the file is written to the current folder as `<BUILD_ID>.<extension>`. An artifact with a form factor other than `mobile` is written as `<BUILD_ID>-<form-factor>.<extension>`. The `.app` bundle is written as `<BUILD_ID>.app.zip`.

### apps:builds:failure-summary

Print an AI summary of why a build failed (Capawesome Cloud Assist). It can take up to a minute.

```bash
npx @capawesome/cli apps:builds:failure-summary --app-id <APP_ID> --build-id <BUILD_ID>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--build-id` | string (UUID) | One of the two | ID of the build. |
| `--build-number` | string | One of the two | Number of the build, for example `42`. If both are missing, asks `Which build do you want a failure summary for?`. |

### apps:builds:get

Print one build. This command never asks. It fails when `--app-id` or `--build-id` is missing.

```bash
npx @capawesome/cli apps:builds:get --app-id <APP_ID> --build-id <BUILD_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | ID of the app. No question. |
| `--build-id` | string | Yes | ID of the build. No question. |
| `--json` | boolean | No | Print the build as JSON. The object holds the related job in the field `job`. |

The state of the build is in `job.status`: `queued`, `pending`, `in_progress`, `succeeded`, `failed`, `canceled`, `rejected` or `timed_out`.

### apps:builds:list

List the builds of an app.

```bash
npx @capawesome/cli apps:builds:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--platform` | `android`, `ios`, `web` | No | List only builds for this platform. |
| `--number-as-string` | string | No | List only the build with this build number. |
| `--limit` | number | No | Maximum number of builds. |
| `--offset` | number | No | Number of builds to skip. |
| `--json` | boolean | No | Print the builds as a JSON array. Each build holds the related job in the field `job`. |

### apps:builds:logs

Print the log of a build. For a running build the command keeps printing new lines until the build is finished.

```bash
npx @capawesome/cli apps:builds:logs --app-id <APP_ID> --build-id <BUILD_ID>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--build-id` | string (UUID) | Yes | Asks `Select the build of the app for which you want to view the logs.`. |

### apps:builds:run

Download a succeeded build and start it on a local Android emulator or iOS simulator.

```bash
npx @capawesome/cli apps:builds:run --app-id <APP_ID> --build-id <BUILD_ID> --target-name "Pixel 8 Pro"
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--build-id` | string (UUID) | One of the two | ID of the build. |
| `--build-number` | string | One of the two | Number of the build, for example `42`. If both are missing, asks `Select the build you want to run:`. |
| `--target` | string | One target option | ID of the device: the AVD ID on Android, the UDID on iOS. |
| `--target-name` | string | One target option | Name of the device, for example `Pixel 8 Pro` or `iPhone 17 Pro`. If both target options are missing, asks `Select the target device you want to run the build on:`. |
| `--target-name-sdk-version` | string | No | SDK version of the device named by `--target-name`, for example `35` for Android API 35 or `26.5` for iOS 26.5. Needs `--target-name`. |

Limits:

- Android builds need an APK artifact and a local Android emulator.
- iOS builds must have the type `simulator`. They run on macOS only.
- Web builds cannot be run.

### apps:builds:share

Create a public share link for a succeeded build. If the build is already shared, the existing share is returned.

```bash
npx @capawesome/cli apps:builds:share --app-id <APP_ID> --build-id <BUILD_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--build-id` | string (UUID) | One of the two | ID of the build. |
| `--build-number` | string | One of the two | Number of the build, for example `42`. If both are missing, asks `Select the build you want to share:`. |
| `--description` | string | No | Text for testers on the share page. |
| `--expires-in-days` | number (integer, 1 or more) | No | Days until the share link expires. |
| `--json` | boolean | No | Print `{ "id", "qrCodeUrl", "webUrl", "expiresAt" }`. `webUrl` is the share page. `qrCodeUrl` is a PNG image of a QR code that points to it. |

### apps:builds:unshare

Revoke the public share link of a build. The link stops working at once.

```bash
npx @capawesome/cli apps:builds:unshare --app-id <APP_ID> --build-id <BUILD_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--build-id` | string (UUID) | One of the two | ID of the build. |
| `--build-number` | string | One of the two | Number of the build. If both are missing, asks `Select the build you want to unshare:`. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to revoke the share link for this build?`. |

## Certificates

### apps:certificates:create

Upload a signing certificate.

Android:

```bash
npx @capawesome/cli apps:certificates:create --app-id <APP_ID> --name "<CERTIFICATE_NAME>" --platform android --file <PATH_TO_KEYSTORE> --password "$ANDROID_KEYSTORE_PASSWORD" --key-alias <KEY_ALIAS> --key-password "$ANDROID_KEY_PASSWORD" --json --yes
```

iOS:

```bash
npx @capawesome/cli apps:certificates:create --app-id <APP_ID> --name "<CERTIFICATE_NAME>" --platform ios --file <PATH_TO_P12> --password "$IOS_CERTIFICATE_PASSWORD" --provisioning-profile <PATH_TO_MOBILEPROVISION> --json --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--name` | string | Yes | Name of the certificate. Asks `Enter the name of the certificate:`. |
| `--platform` | `android`, `ios`, `web` | Yes for apps of type `capacitor` or `cordova` | Taken from the app type for apps of type `android` or `ios`. Asks `Select the platform:`. |
| `--file` | string | Yes | Path to the certificate file. Android: `.jks` or `.keystore`. iOS: `.p12`. Web: `.pem` with the private key for signing Live Update bundles. Asks `Enter the path to the certificate file:`. |
| `--password` | string | Yes for Android and iOS | Password of the certificate file. Asks `Enter the certificate password:`. |
| `--key-alias` | string | Yes for Android | Key alias. Asks `Enter the key alias:`. |
| `--key-password` | string | No | Key password. Android only. Without it a terminal asks `Enter the key password (leave empty if none):`. |
| `--provisioning-profile` | string[] | No | Path to a `.mobileprovision` file to upload and link. iOS only. Repeatable. Without it a terminal asks `Enter the path to the provisioning profile file (leave empty to skip):`. |
| `--json` | boolean | No | Print `{ "id": "<CERTIFICATE_ID>" }`. |
| `--yes`, `-y` | boolean | No | Skip the two optional questions about key password and provisioning profile. |

The option `--type` still exists but is deprecated. The type of the certificate is found automatically.

### apps:certificates:delete

Delete a certificate.

```bash
npx @capawesome/cli apps:certificates:delete --app-id <APP_ID> --certificate-id <CERTIFICATE_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--certificate-id` | string | Either this, or `--name` with `--platform` | ID of the certificate. |
| `--name` | string | Either `--certificate-id`, or this with `--platform` | Name of the certificate. |
| `--platform` | `android`, `ios`, `web` | With `--name` | Platform of the certificate. Without ID and without name and platform, asks `Select the platform:`, `Select the type:` and `Select the certificate to delete:`. |
| `--type` | `development`, `production` | No | Needed only when two certificates share name and platform. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this certificate?`. |

### apps:certificates:get

Print one certificate.

```bash
npx @capawesome/cli apps:certificates:get --app-id <APP_ID> --certificate-id <CERTIFICATE_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--certificate-id` | string | Either this, or `--name` with `--platform` | ID of the certificate. |
| `--name` | string | Either `--certificate-id`, or this with `--platform` | Name of the certificate. |
| `--platform` | `android`, `ios`, `web` | With `--name` | Platform of the certificate. Without ID and without name and platform, asks `Select the platform:`, `Select the type:` and `Select the certificate:`. |
| `--type` | `development`, `production` | No | Needed only when two certificates share name and platform. |
| `--json` | boolean | No | Print the certificate as JSON. |

### apps:certificates:list

List the certificates of an app.

```bash
npx @capawesome/cli apps:certificates:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--platform` | `android`, `ios`, `web` | No | List only certificates for this platform. |
| `--type` | `development`, `production` | No | List only certificates of this type. |
| `--limit` | number | No | Maximum number of certificates. |
| `--offset` | number | No | Number of certificates to skip. |
| `--json` | boolean | No | Print the certificates as a JSON array. |

### apps:certificates:update

Change a certificate. The certificate is selected by ID only. `--name` sets a new name.

```bash
npx @capawesome/cli apps:certificates:update --app-id <APP_ID> --certificate-id <CERTIFICATE_ID> --name "<NEW_NAME>"
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--certificate-id` | string | Yes | Asks `Enter the certificate ID:`. |
| `--name` | string | No | New name of the certificate. |
| `--password` | string | No | Password of the certificate file. |
| `--key-alias` | string | No | Key alias. |
| `--key-password` | string | No | Key password. |

The option `--type` still exists but is deprecated.

## Channels

Every app has a default channel named `default`. A bundle that is uploaded without `--channel` goes to the default channel of the app.

### apps:channels:create

Create a channel.

```bash
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL_NAME> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--name` | string | Yes | Name of the channel. Asks `Enter the name of the channel:`. |
| `--protected` | boolean | No | Protect the channel. A protected channel accepts only signed builds. Default: not protected. |
| `--ignore-errors` | boolean | No | Print the error and exit with code 0 when the channel cannot be created, for example because it exists already. |
| `--json` | boolean | No | Print `{ "id": "<CHANNEL_ID>" }`. |
| `--expires-in-days` | number | No | Deprecated. It has no effect. |

### apps:channels:delete

Delete a channel.

```bash
npx @capawesome/cli apps:channels:delete --app-id <APP_ID> --name <CHANNEL_NAME> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--channel-id` | string | One of the two | ID of the channel. |
| `--name` | string | One of the two | Name of the channel. If both are missing, asks `Select the channel to delete:`. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this channel?`. |

### apps:channels:get

Print one channel. This command never asks. It fails when `--app-id` is missing or when both `--channel-id` and `--name` are missing.

```bash
npx @capawesome/cli apps:channels:get --app-id <APP_ID> --name <CHANNEL_NAME> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | ID of the app. No question. |
| `--channel-id` | string | One of the two | ID of the channel. |
| `--name` | string | One of the two | Name of the channel. No question. |
| `--json` | boolean | No | Print the channel as JSON. |

### apps:channels:list

List the channels of an app.

```bash
npx @capawesome/cli apps:channels:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--limit` | number | No | Maximum number of channels. |
| `--offset` | number | No | Number of channels to skip. |
| `--json` | boolean | No | Print the channels as a JSON array. |

### apps:channels:pause

Pause a channel.

```bash
npx @capawesome/cli apps:channels:pause --app-id <APP_ID> --channel <CHANNEL_NAME>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--channel` | string | Yes | Name of the channel. Asks `Enter the name of the channel to pause:`. |

### apps:channels:resume

Resume a paused channel.

```bash
npx @capawesome/cli apps:channels:resume --app-id <APP_ID> --channel <CHANNEL_NAME>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--channel` | string | Yes | Name of the channel. Asks `Enter the name of the channel to resume:`. |

### apps:channels:update

Change a channel. The channel is selected by ID only. `--name` sets a new name.

```bash
npx @capawesome/cli apps:channels:update --app-id <APP_ID> --channel-id <CHANNEL_ID> --name <NEW_CHANNEL_NAME>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--channel-id` | string | Yes | Asks `Enter the channel ID:`. |
| `--name` | string | No | New name of the channel. |
| `--protected` | boolean | No | Protect the channel. |

## Native Configurations

A native configuration sets the display name and the package name of an Android or iOS build, for example for a white-label app. A field that is left empty stays as it is in the native project.

### apps:configurations:create

Create a native configuration.

```bash
npx @capawesome/cli apps:configurations:create --app-id <APP_ID> --name "<CONFIGURATION_NAME>" --display-name "<DISPLAY_NAME>" --package-name <PACKAGE_NAME> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--name` | string | Yes | Name of the native configuration. Asks `Enter the name of the native configuration:`. |
| `--display-name` | string | No | App name that is shown on the home screen. |
| `--package-name` | string | No | Package name of the app: the application ID on Android, the bundle ID on iOS. |
| `--json` | boolean | No | Print `{ "id": "<CONFIGURATION_ID>" }`. |

### apps:configurations:delete

Delete a native configuration.

```bash
npx @capawesome/cli apps:configurations:delete --app-id <APP_ID> --name "<CONFIGURATION_NAME>" --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--configuration-id` | string | One of the two | ID of the native configuration. |
| `--name` | string | One of the two | Name of the native configuration. If both are missing, asks `Select the native configuration to delete:`. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this native configuration?`. |

### apps:configurations:get

Print one native configuration.

```bash
npx @capawesome/cli apps:configurations:get --app-id <APP_ID> --name "<CONFIGURATION_NAME>" --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--configuration-id` | string | One of the two | ID of the native configuration. |
| `--name` | string | One of the two | Name of the native configuration. If both are missing, asks `Select the native configuration:`. |
| `--json` | boolean | No | Print the native configuration as JSON. |

### apps:configurations:list

List the native configurations of an app.

```bash
npx @capawesome/cli apps:configurations:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--limit` | number | No | Maximum number of native configurations. |
| `--offset` | number | No | Number of native configurations to skip. |
| `--json` | boolean | No | Print the native configurations as a JSON array. |

### apps:configurations:update

Change a native configuration. It is selected by ID only. `--name` sets a new name.

```bash
npx @capawesome/cli apps:configurations:update --app-id <APP_ID> --configuration-id <CONFIGURATION_ID> --display-name "<DISPLAY_NAME>" --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--configuration-id` | string | Yes | Asks `Select the native configuration to update:`. |
| `--name` | string | No | New name of the native configuration. |
| `--display-name` | string | No | App name on the home screen. An empty string clears it. |
| `--package-name` | string | No | Package name of the app. An empty string clears it. |
| `--json` | boolean | No | Print the updated native configuration as JSON. |

## Deployments

A deployment sends one build to one target. A web build goes to a Live Update channel. An Android or iOS build goes to a store destination.

### apps:deployments:cancel

Cancel a running deployment. The command asks for no confirmation.

```bash
npx @capawesome/cli apps:deployments:cancel --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--deployment-id` | string (UUID) | Yes | Asks `Which deployment do you want to cancel:`. |

### apps:deployments:create

Deploy an existing build.

Android or iOS build to a store destination:

```bash
npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --destination "<DESTINATION_NAME>" --failure-summary --json
```

Web build to a Live Update channel:

```bash
npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --channel <CHANNEL_NAME> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--build-id` | string (UUID) | One of the two | ID of the build to deploy. |
| `--build-number` | string | One of the two | Number of the build, for example `42`. If both are missing, asks `Select the platform of the build you want to deploy:` and then `Select the build you want to deploy:`. |
| `--destination` | string | Yes for Android and iOS builds | Name of the destination. Asks `Which destination do you want to deploy to:`. |
| `--channel` | string | Yes for web builds | Name of the channel. Asks `Enter the channel name to deploy to:`. |
| `--release-notes` | string | No | Release notes for the deployment, default text. Android and iOS only. |
| `--release-notes-locale` | string[] | No | Translated release notes as `<locale>=<text>`. Repeatable. Needs `--release-notes`. |
| `--release-notes-file` | string | No | Path to a JSON file with release notes by locale. The key `default` is required. Not together with the two options above. |
| `--detached` | boolean | No | Exit as soon as the deployment is created. Do not wait for it. |
| `--failure-summary` | boolean | No | Print an AI summary of the failure when the deployment fails. Without it a terminal asks `Do you want Capawesome Cloud Assist to explain what went wrong?` after a failed deployment. |
| `--json` | boolean | No | Print `{ "id": "<DEPLOYMENT_ID>" }` as the last output. |

Behavior:

- For an Android or iOS build the command waits for the deployment and exits with code 1 when it fails. `--detached` turns the waiting off.
- Where a time limit can end the command, as in an agent shell, add `--detached`. Then read the state with `apps:deployments:get --json` in the field `job.status`.
- For a web build the command never waits.
- To roll a channel back, deploy an earlier web build to it, or use `apps:liveupdates:rollback`.

### apps:deployments:failure-summary

Print an AI summary of why a deployment failed (Capawesome Cloud Assist).

```bash
npx @capawesome/cli apps:deployments:failure-summary --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--deployment-id` | string (UUID) | Yes | Asks `Which deployment do you want a failure summary for?`. |

### apps:deployments:get

Print one deployment. This command never asks. It fails when `--app-id` or `--deployment-id` is missing.

```bash
npx @capawesome/cli apps:deployments:get --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | ID of the app. No question. |
| `--deployment-id` | string | Yes | ID of the deployment. No question. |
| `--json` | boolean | No | Print the deployment as JSON. The object holds the related build in `appBuild` and the related job in `job`. |

### apps:deployments:list

List the deployments of an app.

```bash
npx @capawesome/cli apps:deployments:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--build-id` | string | No | List only deployments of this build. |
| `--channel-id` | string | No | List only deployments to this channel. |
| `--destination-id` | string | No | List only deployments to this destination. |
| `--limit` | number | No | Maximum number of deployments. |
| `--offset` | number | No | Number of deployments to skip. |
| `--json` | boolean | No | Print the deployments as a JSON array. Each holds `appBuild` and `job`. |

### apps:deployments:logs

Print the log of a deployment. For a running deployment the command keeps printing new lines until it is finished.

```bash
npx @capawesome/cli apps:deployments:logs --app-id <APP_ID> --deployment-id <DEPLOYMENT_ID>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--deployment-id` | string (UUID) | Yes | Asks `Which deployment do you want to view the logs for?`. |

## Destinations

A destination is a target for native builds: App Store Connect, Google Play, Firebase App Distribution or Huawei AppGallery.

### apps:destinations:create

Create a destination. The required options depend on `--type`.

Google Play:

```bash
npx @capawesome/cli apps:destinations:create --app-id <APP_ID> --name "<DESTINATION_NAME>" --platform android --type google-play --android-package-name <PACKAGE_NAME> --google-play-track internal --android-build-artifact-type aab --android-release-status draft --google-service-account-key-file <PATH_TO_KEY_JSON> --json
```

App Store Connect with an API key:

```bash
npx @capawesome/cli apps:destinations:create --app-id <APP_ID> --name "<DESTINATION_NAME>" --platform ios --type apple-app-store-connect --apple-api-key-file <PATH_TO_P8> --apple-api-key-id <KEY_ID> --apple-issuer-id <ISSUER_ID> --apple-team-id <TEAM_ID> --json
```

Options for every type:

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--name` | string | Yes | Name of the destination. Asks `Enter the name of the destination:`. |
| `--platform` | `android`, `ios` | Yes for apps of type `capacitor` or `cordova` | Taken from the app type for apps of type `android` or `ios`. Asks `Select the platform:`. |
| `--type` | `apple-app-store-connect`, `firebase-app-distribution`, `google-play`, `huawei-appgallery` | No | Android supports `google-play`, `firebase-app-distribution` and `huawei-appgallery`. iOS supports `apple-app-store-connect` and `firebase-app-distribution`. Without a terminal the default is `google-play` for Android and `apple-app-store-connect` for iOS. A terminal asks `Select the destination type:`. |
| `--json` | boolean | No | Print `{ "id": "<DESTINATION_ID>" }`. |

Options for `google-play`:

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--google-play-track` | string | Yes | Google Play track, for example `internal`, `alpha`, `beta` or `production`. Asks `Enter the Google Play track:`. |
| `--android-package-name` | string | Yes | Android package name. Asks `Enter the Android package name:`. |
| `--android-build-artifact-type` | `aab`, `apk` | Yes | Asks `Select the publishing format:`. |
| `--android-release-status` | `completed`, `draft` | Yes | Asks `Select the release status:`. |
| `--google-service-account-key-file` | string | Yes | Path to the Google service account key JSON file. Asks `Enter the path to the Google service account key JSON file:`. |
| `--default-language` | string | No | Language of the default release notes text, for example `en-US`. |

Options for `apple-app-store-connect`. Use one of the two ways to sign in:

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--apple-api-key-file` | string | Yes with an API key | Path to the Apple API key (`.p8`) file. |
| `--apple-api-key-id` | string | Yes with an API key | Apple API key ID. |
| `--apple-issuer-id` | string | Yes with an API key | Apple issuer ID. |
| `--apple-id` | string | Yes with a password | Apple ID. |
| `--apple-app-id` | string | Yes with a password | Apple app ID. |
| `--apple-app-password` | string | Yes with a password | App-specific password. If none of these six options is set, asks `Select the authentication method:`. |
| `--apple-team-id` | string | Yes | Apple team ID. Asks `Enter the Apple Team ID:`. |
| `--apple-beta-group` | string[] | No | Name of an external TestFlight beta group. Repeatable or comma-separated. Needs an API key. |
| `--apple-submit-for-review` | `true`, `false` | No | Submit the build for App Review after the upload. Needs an API key. |
| `--apple-release-type` | `after-approval`, `manual` | No | How the App Store version is released after approval. |
| `--apple-reject-if-possible` | `true`, `false` | No | Cancel a submission that waits for review before the new build is submitted. |

Options for `firebase-app-distribution`:

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--firebase-app-id` | string | Yes | Firebase app ID. Asks `Enter the Firebase app ID:`. |
| `--google-service-account-key-file` | string | Yes | Path to the Google service account key JSON file. |
| `--android-build-artifact-type` | `aab`, `apk` | Yes for Android | Asks `Select the publishing format:`. |
| `--firebase-tester-group` | string[] | No | Alias of a Firebase tester group. Repeatable or comma-separated. Without it a terminal asks `Enter the Firebase tester group aliases, comma-separated (leave empty to skip):`. This command has no `--yes`. Pass the option or run without a terminal. |

Options for `huawei-appgallery`:

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--huawei-app-id` | string | Yes | Huawei AppGallery app ID. |
| `--huawei-client-id` | string | Yes | Huawei AppGallery Connect API client ID. |
| `--huawei-client-secret` | string | Yes | Huawei AppGallery Connect API client secret. |
| `--android-build-artifact-type` | `aab`, `apk` | Yes | Asks `Select the publishing format:`. |
| `--android-release-status` | `completed`, `draft` | Yes | Asks `Select the release status:`. |
| `--default-language` | string | No | Language of the default release notes text, for example `en-US`. |

### apps:destinations:delete

Delete a destination.

```bash
npx @capawesome/cli apps:destinations:delete --app-id <APP_ID> --destination-id <DESTINATION_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--destination-id` | string | Either this, or `--name` with `--platform` | ID of the destination. |
| `--name` | string | Either `--destination-id`, or this with `--platform` | Name of the destination. |
| `--platform` | `android`, `ios` | With `--name` | Platform of the destination. Without ID and without name and platform, asks `Select the platform:` and `Select the destination to delete:`. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this destination?`. |

### apps:destinations:get

Print one destination.

```bash
npx @capawesome/cli apps:destinations:get --app-id <APP_ID> --destination-id <DESTINATION_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--destination-id` | string | Either this, or `--name` with `--platform` | ID of the destination. |
| `--name` | string | Either `--destination-id`, or this with `--platform` | Name of the destination. |
| `--platform` | `android`, `ios` | With `--name` | Platform of the destination. Without ID and without name and platform, asks `Select the platform:` and `Select the destination:`. |
| `--json` | boolean | No | Print the destination as JSON. |

### apps:destinations:list

List the destinations of an app.

```bash
npx @capawesome/cli apps:destinations:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--platform` | `android`, `ios` | No | List only destinations for this platform. |
| `--limit` | number | No | Maximum number of destinations. |
| `--offset` | number | No | Number of destinations to skip. |
| `--json` | boolean | No | Print the destinations as a JSON array. |

### apps:destinations:update

Change a destination. It is selected by ID only. `--name` sets a new name. Only the options that are passed change.

```bash
npx @capawesome/cli apps:destinations:update --app-id <APP_ID> --destination-id <DESTINATION_ID> --google-play-track production
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--destination-id` | string | Yes | Asks `Enter the destination ID:`. |
| `--name` | string | No | New name of the destination. |
| `--android-package-name` | string | No | Android package name. |
| `--android-build-artifact-type` | `aab`, `apk` | No | Android build artifact type. |
| `--android-release-status` | `completed`, `draft` | No | Android release status. |
| `--google-play-track` | string | No | Google Play track. |
| `--app-google-service-account-key-id` | string | No | ID of a Google service account key that is already uploaded to the app. |
| `--apple-id` | string | No | Apple ID. |
| `--apple-app-id` | string | No | Apple app ID. |
| `--apple-app-password` | string | No | App-specific password. |
| `--apple-team-id` | string | No | Apple team ID. |
| `--apple-api-key-id` | string | No | Apple API key ID. |
| `--apple-issuer-id` | string | No | Apple issuer ID. |
| `--app-apple-api-key-id` | string | No | ID of an Apple API key that is already uploaded to the app. |
| `--apple-beta-group` | string[] | No | External TestFlight beta groups. Repeatable or comma-separated. `--apple-beta-group=` removes all groups. |
| `--apple-submit-for-review` | `true`, `false` | No | Submit the build for App Review after the upload. |
| `--apple-release-type` | `after-approval`, `manual` | No | How the App Store version is released after approval. |
| `--apple-reject-if-possible` | `true`, `false` | No | Cancel a submission that waits for review before the new build is submitted. |
| `--firebase-app-id` | string | No | Firebase app ID. |
| `--firebase-tester-group` | string[] | No | Firebase tester groups. Repeatable or comma-separated. `--firebase-tester-group=` removes all groups. |
| `--huawei-app-id` | string | No | Huawei AppGallery app ID. |
| `--huawei-client-id` | string | No | Huawei AppGallery Connect API client ID. |
| `--huawei-client-secret` | string | No | Huawei AppGallery Connect API client secret. |
| `--default-language` | string | No | Language of the default release notes text. `--default-language=` clears it. |

This command has no `--json`. It cannot upload a new key file. To change the key file, create a new destination.

## Devices

A device is one installation of the app that has asked for a live update. The device ID comes from the Live Update SDK (`getDeviceId()`) or from the Devices page of the Capawesome Cloud Console.

### apps:devices:delete

Delete a device.

```bash
npx @capawesome/cli apps:devices:delete --app-id <APP_ID> --device-id <DEVICE_ID> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--device-id` | string | Yes | Asks `Enter the device ID:`. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this device?`. |

### apps:devices:forcechannel

Pin one or more devices to a channel.

```bash
npx @capawesome/cli apps:devices:forcechannel --app-id <APP_ID> --device-id <DEVICE_ID> --channel <CHANNEL_NAME>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--device-id` | string[] | Yes | ID of the device. Repeatable. Asks `Enter the device ID:`. |
| `--channel` | string | Yes | Name of the channel. Asks `Enter the name of the channel to force:`. |

### apps:devices:probe

Check whether a device would get a live update right now.

```bash
npx @capawesome/cli apps:devices:probe --app-id <APP_ID> --device-id <DEVICE_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--device-id` | string | Yes | Asks `Enter the device ID:`. |
| `--json` | boolean | No | Print the result as JSON. |

The JSON object holds:

- `result`: `available` (an update waits for the device), `up_to_date` (the device has the latest bundle) or `skipped` (no update for this device).
- `reason`: why no update is available, or `null`.
- `channelName`: the channel the device uses, or `null`.
- `bundle`: `{ "id": "<BUNDLE_ID>" }` or `null`.

### apps:devices:unforcechannel

Remove the pinned channel from one or more devices.

```bash
npx @capawesome/cli apps:devices:unforcechannel --app-id <APP_ID> --device-id <DEVICE_ID>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--device-id` | string[] | Yes | ID of the device. Repeatable. Asks `Enter the device ID:`. |

## Environments

An environment is a named set of variables and secrets for builds.

### apps:environments:create

Create an environment.

```bash
npx @capawesome/cli apps:environments:create --app-id <APP_ID> --name <ENVIRONMENT_NAME> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--name` | string | Yes | Name of the environment. Asks `Enter the name of the environment:`. |
| `--json` | boolean | No | Print `{ "id": "<ENVIRONMENT_ID>" }`. |

### apps:environments:delete

Delete an environment.

```bash
npx @capawesome/cli apps:environments:delete --app-id <APP_ID> --name <ENVIRONMENT_NAME> --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--environment-id` | string | One of the two | ID of the environment. |
| `--name` | string | One of the two | Name of the environment. If both are missing, asks `Select the environment to delete:`. |
| `--yes`, `-y` | boolean | No | Skip the question `Are you sure you want to delete this environment?`. |

### apps:environments:get

Print one environment with its variables and the keys of its secrets. Secret values are never printed.

```bash
npx @capawesome/cli apps:environments:get --app-id <APP_ID> --name <ENVIRONMENT_NAME> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--environment-id` | string | One of the two | ID of the environment. |
| `--name` | string | One of the two | Name of the environment. If both are missing, asks `Select the environment:`. |
| `--json` | boolean | No | Print the environment as JSON. |

### apps:environments:list

List the environments of an app.

```bash
npx @capawesome/cli apps:environments:list --app-id <APP_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--limit` | number | No | Maximum number of environments. |
| `--offset` | number | No | Number of environments to skip. |
| `--json` | boolean | No | Print the environments as a JSON array, with variables and secret keys. |

### apps:environments:set

Set variables and secrets of an environment. At least one variable or secret is required.

```bash
npx @capawesome/cli apps:environments:set --app-id <APP_ID> --name <ENVIRONMENT_NAME> --variable API_URL=https://api.example.com --secret-file <PATH_TO_SECRETS_ENV_FILE>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--environment-id` | string | One of the two | ID of the environment. |
| `--name` | string | One of the two | Name of the environment. If both are missing, asks `Select the environment:`. |
| `--variable` | string[] | No | Variable as `key=value`. Repeatable. |
| `--variable-file` | string | No | Path to a file with variables in `.env` format. |
| `--secret` | string[] | No | Secret as `key=value`. Repeatable. The value lands in the shell history. Prefer `--secret-file`. |
| `--secret-file` | string | No | Path to a file with secrets in `.env` format. |

Format of a `.env` file: one `KEY=value` per line. Empty lines and lines that start with `#` are ignored. A line without a value is skipped.

### apps:environments:unset

Remove variables and secrets from an environment. At least one key is required.

```bash
npx @capawesome/cli apps:environments:unset --app-id <APP_ID> --name <ENVIRONMENT_NAME> --variable API_URL --secret API_KEY
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string | Yes | App question. |
| `--environment-id` | string | One of the two | ID of the environment. |
| `--name` | string | One of the two | Name of the environment. If both are missing, asks `Select the environment:`. |
| `--variable` | string[] | No | Key of a variable to remove. Repeatable. |
| `--secret` | string[] | No | Key of a secret to remove. Repeatable. |

## Live Updates

Options for native versions. Several commands below share them:

| Option | Description |
| --- | --- |
| `--android-min` | Minimum Android version that the bundle supports. A version name (`versionName`) such as `1.2.3`, or a version code (`versionCode`) if the app still uses version codes. |
| `--android-max` | Maximum Android version that the bundle supports. A version name (`versionName`) such as `1.2.3`, or a version code (`versionCode`) if the app still uses version codes. |
| `--android-eq` | Exact Android version of the native binary that already includes this bundle. A version name (`versionName`) such as `1.2.3`, or a version code (`versionCode`) if the app still uses version codes. Devices on that version do not download it while they run their built-in bundle. |
| `--ios-min` | Minimum iOS version that the bundle supports. A version name (`CFBundleShortVersionString`) such as `1.2.3`, or a version code (`CFBundleVersion`) if the app still uses version codes. |
| `--ios-max` | Maximum iOS version that the bundle supports. A version name (`CFBundleShortVersionString`) such as `1.2.3`, or a version code (`CFBundleVersion`) if the app still uses version codes. |
| `--ios-eq` | Exact iOS version of the native binary that already includes this bundle. A version name (`CFBundleShortVersionString`) such as `1.2.3`, or a version code (`CFBundleVersion`) if the app still uses version codes. Devices on that version do not download it while they run their built-in bundle. |
| `--electron-min` | Minimum Electron app version (`version` in `electron/package.json`) that the bundle supports. Format `major[.minor[.patch]]`. No prerelease suffix. |
| `--electron-max` | Maximum Electron app version that the bundle supports. Same format. |
| `--electron-eq` | Exact Electron app version of the native binary that already includes this bundle. Same format. |

All of them have the type string and are optional.

### apps:liveupdates:bundle

Create a `bundle.zip` file from built web assets, with a manifest file. This command works without a login.

```bash
npx @capawesome/cli apps:liveupdates:bundle --input-path <WEB_ASSETS_DIR> --output-path ./bundle.zip --overwrite
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--input-path` | string | Yes | Folder with the built web assets, for example `dist` or `www`. It must hold an `index.html` file. Asks `Enter the path to the web assets directory (e.g., dist or www):`. |
| `--output-path` | string | No | Path of the zip file to write. Default: `./bundle.zip`. |
| `--overwrite` | boolean | No | Replace the output file if it exists. Without it a terminal asks `Output file already exists. Overwrite?`. Without a terminal the command fails. |
| `--skip-manifest` | boolean | No | Do not create the manifest file. |

### apps:liveupdates:create

Build the web assets on Capawesome Cloud and deploy the result to one or more channels. The command always waits for the build. This uses build minutes.

```bash
npx @capawesome/cli apps:liveupdates:create --app-id <APP_ID> --git-ref main --channel <CHANNEL_NAME> --json --yes
```

The command has no `--detached`. Where a time limit can end the command, as in an agent shell, do the same work in single steps:

1. Start a web build: `npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform web --git-ref main --detached --json --yes`
2. Read its state with `apps:builds:get` until `job.status` is `succeeded`.
3. If the live update needs native version limits, set them with `apps:liveupdates:setnativeversions`.
4. Deploy the build: `npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --channel <CHANNEL_NAME> --json`

A rollout below 100 percent from the first moment needs `apps:liveupdates:create` with `--rollout-percentage`.

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--channel` | string[] | Yes | Name of the channel to deploy to. Repeatable or comma-separated. Asks `Enter the channel name to deploy to:`. |
| `--git-ref` | string | One source is required | Branch, tag or commit SHA to build. Not together with `--path` or `--url`. If all three are missing, asks `Enter the Git reference (branch, tag, or commit SHA):`. |
| `--path` | string | One source is required | Local source folder to upload. It must hold a `package.json` file. A zip file is not accepted here. |
| `--url` | string | One source is required | URL of a zip file to use as the source. |
| `--certificate` | string | No | Name of the certificate for signing. Without it a terminal asks `Do you want to select a certificate?`. |
| `--environment` | string | No | Name of the environment. Without it a terminal asks `Do you want to select an environment?`. |
| `--stack` | `macos-sequoia`, `macos-tahoe`, `macos-golden-gate` | No | Build stack. Default: the default build stack of the app. |
| `--variable` | string[] | No | Extra environment variable for this build, as `key=value`. Repeatable. |
| `--variable-file` | string | No | Path to a file with extra environment variables in `.env` format. |
| `--rollout-percentage` | number (integer, 0 to 100) | No | Share of devices that get the update. Default: `100`. |
| `--android-min`, `--android-max`, `--android-eq`, `--ios-min`, `--ios-max`, `--ios-eq` | string | No | See the table above. This command has no Electron options. |
| `--custom-property` | string[] | No | Custom property as `key=value`. Repeatable. Up to 10. |
| `--json` | boolean | No | Print `{ "appBuildId", "appBuildNumberAsString", "appDeploymentIds" }` as the last output. |
| `--yes`, `-y` | boolean | No | Skip the two questions about certificate and environment. |

### apps:liveupdates:generatemanifest

Create the manifest file for delta updates inside a folder of built web assets. This command works without a login.

```bash
npx @capawesome/cli apps:liveupdates:generatemanifest --path <WEB_ASSETS_DIR>
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--path` | string | Yes | Folder with the built web assets, for example `dist` or `www`. Asks `Enter the path to the web assets folder (e.g., dist or www):`. |

### apps:liveupdates:generatesigningkey

Create an RSA key pair for code signing of live updates. This command works without a login.

First check that no key exists: `ls private.pem public.pem`. If a file exists, stop and ask the user. The command replaces both files without a question. An app that is already released with the old public key accepts no update that is signed with a new key.

```bash
npx @capawesome/cli apps:liveupdates:generatesigningkey --app-type capacitor --public-key-path public.pem --private-key-path private.pem
```

If other paths are passed with `--public-key-path` and `--private-key-path`, check those paths in place of `private.pem` and `public.pem`.

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-type` | `capacitor`, `cordova` | No | Which configuration snippet to print for the public key. Without it a terminal asks `Which app type do you want to configure code signing for?`. Without a terminal no snippet is printed. |
| `--key-size` | `2048`, `3072`, `4096` | No | RSA key size in bits. Default: `2048`. |
| `--public-key-path` | string | No | Where to save the public key. Default: `public.pem`. |
| `--private-key-path` | string | No | Where to save the private key. Default: `private.pem`. |

Never commit the private key. Add its path to `.gitignore`.

### apps:liveupdates:register

Register a bundle that is hosted on another server and deploy it to a channel.

```bash
npx @capawesome/cli apps:liveupdates:register --app-id <APP_ID> --url https://example.com/bundle.zip --channel <CHANNEL_NAME> --json --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--url` | string | Yes | URL of the hosted bundle file. It must start with `https://`. Asks `Enter the URL to the self-hosted bundle file:`. |
| `--app-id` | string (UUID) | Yes | App question. |
| `--channel` | string | No | Name of the channel. Without it a terminal asks `Do you want to deploy to a specific channel?`. |
| `--path` | string | No | Path to the same bundle as a local zip file. Used only to compute the checksum and the signature. |
| `--private-key` | string | No | Private key for signing: the path to a `.pem` file, or the key content. Needs `--path`. |
| `--rollout-percentage` | number (integer, 0 to 100) | No | Share of devices that get the update. Default: `100`. |
| `--git-ref` | string | No | Branch, tag or commit SHA to link with the bundle. |
| `--android-min`, `--android-max`, `--android-eq`, `--ios-min`, `--ios-max`, `--ios-eq`, `--electron-min`, `--electron-max`, `--electron-eq` | string | No | See the table above. |
| `--custom-property` | string[] | No | Custom property as `key=value`. Repeatable. Up to 10. |
| `--json` | boolean | No | Print `{ "appBuildId", "appBuildArtifactId" }` as the last output. |
| `--yes`, `-y` | boolean | No | Skip the channel question and the question `Are you sure you want to register bundle from URL ...?`. |
| `--commit-message`, `--commit-ref`, `--commit-sha` | string | No | Deprecated. Use `--git-ref`. |
| `--expires-in-days` | number | No | Deprecated. It has no effect. |

### apps:liveupdates:rollback

Roll a channel back to an earlier build. The command creates a new deployment with that build. It looks at the last 5 deployments of the channel.

```bash
npx @capawesome/cli apps:liveupdates:rollback --app-id <APP_ID> --channel <CHANNEL_NAME> --steps 1
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--channel` | string | Yes | Name of the channel. Asks `Enter the channel name to rollback:`. |
| `--steps` | number (integer, 1 to 5) | Yes | How many deployments to go back. `1` is the deployment before the current one. Asks `Which deployment do you want to rollback to:`. |

The command fails with `Channel has no previous deployments to rollback to.` when the channel has fewer than two deployments.

### apps:liveupdates:rollout

Change the rollout percentage of the active build of a channel.

```bash
npx @capawesome/cli apps:liveupdates:rollout --app-id <APP_ID> --channel <CHANNEL_NAME> --percentage 50
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | App question. |
| `--channel` | string | Yes | Name of the channel. Asks `Enter the channel name to update rollout for:`. |
| `--percentage` | number (integer, 0 to 100) | Yes | Share of devices that get the update. Asks `Enter the rollout percentage (0-100):`. |

### apps:liveupdates:setnativeversions

Set the native version limits of a web build. This command never asks. It fails when `--app-id` or `--build-id` is missing.

```bash
npx @capawesome/cli apps:liveupdates:setnativeversions --app-id <APP_ID> --build-id <BUILD_ID> --android-min 1.2.0 --ios-min 1.2.0
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--app-id` | string (UUID) | Yes | ID of the app. No question. |
| `--build-id` | string (UUID) | Yes | ID of the web build. No question. |
| `--android-min`, `--android-max`, `--android-eq`, `--ios-min`, `--ios-max`, `--ios-eq` | string | No | See the table above. This command has no Electron options. |

### apps:liveupdates:upload

Upload built web assets from the local machine and deploy them to a channel. Build the web assets first, for example with `npm run build`. This uses no build minutes.

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --json --yes
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--path` | string | Yes | Folder with the built web assets, for example `dist` or `www`, or a zip file. A folder must hold an `index.html` file. Asks `Enter the path to the web assets directory (e.g., dist or www):`. |
| `--app-id` | string (UUID) | Yes | App question. |
| `--channel` | string | No | Name of the channel. Default: the default channel of the app. Without it a terminal asks `Do you want to deploy to a specific channel?`. |
| `--artifact-type` | `zip`, `manifest` | No | `zip` uploads one zip file. `manifest` uploads single files for delta updates and needs a folder as `--path`. Default: `zip`. |
| `--private-key` | string | No | Private key for signing: the path to a `.pem` file, or the key content. Locally pass the path. In CI the content from a secret variable is fine. |
| `--rollout-percentage` | number (integer, 0 to 100) | No | Share of devices that get the update. Default: `100`. |
| `--git-ref` | string | No | Branch, tag or commit SHA to link with the bundle. |
| `--android-min`, `--android-max`, `--android-eq`, `--ios-min`, `--ios-max`, `--ios-eq`, `--electron-min`, `--electron-max`, `--electron-eq` | string | No | See the table above. |
| `--custom-property` | string[] | No | Custom property as `key=value`. Repeatable. Up to 10. |
| `--json` | boolean | No | Print `{ "appBuildId", "appBuildArtifactId" }` as the last output. |
| `--yes`, `-y` | boolean | No | Skip the channel question and the question `Are you sure you want to upload a bundle from path ... for app ...?`. |
| `--commit-message`, `--commit-ref`, `--commit-sha` | string | No | Deprecated. Use `--git-ref`. |
| `--expires-in-days` | number | No | Deprecated. It has no effect. |

The command warns when the folder holds source map files or symbolic links. Symbolic links are skipped.

## Organizations

### organizations:create

Create an organization.

```bash
npx @capawesome/cli organizations:create --name "<ORGANIZATION_NAME>" --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--name` | string | Yes | Name of the organization. Asks `Enter the name of the organization:`. |
| `--json` | boolean | No | Print `{ "id": "<ORGANIZATION_ID>" }`. |

### organizations:get

Print one organization. This command never asks. It fails when `--organization-id` is missing.

```bash
npx @capawesome/cli organizations:get --organization-id <ORGANIZATION_ID> --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--organization-id` | string | Yes | ID of the organization. No question. |
| `--json` | boolean | No | Print the organization as JSON. |

### organizations:list

List the organizations of the signed-in user. This command never asks.

```bash
npx @capawesome/cli organizations:list --json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `--limit` | number | No | Maximum number of organizations. |
| `--offset` | number | No | Number of organizations to skip. |
| `--json` | boolean | No | Print the organizations as a JSON array. |

## Utility

### api

Send one request to the Capawesome Cloud API and print the response body. Use it for an endpoint that no other command covers. The CLI adds the token and the base URL. The API reference is at `https://api.cloud.capawesome.io/docs`.

```bash
npx @capawesome/cli api '/v1/apps?limit=10'
```

Send a JSON body from a file. The method is then `POST` by default:

```bash
npx @capawesome/cli api /v1/apps/<APP_ID>/channels --body-path channel.json
```

| Option | Type | Required | Description and terminal question |
| --- | --- | --- | --- |
| `<path>` | positional argument | Yes | Path of the API, such as `/v1/apps`. It can carry a query string. Put it in single quotes when it holds `?` or `&`. Asks `Enter the path of the API:`. |
| `--method` | `DELETE`, `GET`, `PATCH`, `POST`, `PUT` | No | HTTP method. Default: `GET`, or `POST` when `--body-path` is set. |
| `--body-path` | string | No | JSON file to send as the request body, or `-` to read the body from stdin. Not together with `--method GET`. |

A JSON response is printed as formatted JSON. Any other response is printed as received. The command takes exactly one path.

### doctor

Print the versions that matter for a bug report: Node.js, npm, the CLI and the operating system. No options. No question. No login needed.

```bash
npx @capawesome/cli doctor
```

## Deprecated Commands and Options

These commands still exist but do nothing. Each prints a deprecation warning and exits with code 1. Their options have no effect. Never use them.

| Command | Use this |
| --- | --- |
| `apps:bundles:create` | `apps:liveupdates:upload`, `apps:liveupdates:create` or `apps:liveupdates:register` |
| `apps:bundles:update` | `apps:liveupdates:rollout` or `apps:liveupdates:setnativeversions` |
| `apps:bundles:delete` | No replacement. |
| `manifests:generate` | `apps:liveupdates:generatemanifest` |

These options still exist but should not be used:

| Option | Commands | Use this |
| --- | --- | --- |
| `--expires-in-days` | `apps:channels:create`, `apps:liveupdates:upload`, `apps:liveupdates:register` | Nothing. The option has no effect. The data retention of the plan of the organization decides when channels and bundles expire. |
| `--commit-message`, `--commit-ref`, `--commit-sha` | `apps:liveupdates:upload`, `apps:liveupdates:register` | `--git-ref` |
| `--type` | `apps:certificates:create`, `apps:certificates:update` | Nothing. The type is found automatically. |
| `--type app-store-connect` | `apps:destinations:create` | `--type apple-app-store-connect` |
