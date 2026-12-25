# CI/CD Migration

Replace Ionic Appflow CLI commands and credentials in external CI/CD pipelines with their Capawesome CLI equivalents.

Skip this guide if the project has no external CI/CD pipeline and relies on build automations only. The import already recreated the Appflow automations in Capawesome Cloud, so builds keep starting on the same branches. An automation runs inside Capawesome Cloud and needs no external pipeline and no stored token.

**Before editing any pipeline file:**

1. Collect the Capawesome Cloud app IDs from the `apps[].id` values of the import summary. To look them up later, run `npx @capawesome/cli apps:list --organization-id <ORGANIZATION_ID> --json`. Every `--app-id` value changes. Appflow app IDs are not valid in Capawesome Cloud.
2. Check the `renames` entries of the import summary. Apps, certificates, channels, configurations, destinations, and automations that hit a name conflict got a numeric suffix (e.g. `prod (2)`). A pipeline that selects them by name must use the new name.

## Command Mapping

| Appflow CLI Command | Capawesome CLI Equivalent |
|---|---|
| `appflow live-update upload-artifact` | `npx @capawesome/cli apps:liveupdates:upload` |
| `appflow live-update upload-artifact --signing-key <key>` | `npx @capawesome/cli apps:liveupdates:upload --private-key <PRIVATE_KEY_PATH>` |
| `appflow live-update generate-signing-key` | `npx @capawesome/cli apps:liveupdates:generatesigningkey` |
| `appflow live-update create-channel` | `npx @capawesome/cli apps:channels:create --app-id <APP_ID> --name <CHANNEL> --ignore-errors` |
| `appflow live-update delete-channel` | `npx @capawesome/cli apps:channels:delete --app-id <APP_ID> --name <CHANNEL> --yes` |
| `appflow live-update list-channels` | `npx @capawesome/cli apps:channels:list --app-id <APP_ID> --json` |
| `appflow live-update download-artifact` | `npx @capawesome/cli apps:builds:download --app-id <APP_ID> --build-id <BUILD_ID> --zip`. This downloads the artifact of a web build by build ID. There is no download by channel. Find the build ID with `apps:builds:list --app-id <APP_ID> --platform web --json` |
| `appflow live-update set-native-versions` | `npx @capawesome/cli apps:liveupdates:setnativeversions --app-id <APP_ID> --build-id <BUILD_ID>` with `--android-min`/`--android-max`/`--android-eq` and `--ios-min`/`--ios-max`/`--ios-eq`. Prefer versioned channels for new setups (see `live-update-sdk-migration.md`) |
| `appflow build android` / `appflow build ios` | `npx @capawesome/cli apps:builds:create --platform android` / `--platform ios` |
| `appflow build web` + `appflow deploy web` | `npx @capawesome/cli apps:liveupdates:create`. It builds the web assets in the cloud and deploys them to a channel in one command |
| `appflow deploy web` for a web build that already exists | `npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --channel <CHANNEL>` |
| `appflow deploy android` / `appflow deploy ios` | `npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-number <BUILD_NUMBER> --destination "<DESTINATION_NAME>"` |

Legacy pipelines may invoke the same commands via the `ionic-cloud` binary instead of `appflow` — replace those the same way.

Pin the CLI version in a pipeline, for example `npx @capawesome/cli@4.30.0`, so that a run does not change with a new CLI release.

## 1. Replace Authentication

The user creates a token in the [Capawesome Cloud Console](https://console.cloud.capawesome.io/settings/tokens) and stores it as a CI/CD secret named `CAPAWESOME_TOKEN`. Appflow personal access tokens do not work with the Capawesome CLI. Never ask the user to paste the token into the chat.

The CLI reads the token from the environment variable `CAPAWESOME_TOKEN` (or `CAPAWESOME_CLOUD_TOKEN`) by itself. Expose the secret as an environment variable of the job. No login step is needed, and the token never appears in a command:

```diff
 env:
-  IONIC_TOKEN: ${{ secrets.IONIC_TOKEN }}
+  CAPAWESOME_TOKEN: ${{ secrets.CAPAWESOME_TOKEN }}
```

The example uses the GitHub Actions syntax. Use the matching syntax of other CI systems. If the pipeline has an Appflow login step, remove it.

## 2. Replace Build Commands

```diff
-appflow build android release --app-id=<APPFLOW_APP_ID> --commit=<COMMIT_SHA> --signing-cert="Android Release"
+npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type release --git-ref <COMMIT_SHA> --certificate "<CERTIFICATE_NAME>" --yes
```

```diff
-appflow build ios app-store --app-id=<APPFLOW_APP_ID> --commit=<COMMIT_SHA> --signing-cert="iOS Distribution"
+npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform ios --type app-store --git-ref <COMMIT_SHA> --certificate "<CERTIFICATE_NAME>" --yes
```

Rules for the options:

- `--git-ref` accepts a branch, tag, or commit SHA. Pass the revision that the pipeline was started for. Never hardcode a branch.
- `--type` is `debug` or `release` for Android, and `simulator`, `development`, `ad-hoc`, `app-store`, or `enterprise` for iOS.
- Add `--environment <ENVIRONMENT_NAME>` and `--configuration "<CONFIGURATION_NAME>"` if the Appflow command selected an environment or a native config.
- The command waits until the build ends and fails the job if the build fails. Add `--json` to get `id` and `numberAsString` (the build number) at the end of the output.
- Add `--detached` to exit right after the build is queued. A detached command exits with `0` even if the build fails later. It cannot be combined with `--destination`, `--share`, the download options (`--apk`, `--aab`, `--ipa`, `--app`, `--zip`), or `--failure-summary`.

## 3. Replace Live Update Upload Commands

Appflow deploys live updates in two steps (`appflow build web` followed by `appflow deploy web`). Replace both with a web build in the pipeline (e.g. `npm run build`) and one upload of its output folder (e.g. `www` or `dist`). Pass `--app-id`, `--channel`, `--path`, and `--yes`, so that the command asks nothing:

```diff
-appflow build web --app-id=<APPFLOW_APP_ID> --commit=<COMMIT_SHA>
-appflow deploy web --app-id=<APPFLOW_APP_ID> --build-id=<BUILD_ID> --destination=production
+npm run build
+npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --channel production --path <WEB_ASSETS_DIR> --git-ref <COMMIT_SHA> --yes
```

To sign the bundle, store the private key as a file secret of the CI system and add `--private-key <PRIVATE_KEY_PATH>`. The path must end in `.pem`.

Alternatively, keep building the web assets in the cloud. This is the closest equivalent to the Appflow pipeline. `apps:liveupdates:create` builds and deploys in one command and uses build minutes:

```diff
-appflow build web --app-id=<APPFLOW_APP_ID> --commit=<COMMIT_SHA>
-appflow deploy web --app-id=<APPFLOW_APP_ID> --build-id=<BUILD_ID> --destination=production
+npx @capawesome/cli apps:liveupdates:create --app-id <APP_ID> --channel production --git-ref <COMMIT_SHA> --yes
```

## 4. Replace App Store Deploy Commands

```diff
-appflow deploy android --app-id=<APPFLOW_APP_ID> --build-id=<BUILD_ID> --destination="Google Play"
+npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-number <BUILD_NUMBER> --destination "<DESTINATION_NAME>"
```

`--build-id <BUILD_ID>` works in place of `--build-number`. To build and deploy in one command, add `--destination "<DESTINATION_NAME>"` to `apps:builds:create` and drop the separate deploy command.

## 5. Remove Ionic Appflow Dependencies

After verifying the new pipeline works:

1. Remove any `@ionic/appflow` or Appflow-related npm packages from `package.json`.
2. Remove Ionic Appflow environment variables from CI/CD secrets (e.g., `IONIC_TOKEN`).
3. Remove `appflow.config.json`, `.appflow.yaml`, or similar Appflow configuration files from the project root.

## More Help

- The `capawesome-cli` skill covers CI/CD usage of the CLI in detail.
- Official actions and pipeline examples for GitHub Actions, GitLab CI, Azure DevOps, and Bitbucket Pipelines: [Live Updates](https://capawesome.io/docs/cloud/live-updates/integrations.md) and [Native Builds](https://capawesome.io/docs/cloud/native-builds/integrations.md).
