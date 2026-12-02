# Live Updates

Set up OTA updates for Capacitor and Cordova apps using Capawesome Cloud.

The Live Update SDK is available for **Capacitor** (`@capawesome/capacitor-live-update`) and **Cordova** (`@capawesome/cordova-live-update`). The setup differs per framework, so follow the guide of the framework.

`<APP_ID>` comes from Step 3 of `SKILL.md`.

## Detect the Framework

Determine which framework the app uses, then read the matching procedure:

1. **Capacitor**: `package.json` lists `@capacitor/core`, and a `capacitor.config.ts` or `capacitor.config.json` exists.
   → Read `live-updates-capacitor.md`.
2. **Cordova**: a `config.xml` exists at the project root with a `<widget>` element, and `package.json` has a `cordova` field (or `cordova-*` platforms).
   → Read `live-updates-cordova.md`.

If both indicators are present (rare), ask the user which framework to target.

## Facts That Hold for Both Frameworks

- **A live update replaces only the web layer** (HTML, CSS, JavaScript, images). Native code, plugins, `Info.plist`, `AndroidManifest.xml`, icons, and splash screens need a new native build and a store release.
- **The setup itself is a native change.** The plugin and the edits in the native projects reach users only with a new native build. Devices that run an older native version never check for updates. Tell the user that the next store release must contain the setup.
- **Every app has a channel named `default`.** Capawesome Cloud creates it with the app. A bundle that is uploaded without a channel goes to the default channel of the app. A device that asks for no channel gets the bundle of the default channel.
- **Each device gets updates from exactly one channel.** For production use one channel per native version (`production-<VERSION_CODE>`), so that a bundle only reaches native versions that can run it.
- **Publishing is one command** after the web build. Always pass all four options so that the CLI asks no question:

```bash
npx @capawesome/cli apps:liveupdates:upload --app-id <APP_ID> --path <WEB_ASSETS_DIR> --channel <CHANNEL_NAME> --yes --json
```

- **Live Updates are billed by monthly active users.** See https://capawesome.io/pricing/. Never state prices or included amounts from memory.

## Shared References

These reference files cover both frameworks. Each one notes where Capacitor and Cordova differ:

- `live-update-configuration.md`: all configuration options and the mapping from Capacitor options to Cordova preferences.
- `live-update-plugin-api.md`: the SDK API reference (methods, events, error codes).
- `update-strategies.md`: Background, Always Latest, Force Update, Manual Sync, and Instant.
- `live-update-advanced-topics.md`: channels, versioned channels, versioned bundles, rollbacks, gradual rollouts, code signing, self-hosting, delta updates, devices, analytics, debugging, and limits.
- `live-update-faq.md`: compliance, billing, and common questions.
- `live-update-ci-cd-integrations.md`: GitHub Actions, GitLab CI/CD, Azure DevOps, and Bitbucket Pipelines examples.
- `automations.md`: publish a live update on every push without an external pipeline.
