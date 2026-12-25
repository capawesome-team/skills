# Manual Fallback: Migrating Without the Organization Export

Use this path only when the user has no admin access to the Ionic Appflow organization, or the export is not available. Every resource is created by hand with the Capawesome CLI.

Do Steps 1, 2.1, 2.2, and 2.3 of `SKILL.md` first. They detect the Appflow features, check the CLI login, give the `<ORGANIZATION_ID>`, and connect the Git provider.

> **Hard rule:** Credential files stay closed. Ask the user for **file paths** to keystores, `.p12` files, provisioning profiles, service account keys, and API key files. Pass those paths to the CLI and never open the files. A password is typed by the user into the CLI in the user's own terminal. Never ask for a password or a secret value in the chat, and never put one into a command.

The values to recreate (channel names, environment variables, certificate names, destinations, automations) are shown in the Appflow Dashboard. Ask the user to read them there.

## F.1 Create the App

```bash
npx @capawesome/cli apps:create --name "<APP_NAME>" --organization-id <ORGANIZATION_ID> --type capacitor --yes --json
```

Use `--type cordova` for a pure Cordova app. The JSON output holds the `id` of the app. Save it as `<APP_ID>`. It replaces the Appflow app ID in the app configuration and in all CI/CD commands.

## F.2 Recreate the Live Update Channels

Every new app already has a channel named `default`. Create one channel for each Appflow live update channel:

```bash
npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL_NAME> --ignore-errors
```

## F.3 Link the Git Repository

Run this inside the repository of the project. The CLI reads the `origin` remote and uses the first Git connection of the organization for that provider:

```bash
npx @capawesome/cli apps:link --app-id <APP_ID>
```

If the command reports that no Git connection exists, do Step 2.3 of `SKILL.md` first. If it reports an unsupported Git provider, the user selects the repository on the **Git repository** page of the app in the Console.

## F.4 Upload the Signing Certificates

The CLI asks for the certificate password. That needs a terminal with a person. Give the user the command with all other values filled in. The user runs it in their own terminal and types the password there.

Android keystore:

```bash
npx @capawesome/cli apps:certificates:create --app-id <APP_ID> --name "<CERTIFICATE_NAME>" --platform android --file <KEYSTORE_PATH> --key-alias <KEY_ALIAS>
```

iOS certificate with its provisioning profile. Repeat `--provisioning-profile` for more profiles:

```bash
npx @capawesome/cli apps:certificates:create --app-id <APP_ID> --name "<CERTIFICATE_NAME>" --platform ios --file <P12_PATH> --provisioning-profile <PROFILE_PATH>
```

Use the same certificate names as in Appflow. Pipelines and automations select a certificate by name. For details, read the `capawesome-cloud` skill's `references/certificates-android.md` and `references/certificates-ios.md`.

## F.5 Recreate the Environments

Create each environment:

```bash
npx @capawesome/cli apps:environments:create --app-id <APP_ID> --name <ENVIRONMENT_NAME> --json
```

Set the variables. Repeat `--variable` for each one:

```bash
npx @capawesome/cli apps:environments:set --app-id <APP_ID> --name <ENVIRONMENT_NAME> --variable KEY=value
```

Rename the Appflow tool version variables: `OVERRIDE_NODE_VERSION` becomes `NODE_VERSION`, and `OVERRIDE_JAVA_VERSION` becomes `JAVA_VERSION`.

For secrets, ask the user to write them into a file in `.env` format (`KEY=value`, one per line) that lies **outside the repository**. Ask only for the path of that file. Pass the path and do not open the file:

```bash
npx @capawesome/cli apps:environments:set --app-id <APP_ID> --name <ENVIRONMENT_NAME> --secret-file <SECRET_FILE_PATH>
```

Remind the user to delete the secret file afterwards.

## F.6 Recreate the Native Configurations

A Capawesome Cloud configuration holds the app name and the bundle ID override of an Appflow native config:

```bash
npx @capawesome/cli apps:configurations:create --app-id <APP_ID> --name "<CONFIGURATION_NAME>" --display-name "<APP_DISPLAY_NAME>" --package-name <BUNDLE_ID> --json
```

Live Update plugin settings of an Appflow native config do not go here. They go into the app configuration (Step 9 of `SKILL.md`).

## F.7 Recreate the Store Destinations

Google Play. The user provides the path of the service account key file:

```bash
npx @capawesome/cli apps:destinations:create --app-id <APP_ID> --name "<DESTINATION_NAME>" --platform android --type google-play --android-package-name <PACKAGE_NAME> --google-play-track <TRACK> --android-build-artifact-type aab --android-release-status completed --google-service-account-key-file <KEY_FILE_PATH> --json
```

`--android-build-artifact-type` is `aab` or `apk`. `--android-release-status` is `completed` or `draft`.

App Store Connect with an API key. The user provides the path of the `.p8` file:

```bash
npx @capawesome/cli apps:destinations:create --app-id <APP_ID> --name "<DESTINATION_NAME>" --platform ios --type apple-app-store-connect --apple-team-id <TEAM_ID> --apple-api-key-file <P8_FILE_PATH> --apple-api-key-id <KEY_ID> --apple-issuer-id <ISSUER_ID> --json
```

Use the same destination names as in Appflow. For how to get these values, read the `capawesome-cloud` skill's `references/app-store-publishing.md`, `references/apple-app-store-credentials.md`, and `references/google-play-store-credentials.md`.

## F.8 Recreate the Automations

An automation starts a build inside Capawesome Cloud when a push matches its trigger. It needs the linked repository from F.3. Create one automation for each Appflow build automation.

Native build on a branch push:

```bash
npx @capawesome/cli apps:automations:create --app-id <APP_ID> --name "<AUTOMATION_NAME>" --platform android --type release --trigger-type branch --trigger-pattern <BRANCH> --certificate "<CERTIFICATE_NAME>" --environment <ENVIRONMENT_NAME> --destination "<DESTINATION_NAME>" --json
```

Web build that publishes a live update to one or more channels:

```bash
npx @capawesome/cli apps:automations:create --app-id <APP_ID> --name "<AUTOMATION_NAME>" --platform web --trigger-type branch --trigger-pattern <BRANCH> --channel <CHANNEL_NAME> --json
```

Rules for the options:

- `--platform` is `android`, `ios`, or `web`.
- `--type` is `debug` or `release` for Android, and `simulator`, `development`, `ad-hoc`, `app-store`, or `enterprise` for iOS. Leave it out for `web`.
- `--trigger-type` is `branch` or `tag`. Repeat `--trigger-pattern` for more patterns. A pattern that starts with `!` excludes the names it matches.
- Leave out `--certificate`, `--environment`, `--configuration`, `--destination`, and `--channel` when the Appflow automation did not use them. `--destination` and `--configuration` are for Android and iOS only. `--channel` is for `web` only.

See [Automations](https://capawesome.io/docs/cloud/automations.md) for the full reference. The `capawesome-cloud` skill covers automations in its `references/automations.md`.

## F.9 Continue

Continue with Step 8 of `SKILL.md` (Check the Native Build Setup).
