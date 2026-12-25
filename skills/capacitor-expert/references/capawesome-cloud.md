# Capawesome Cloud Quick Reference

The most used commands of the Capawesome CLI for a Capacitor app. For the full procedures, use the `capawesome-cloud` skill. For every command and option, use the `capawesome-cli` skill or run `npx @capawesome/cli <command> --help`.

Rules for an agent:

- Pass all required values as options, plus `--yes` or `--json` where the command has them. Without them the CLI asks questions in the terminal. In a non-interactive environment it exits with an error instead.
- Never put an API token or a license key into a command. In CI, set the API token as the environment variable `CAPAWESOME_TOKEN`. The CLI reads it on its own.
- IDs are UUIDs. Get them from the `list` commands with `--json`.

## Getting Started

```bash
# Authenticate. This opens a browser, so the user has to run it.
npx @capawesome/cli login

# Check who is signed in
npx @capawesome/cli whoami

# Find the organization ID
npx @capawesome/cli organizations:list --json

# Create an app without questions in the terminal
npx @capawesome/cli apps:create --name "My App" --organization-id <ORGANIZATION_ID> --yes --json
```

## Live Updates

Deploy over-the-air (OTA) web updates to Capacitor apps without going through the app stores.

```bash
npm install @capawesome/capacitor-live-update@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major version must match the Capacitor major version. For Capacitor 8 use `@capawesome/capacitor-live-update@8`, for Capacitor 7 `@capawesome/capacitor-live-update@v7-lts`, for Capacitor 6 `@capawesome/capacitor-live-update@v6-lts`. Never use the npm tag `latest` and never leave the version out.

Configure in `capacitor.config.ts`:

```typescript
const config: CapacitorConfig = {
  plugins: {
    LiveUpdate: {
      appId: '<APP_ID>',
      autoUpdateStrategy: 'background',
      autoBlockRolledBackBundles: true,
      readyTimeout: 10000,
    },
  },
};
```

- `autoUpdateStrategy: 'background'` checks for updates on app start and resume, downloads them in the background and applies them on the next launch.
- `readyTimeout` and `autoBlockRolledBackBundles` enable the automatic rollback of a broken update.

Call `ready()` as early as possible at app start, so the automatic rollback works:

```typescript
import { LiveUpdate } from '@capawesome/capacitor-live-update';

await LiveUpdate.ready();
```

Run `npx cap sync` after the configuration change. The native projects need a new native build before the first Live Update can arrive.

Publish a bundle. `<WEB_ASSETS_DIR>` is the `webDir` of `capacitor.config`, for example `dist`, `www` or `dist/<project-name>/browser`:

```bash
npm run build
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL> --yes
```

A Live Update can only change the web layer. It must stay compatible with the native binary that is installed on the device. Use versioned channels for this, which pin each native release to its own channel.

Roll back a channel to the previous bundle:

```bash
npx @capawesome/cli apps:liveupdates:rollback --app-id <APP_ID> --channel <CHANNEL> --steps 1
```

## Native Builds

Build iOS and Android apps in the cloud without local build environments.

```bash
# Connect the app to the Git repository of the current folder
npx @capawesome/cli apps:link --app-id <APP_ID>

# Build from a Git ref
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --git-ref main --yes --json

# Build from the local folder, without Git
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --path . --yes --json

# Download the artifact
npx @capawesome/cli apps:builds:download --app-id <APP_ID> --build-id <BUILD_ID> --apk ./app.apk
```

- Build types: `debug` and `release` for Android. `simulator`, `development`, `ad-hoc`, `app-store` and `enterprise` for iOS.
- The command waits for the build unless `--detached` is passed.
- A build from a Git ref uses the pushed code, not the local folder. Uncommitted changes are not part of it.
- `apps:link` needs a Git connection of the organization for the Git provider of the repository. If none exists, the user has to connect the provider in the Console first.
- Signing certificates, environments and native configurations are referenced by name: `--certificate`, `--environment`, `--configuration`.

## App Store Publishing

Submit builds to TestFlight and Google Play. A destination holds the store credentials.

```bash
npx @capawesome/cli apps:deployments:create --app-id <APP_ID> --build-id <BUILD_ID> --destination <DESTINATION_NAME>
```

A build can also be submitted right after it finished with `apps:builds:create ... --destination <DESTINATION_NAME>`. Creating a destination needs store credentials. Use the `capawesome-cloud` skill for that.

## Automations

An automation starts a build inside Capawesome Cloud when a branch is pushed or a tag is created. No external CI pipeline is needed, and no token has to be stored in one.

```bash
npx @capawesome/cli apps:automations:create \
  --app-id <APP_ID> \
  --name "Android release" \
  --platform android \
  --type release \
  --trigger-type branch \
  --trigger-pattern main \
  --json
```

- `--trigger-type` is `branch` or `tag`. Repeat `--trigger-pattern` for more patterns. A pattern that starts with `!` excludes the names it matches.
- The app must be connected to a Git repository.
- Attach a certificate, an environment, a destination or a Live Update channel with `--certificate`, `--environment`, `--destination` and `--channel`.

## Premium SDKs

The Capawesome Cloud plans include Premium SDKs: the Standard plan includes one Premium SDK of the customer's choice, the Advanced plan includes all of them. The organization selects its Premium SDKs on the Billing page of the Console and creates a license key on the License keys page. The setup of the registry is the step "Set Up Access to a Premium SDK" (Step 4) in `SKILL.md` of the `capacitor-plugins` skill. Its file `references/premium-sdk-setup.md` describes it.

## Links

- Plans: https://capawesome.io/pricing/
- Documentation: https://capawesome.io/docs/cloud.md
- CLI reference: https://capawesome.io/docs/cloud/cli.md
