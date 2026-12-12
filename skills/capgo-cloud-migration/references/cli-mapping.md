# Capgo CLI → Capawesome CLI Command Mapping

Replace every Capgo CLI command in CI/CD files and npm scripts with its Capawesome CLI equivalent.

Rules that hold for every command:

- Capgo takes the app as a bundle ID in a positional argument (`com.example.app`). Capawesome takes `--app-id <APP_ID>` with the UUID of the Capawesome Cloud app.
- Remove the Capgo options `--apikey` and `-a`. The Capawesome CLI reads its token from the environment variable `CAPAWESOME_TOKEN` (or `CAPAWESOME_CLOUD_TOKEN`).
- Every Capawesome command below is given with the options that avoid terminal questions. A command that changes or deletes something takes `--yes`.
- All Capawesome commands are run as `npx @capawesome/cli <command>`.

## Account and App

| Capgo CLI | Capawesome CLI | Notes |
|---|---|---|
| `login <API_KEY>` | No login step in CI/CD. Set the environment variable `CAPAWESOME_TOKEN` | On a developer machine, the user runs `npx @capawesome/cli login` in their own terminal |
| `init <API_KEY> <BUNDLE_ID>` | No equivalent | Follow the steps of `SKILL.md` |
| `doctor` | `doctor` | Prints the versions of Node.js, npm, and the CLI |
| `app add <BUNDLE_ID> --name <NAME>` | `apps:create --name "<NAME>" --organization-id <ORGANIZATION_ID> --type capacitor --yes --json` | Prints the `id` of the new app. Get the organization ID with `organizations:list --json` |
| `app list` | `apps:list --organization-id <ORGANIZATION_ID> --json` | |
| `app set <BUNDLE_ID> --name <NAME>` | `apps:update --app-id <APP_ID> --name "<NAME>"` | |
| `app delete <BUNDLE_ID>` | `apps:delete --app-id <APP_ID> --yes` | Ask the user before running it |
| `app debug <BUNDLE_ID> --device <DEVICE_ID>` | `apps:devices:probe --app-id <APP_ID> --device-id <DEVICE_ID> --json` | Checks whether a device would get an update. Not a live log |
| `app setting ...` | No equivalent | Edit `capacitor.config` directly |

## Bundles

| Capgo CLI | Capawesome CLI | Notes |
|---|---|---|
| `bundle upload <BUNDLE_ID> --path <PATH> --channel <CH>` | `apps:liveupdates:upload --app-id <APP_ID> --path <PATH> --channel <CH> --yes` | `<PATH>` is a folder with an `index.html` or a zip file. Add `--json` to get `appBuildId` and `appBuildArtifactId` |
| `bundle upload --bundle <VERSION>` (`-b`) | No equivalent | Capawesome Cloud assigns the bundle ID. Use `--custom-property version=<VERSION>` and `--git-ref <REF>` for own metadata |
| `bundle upload --delta` / `--delta-only` (and the deprecated `--partial` / `--partial-only`) | `apps:liveupdates:upload --artifact-type manifest` | The web build must also write a manifest file: run `apps:liveupdates:generatemanifest --path <PATH>` after the web build and before `npx cap sync`. The default artifact type `zip` is the better choice for most apps |
| `bundle upload --key-v2 <KEY_PATH>` / `--key-data-v2` | `apps:liveupdates:upload --private-key <PRIVATE_KEY_PATH>` | A new key pair is needed (Step 7 of `SKILL.md`). The path must end in `.pem` |
| `bundle upload --rollout <PCT>` | `apps:liveupdates:upload --rollout-percentage <PCT>` | An integer from 0 to 100 |
| `bundle upload --min-update-version <V>` | `--android-min <VERSION_NAME>` / `--ios-min <VERSION_NAME>` on the upload | These are limits for the **native** version name (`versionName`, `CFBundleShortVersionString`) such as `1.2.0`, not for a bundle version. `--android-max`, `--ios-max`, `--android-eq`, and `--ios-eq` exist too |
| `bundle upload -e <URL>` (external URL) | `apps:liveupdates:register --app-id <APP_ID> --url <URL> --channel <CH> --yes` | The URL must start with `https://`. Only zip bundles, no delta updates |
| `bundle upload --self-assign` | No equivalent needed | See Step 2.3 of `SKILL.md` |
| `bundle zip <BUNDLE_ID> --path <PATH>` | `apps:liveupdates:bundle --input-path <PATH> --output-path ./bundle.zip --overwrite` | |
| `bundle list <BUNDLE_ID>` | `apps:builds:list --app-id <APP_ID> --platform web --json` | In Capawesome Cloud a bundle is the artifact of a web build |
| `bundle delete` / `bundle cleanup` | No step needed | A bundle that no device uses is deleted by Capawesome Cloud when its data retention period ends |
| `bundle compatibility` / `bundle releaseType` | No equivalent | Use versioned channels or native version limits |
| `bundle encrypt` / `bundle decrypt` | No equivalent | Bundles are signed, see Step 7 of `SKILL.md` |

## Channels

| Capgo CLI | Capawesome CLI | Notes |
|---|---|---|
| `channel add <CH> <BUNDLE_ID>` | `apps:channels:create --app-id <APP_ID> --name <CH> --ignore-errors` | `--ignore-errors` makes the command succeed when the channel exists |
| `channel add <CH> <BUNDLE_ID> --default`, `channel set <CH> <BUNDLE_ID> --state default` | `apps:update --app-id <APP_ID> --channel <CH>` | Sets the default channel of the app |
| `channel delete <CH> <BUNDLE_ID>` | `apps:channels:delete --app-id <APP_ID> --name <CH> --yes` | Ask the user before running it |
| `channel list <BUNDLE_ID>` | `apps:channels:list --app-id <APP_ID> --json` | |
| `channel currentBundle <CH> <BUNDLE_ID>` | `apps:deployments:list --app-id <APP_ID> --channel-id <CHANNEL_ID> --limit 1 --json` | Get the channel ID from `apps:channels:list` |
| `channel set <CH> <BUNDLE_ID> --bundle <V>` | `apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --channel <CH>` | Deploys an existing bundle to a channel. `<BUILD_ID>` is the `appBuildId` of the upload, or an `id` from `apps:builds:list --platform web` |
| Go back to an earlier bundle of a channel (`channel set --bundle <OLDER>`, `--rollout-rollback`) | `apps:liveupdates:rollback --app-id <APP_ID> --channel <CH> --steps <1-5>` | `--steps 1` goes back to the deployment before the current one |
| `channel set <CH> <BUNDLE_ID> --rollout-percentage <PCT>` | `apps:liveupdates:rollout --app-id <APP_ID> --channel <CH> --percentage <PCT>` | Changes the rollout of the active bundle of the channel |
| `channel set ... --rollout-pause` / `--rollout-resume` | `apps:channels:pause --app-id <APP_ID> --channel <CH>` / `apps:channels:resume --app-id <APP_ID> --channel <CH>` | Pauses the whole channel: its devices get no update while it is paused |
| `channel set ... --self-assign`, `--disable-auto-update`, `--ios`, `--android`, `--dev`, `--emulator` | No equivalent | See Step 2.3 of `SKILL.md` |

## Keys

| Capgo CLI | Capawesome CLI | Notes |
|---|---|---|
| `key create` | `apps:liveupdates:generatesigningkey --app-type capacitor --public-key-path public.pem --private-key-path <PRIVATE_KEY_PATH>` | Creates an RSA key pair for code signing. See Step 7 of `SKILL.md` |
| `key save`, `key delete_old`, `key vault ...` | No equivalent | Put the printed `publicKey` value into `capacitor.config` by hand |

## Native Builds

Set up Native Builds with the `capawesome-cloud` skill first.

| Capgo CLI | Capawesome CLI | Notes |
|---|---|---|
| `build request <BUNDLE_ID> --platform <PLATFORM> --path .` | `apps:builds:create --app-id <APP_ID> --platform <PLATFORM> --type <TYPE> --path . --yes` | Uploads the local folder as build source. Use `--git-ref <REF>` in place of `--path` to build a pushed commit of the linked Git repository. `--type` is `debug` or `release` for Android, and `simulator`, `development`, `ad-hoc`, `app-store`, or `enterprise` for iOS |
| `build request ...` with store submission | Add `--destination "<DESTINATION_NAME>"` to `apps:builds:create` | The destination holds the store credentials. See the `capawesome-cloud` skill |
| `build credentials save` | `apps:certificates:create` | The user runs it in their own terminal, because the CLI asks for the certificate password |
| `build needed`, `build prescan`, `build last-output` | No equivalent | |
