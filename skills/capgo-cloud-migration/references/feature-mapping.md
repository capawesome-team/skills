# Feature Mapping: Capgo → Capawesome Cloud

Use this file to answer what a Capgo feature is called in Capawesome Cloud and how it is set up. All commands are run as `npx @capawesome/cli <command>`. The option and method details are in `cli-mapping.md` and `api-mapping.md`.

## Features With a Counterpart

| Capgo | Capawesome Cloud | How | Documentation |
|---|---|---|---|
| App, identified by the bundle ID | App, identified by a UUID | `apps:create`, `apps:list`, `apps:update` | [Getting Started](https://capawesome.io/docs/cloud/getting-started.md) |
| Updater plugin `@capgo/capacitor-updater` (`CapacitorUpdater`) | Live Update SDK `@capawesome/capacitor-live-update` (`LiveUpdate`) | Steps 3 to 6 of `SKILL.md` | [Live Updates Setup](https://capawesome.io/docs/cloud/live-updates/setup.md) |
| Channel | Channel | `apps:channels:create`, `apps:channels:list`, `apps:channels:update`, `apps:channels:delete` | [Channels](https://capawesome.io/docs/cloud/live-updates/channels.md) |
| Default channel (`--default`, `--state default`) | Default channel of the app. A new app has a channel named `default` | `apps:update --app-id <APP_ID> --channel <CHANNEL>` | [Channels](https://capawesome.io/docs/cloud/live-updates/channels.md#default-channel) |
| Channel per device (`setChannel()`, `--self-assign`) | Channel chosen by the SDK, or a forced channel for one device | `sync({ channel })`, `setChannel({ channel })`, `apps:devices:forcechannel` | [Subscribe to a Channel](https://capawesome.io/docs/cloud/live-updates/channel-subscription.md) |
| List of channels in the app (`listChannels()`) | Channel discovery | `fetchChannels()`, turned on with `apps:update --app-id <APP_ID> --channel-discovery true` | [Channels](https://capawesome.io/docs/cloud/live-updates/channels.md#channel-discovery) |
| Bundle upload (`bundle upload`) | Bundle upload | `apps:liveupdates:upload` | [Publish a Live Update](https://capawesome.io/docs/cloud/live-updates/publish.md) |
| Bundle linked to a channel (`channel set --bundle`) | Deployment of a build to a channel | `apps:deployments:create --build-id <BUILD_ID> --channel <CHANNEL>` | [CLI reference](https://capawesome.io/docs/cloud/cli/commands.md) |
| Go back to an earlier bundle | Manual rollback of a channel | `apps:liveupdates:rollback --app-id <APP_ID> --channel <CHANNEL> --steps <1-5>` | [Rollbacks](https://capawesome.io/docs/cloud/live-updates/rollbacks.md) |
| Rollback of a bundle that does not start (`notifyAppReady()`, `appReadyTimeout`) | Automatic rollback | `ready()`, `readyTimeout`, `autoBlockRolledBackBundles` | [Rollbacks](https://capawesome.io/docs/cloud/live-updates/rollbacks.md#automatic-rollbacks) |
| Gradual rollout (`--rollout`, `--rollout-percentage`) | Gradual rollout | `--rollout-percentage` on the upload, then `apps:liveupdates:rollout` | [Rollouts](https://capawesome.io/docs/cloud/live-updates/rollouts.md) |
| Delta updates (`--delta`) | Delta updates with a manifest | `apps:liveupdates:generatemanifest`, `--artifact-type manifest` | [Bundle Size](https://capawesome.io/docs/cloud/live-updates/bundle-size.md) |
| End-to-end encryption with a key pair (`key create`, `publicKey`) | Code signing of bundles with an RSA key pair, and protected channels. The bundle is signed, not encrypted with the key | `apps:liveupdates:generatesigningkey`, `--private-key`, `publicKey`, `--protected` | [Code Signing](https://capawesome.io/docs/cloud/live-updates/code-signing.md) |
| Limits for native versions (`--min-update-version`, `--disable-auto-update`) | Versioned channels or native version limits per bundle | `--android-min`, `--android-max`, `--ios-min`, `--ios-max` on the upload, or a channel per native version | [Binary-Compatible Changes](https://capawesome.io/docs/cloud/live-updates/binary-compatible-changes.md) |
| Bundle on an own server (`bundle upload -e <URL>`) | Self-hosted bundles | `apps:liveupdates:register --url <URL>` | [Self-Hosting](https://capawesome.io/docs/cloud/live-updates/self-hosting.md) |
| Own update server (`updateUrl`, `channelUrl`) | Reverse proxy in front of the Capawesome Cloud API | `serverDomain` in the `LiveUpdate` config | [Proxy API Requests](https://capawesome.io/docs/cloud/live-updates/request-proxying.md) |
| Update statistics (`statsUrl`) | Live Update Analytics: applied, failed, and rolled back updates, adoption per deployment, reasons why devices got no update, monthly active users | **Analytics** page of the app in the Console. No configuration in the app. Failure reports need `@capawesome/capacitor-live-update` 8.10.0 or later | [Analytics](https://capawesome.io/docs/cloud/live-updates/analytics.md) |
| Custom device ID (`setCustomId()`) | Custom ID of a device | `setCustomId({ customId })` | [Devices](https://capawesome.io/docs/cloud/live-updates/devices.md) |
| Native builds in the cloud (`build request`) | Native Builds | `apps:builds:create` | [Native Builds](https://capawesome.io/docs/cloud/native-builds.md) |
| Build credentials (`build credentials`) | Signing certificates and environments | `apps:certificates:create`, `apps:environments:set` | [Signing Certificates](https://capawesome.io/docs/cloud/native-builds/certificates.md) |
| Store submission after a build | App Store Publishing with destinations | `apps:destinations:create`, `apps:deployments:create --destination`, `--destination` on `apps:builds:create` | [App Store Publishing](https://capawesome.io/docs/cloud/app-store-publishing.md) |
| API key for the CLI | API token, read by the CLI from `CAPAWESOME_TOKEN` or `CAPAWESOME_CLOUD_TOKEN` | Console | [API Tokens](https://capawesome.io/docs/cloud/accounts/tokens.md) |

## Capgo Features Without a Counterpart

| Capgo | What to do |
|---|---|
| Bundle version numbers (`--bundle`, `version` in the result of `getLatest()`) | Capawesome Cloud assigns a bundle ID. Attach a version with `--custom-property version=<VERSION>` and read it from `customProperties` in the result of `fetchLatestBundle()` |
| Update types (`--disable-auto-update major`, `majorAvailable` event) | Use versioned channels or native version limits |
| Platform and device type switches of a channel (`--ios`, `--android`, `--dev`, `--emulator`) | Use separate channels |
| Delay conditions (`setMultiDelay()`, `cancelDelay()`) | Write the condition in JavaScript before `setNextBundle()` or `reload()` |
| Preview sessions and the shake menu | Use a test channel, for example with `sync({ channel: 'beta' })`, or a forced channel for the test device |
| Interval checks (`periodCheckDelay`) | See section 5 of `update-strategies.md` |

## More Capawesome Cloud Features

These features need no step in the migration. Tell the user about the ones that fit the project after the migration is verified.

| Task | Capawesome Cloud feature | How | Documentation |
|---|---|---|---|
| Start a build or publish a live update on every Git push, without an external CI | Automations | `apps:automations:create --app-id <APP_ID> --name "<NAME>" --platform <android\|ios\|web> --trigger-type branch --trigger-pattern <BRANCH> --json`. Needs a linked Git repository (`apps:link`) | [Automations](https://capawesome.io/docs/cloud/automations.md) |
| Build the web assets in the cloud and publish them | Web build with a channel | `apps:liveupdates:create --app-id <APP_ID> --channel <CHANNEL> --git-ref <REF> --yes` | [Publish a Live Update](https://capawesome.io/docs/cloud/live-updates/publish.md) |
| Give a tester a native build to install | Build sharing: a public link with a QR code | `apps:builds:share --app-id <APP_ID> --build-id <BUILD_ID> --json`, or `--share` on `apps:builds:create` | [Share a Build](https://capawesome.io/docs/cloud/native-builds/share-a-build.md) |
| Stop all updates of a channel for a while | Paused channel | `apps:channels:pause` and `apps:channels:resume` with `--app-id <APP_ID> --channel <CHANNEL>` | [Channels](https://capawesome.io/docs/cloud/live-updates/channels.md) |
| Check why one device gets no update | Device probe | `apps:devices:probe --app-id <APP_ID> --device-id <DEVICE_ID> --json` | [Devices](https://capawesome.io/docs/cloud/live-updates/devices.md) |
| Update a Cordova or an Electron app | Live Update SDKs for Cordova and Electron | See the documentation | [Live Updates](https://capawesome.io/docs/cloud/live-updates.md) |
