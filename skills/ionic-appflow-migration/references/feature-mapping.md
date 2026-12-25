# Feature Mapping: Ionic Appflow → Capawesome Cloud

Use this file to answer what an Appflow feature is called in Capawesome Cloud and which command manages it. All commands are run as `npx @capawesome/cli <command>`. Run a command with `--help` to see its options.

## Features With a Counterpart

| Ionic Appflow, or the task | Capawesome Cloud | CLI commands | Documentation |
|---|---|---|---|
| App | App | `apps:create`, `apps:list`, `apps:get`, `apps:update`, `apps:delete` | [Getting Started](https://capawesome.io/docs/cloud/getting-started.md) |
| Live Update SDK (`@capacitor/live-updates`, `cordova-plugin-ionic`) | `@capawesome/capacitor-live-update` for Capacitor, `@capawesome/cordova-live-update` for Cordova | | [Live Updates Setup](https://capawesome.io/docs/cloud/live-updates/setup.md) |
| Live update channel | Channel. Every app starts with a channel named `default`. | `apps:channels:create`, `apps:channels:list`, `apps:channels:update`, `apps:channels:delete`, `apps:channels:pause`, `apps:channels:resume` | [Channels](https://capawesome.io/docs/cloud/live-updates/channels.md) |
| Publish a live update from a local web build | Upload a bundle to a channel | `apps:liveupdates:upload` | [Publish a Live Update](https://capawesome.io/docs/cloud/live-updates/publish.md) |
| Web build in the cloud, deployed to a channel | Web build with a channel | `apps:liveupdates:create`, or `apps:builds:create --platform web --channel <CHANNEL>` | [Publish a Live Update](https://capawesome.io/docs/cloud/live-updates/publish.md) |
| Deploy an existing web build to a channel | Deployment to a channel | `apps:deployments:create --build-id <BUILD_ID> --channel <CHANNEL>` | [CLI reference](https://capawesome.io/docs/cloud/cli/commands.md) |
| Roll a channel back to an earlier build | Rollback | `apps:liveupdates:rollback --app-id <APP_ID> --channel <CHANNEL> --steps <1-5>` | [Rollbacks](https://capawesome.io/docs/cloud/live-updates/rollbacks.md) |
| Limit a live update to native versions (`set-native-versions`) | Versioned channels (recommended) or versioned bundles | `--android-min`, `--android-max`, `--android-eq`, `--ios-min`, `--ios-max`, `--ios-eq` on `apps:liveupdates:upload`, or `apps:liveupdates:setnativeversions` | [Binary-Compatible Changes](https://capawesome.io/docs/cloud/live-updates/binary-compatible-changes.md) |
| Signed live updates (`--signing-key`) | Code signing of bundles. A protected channel only accepts signed bundles. | `apps:liveupdates:generatesigningkey`, `--private-key` on `apps:liveupdates:upload`, `--protected` on `apps:channels:create` | [Code Signing](https://capawesome.io/docs/cloud/live-updates/code-signing.md) |
| Native build | Native build | `apps:builds:create`, `apps:builds:list`, `apps:builds:get`, `apps:builds:logs`, `apps:builds:cancel`, `apps:builds:download` | [Native Builds](https://capawesome.io/docs/cloud/native-builds.md) |
| Versions of macOS, Xcode, Node.js, and Java of a build | Build stack. `NODE_VERSION` and `JAVA_VERSION` set the tool versions. | `--stack` on `apps:builds:create`, `apps:update --stack` | [Build Stacks](https://capawesome.io/docs/cloud/native-builds/build-stacks.md) |
| Environment (variables and secrets) | Environment | `apps:environments:create`, `apps:environments:set`, `apps:environments:unset`, `apps:environments:list`, `apps:environments:delete` | [Environments](https://capawesome.io/docs/cloud/native-builds/environments.md) |
| Signing certificate | Certificate with provisioning profiles | `apps:certificates:create`, `apps:certificates:list`, `apps:certificates:update`, `apps:certificates:delete` | [Signing Certificates](https://capawesome.io/docs/cloud/native-builds/certificates.md) |
| Native config | Configuration (app name and bundle ID) | `apps:configurations:create`, `apps:configurations:list`, `apps:configurations:update`, `apps:configurations:delete` | [Native Configurations](https://capawesome.io/docs/cloud/native-builds/native-configurations.md) |
| Destination | Destination | `apps:destinations:create`, `apps:destinations:list`, `apps:destinations:update`, `apps:destinations:delete` | [Destinations](https://capawesome.io/docs/cloud/app-store-publishing/destinations.md) |
| Deploy a native build to a store | Deployment to a destination | `apps:deployments:create --build-number <N> --destination "<NAME>"`, or `--destination` on `apps:builds:create` | [App Store Publishing](https://capawesome.io/docs/cloud/app-store-publishing.md) |
| Build automation (native and web) | Automation. A Git push starts a build inside Capawesome Cloud, without an external CI. | `apps:automations:create`, `apps:automations:list`, `apps:automations:get`, `apps:automations:update`, `apps:automations:delete` | [Automations](https://capawesome.io/docs/cloud/automations.md) |
| Webhook of an automation | Webhook at the app level | Console | [Webhooks](https://capawesome.io/docs/cloud/webhooks.md) |
| Connection to the Git host | Git connection of the organization, plus a repository link per app | `apps:link`, `apps:unlink` (the connection itself is created in the Console) | [Integrations](https://capawesome.io/docs/cloud/integrations.md) |
| Personal access token for CI/CD | API token, read by the CLI from `CAPAWESOME_TOKEN` or `CAPAWESOME_CLOUD_TOKEN` | Console | [API Tokens](https://capawesome.io/docs/cloud/accounts/tokens.md) |
| Members of the organization | Members, teams, and roles | Console | [Members](https://capawesome.io/docs/cloud/organizations/memberships.md) |
| Web preview | No counterpart | | |

## What the Import Does Not Carry Over

Build history, live update deployment history, team and member assignments, dependency caching settings, webhooks of automations, and web previews.

## More Capawesome Cloud Features

These features need no step in the migration. Tell the user about the ones that fit the project after the migration is verified.

| Task | Capawesome Cloud feature | How | Documentation |
|---|---|---|---|
| See how an update performs on real devices | Live Update Analytics: applied, failed, and rolled back updates, adoption per deployment, reasons why devices got no update, monthly active users | **Analytics** page of the app in the Console. Failure reports need `@capawesome/capacitor-live-update` 8.10.0 or later, or `@capawesome/cordova-live-update` 0.2.0 or later. | [Analytics](https://capawesome.io/docs/cloud/live-updates/analytics.md) |
| Release an update to a share of the devices first | Gradual rollout | `--rollout-percentage <0-100>` on `apps:liveupdates:upload`, then `apps:liveupdates:rollout --app-id <APP_ID> --channel <CHANNEL> --percentage <0-100>` | [Rollouts](https://capawesome.io/docs/cloud/live-updates/rollouts.md) |
| Recover from a broken update without a release | Automatic rollback | `readyTimeout` and `autoBlockRolledBackBundles` in the `LiveUpdate` config, and `LiveUpdate.ready()` at app start | [Rollbacks](https://capawesome.io/docs/cloud/live-updates/rollbacks.md) |
| Download only changed files | Delta updates | `apps:liveupdates:generatemanifest --path <WEB_ASSETS_DIR>` in the web build, then `--artifact-type manifest` on upload | [Bundle Size](https://capawesome.io/docs/cloud/live-updates/bundle-size.md) |
| Keep bundle files on an own server | Self-hosted bundles | `apps:liveupdates:register --url <URL>` | [Self-Hosting](https://capawesome.io/docs/cloud/live-updates/self-hosting.md) |
| Put one test device on another channel | Forced channel | `apps:devices:forcechannel --app-id <APP_ID> --device-id <DEVICE_ID> --channel <CHANNEL>` | [Devices](https://capawesome.io/docs/cloud/live-updates/devices.md) |
| Give a tester a build to install | Build sharing: a public link with a QR code | `apps:builds:share --app-id <APP_ID> --build-id <BUILD_ID> --json`, or `--share` on `apps:builds:create` | [Share a Build](https://capawesome.io/docs/cloud/native-builds/share-a-build.md) |
| Build code that is not pushed | Build without Git | `--path <FOLDER_OR_ZIP>` or `--url <ZIP_URL>` on `apps:builds:create` | [Build Without Git](https://capawesome.io/docs/cloud/native-builds/build-without-git.md) |
| Find out why a build failed | Failure summary by Capawesome Cloud Assist | `--failure-summary` on `apps:builds:create`, or `apps:builds:failure-summary --app-id <APP_ID> --build-id <BUILD_ID>` | [Assist](https://capawesome.io/docs/cloud/assist.md) |
| Send release notes and submit for App Review | Release notes and App Review submission of a destination | `--release-notes` on `apps:deployments:create`, `--apple-submit-for-review` on `apps:destinations:create` | [Release Notes](https://capawesome.io/docs/cloud/app-store-publishing/release-notes.md) |
| Distribute builds outside the two stores | Firebase App Distribution and Huawei AppGallery destinations | `--type firebase-app-distribution` or `--type huawei-appgallery` on `apps:destinations:create` | [Destinations](https://capawesome.io/docs/cloud/app-store-publishing/destinations.md) |

The Capawesome Cloud plans also include Premium SDKs. If the app uses Ionic Enterprise plugins (Auth Connect, Identity Vault, Secure Storage), use the `ionic-enterprise-sdk-migration` skill.
