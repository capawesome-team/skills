# Capacitor CLI

Command reference for the Capacitor CLI (`@capacitor/cli`). All commands are invoked via `npx cap <command>`. Run `npx cap --help` or `npx cap <command> --help` for the options of the installed version.

The platform argument is `android` or `ios`. For a desktop platform, pass the full package name, for example `npx cap sync @capawesome/capacitor-electron`.

## Commands

### `npx cap init`

Initialize Capacitor in an existing web project. Creates the Capacitor configuration file.

```bash
npx cap init <appName> <appId> --web-dir <dir>
```

- `appName`: The display name of the app (e.g., `"My App"`).
- `appId`: The app identifier in reverse-domain format (e.g., `com.example.myapp`).
- `--web-dir <dir>`: The directory of the built web assets (e.g., `dist`).

Pass all three values. Without them the command asks questions in the terminal.

### `npx cap add <platform>`

Add a native platform to the project.

```bash
npx cap add android
npx cap add ios
```

Creates the `android/` or `ios/` directory with a full native project. Install the platform package first, in the major version of `@capacitor/core` in `package.json`. For Capacitor 8 that is `npm install @capacitor/android@8` or `npm install @capacitor/ios@8`. The npm tag `latest` of the official Capacitor packages no longer fits a Capacitor 8 project, so always pin the version.

Option for iOS only:

- `--packagemanager <manager>`: `SPM` or `CocoaPods`. Capacitor 8 creates an SPM project by default. Capacitor 7 and earlier create a CocoaPods project by default.

### `npx cap sync`

Copy web assets and update native plugins and dependencies. This is the most commonly used command. It runs `copy` and then `update`.

```bash
npx cap sync [platform]
```

Options:
- `--deployment`: Prevent deletion of `Podfile.lock` and use `pod install --deployment`.
- `--inline`: Inline JS source maps for Android WebView debugging.

Run `npx cap sync` after:
- Building web assets (`npm run build`)
- Installing or removing plugins
- Changing `capacitor.config.ts` or `capacitor.config.json`

### `npx cap copy`

Copy web assets and the Capacitor configuration only (no native dependency updates). Faster than `sync` when only web code has changed.

```bash
npx cap copy [platform]
```

### `npx cap update`

Update native plugins and dependencies only (no web asset copy).

```bash
npx cap update [platform]
```

Options:
- `--deployment`: Prevent deletion of `Podfile.lock` and use `pod install --deployment`.

### `npx cap run`

Run `sync`, then build and deploy the native app to a device or emulator.

```bash
npx cap run <platform> [options]
```

Without `--target` or `--target-name` the command asks for a device in the terminal. Run it with `--list` first and pass the ID.

Options:
- `--list`: List available target devices.
- `--target <id>`: Deploy to a specific device by ID.
- `--target-name <name>`: Deploy to a device by name (e.g., `"iPhone 17 Pro"`).
- `--target-name-sdk-version <version>`: Use with `--target-name` to pick a device with a specific OS version (e.g., `"26.0"` for iOS 26 or `"35"` for Android API 35).
- `--flavor <name>`: Android build flavor.
- `--scheme <name>`: iOS build scheme.
- `--configuration <name>`: iOS scheme configuration.
- `--live-reload` or `-l`: Set the live reload URL via the CLI. It overrides `server.url` of the configuration (see `references/live-reload.md`).
- `--host <host>`: Live reload host.
- `--port <port>`: Live reload port.
- `--https`: Use HTTPS for live reload.
- `--forwardPorts <port1:port2>`: Run `adb reverse` for Android live reload.
- `--no-sync`: Skip the sync step before building.

### `npx cap open`

Open the native project in the platform's IDE.

```bash
npx cap open android   # Opens Android Studio
npx cap open ios       # Opens Xcode
```

### `npx cap build`

Build the native project to create a signed AAB, APK or IPA file. The options can also be set under `android.buildOptions` and `ios.buildOptions` in the Capacitor configuration file.

```bash
npx cap build <platform> [options]
```

Options for Android:
- `--flavor <name>`: Android flavor to build.
- `--androidreleasetype <type>`: `AAB` or `APK`.
- `--signing-type <type>`: The program that signs the app: `jarsigner` (default) or `apksigner`.
- `--keystorepath <path>`: Path to the keystore file.
- `--keystorepass <pass>`: Password of the keystore.
- `--keystorealias <alias>`: Key alias in the keystore.
- `--keystorealiaspass <pass>`: Password of the key alias.

Options for iOS:
- `--scheme <name>`: iOS scheme to build (default is `App`).
- `--configuration <name>`: Configuration name of the iOS scheme.
- `--xcode-team-id <id>`: The developer team to use for building and exporting the archive.
- `--xcode-export-method <method>`: How `xcodebuild` exports the archive (default is `app-store-connect`). One of `app-store-connect`, `release-testing`, `enterprise`, `debugging`, `developer-id`, `mac-application`, `validation`.
- `--xcode-signing-style <style>`: `automatic` (default) or `manual`.
- `--xcode-signing-certificate <certificate>`: A certificate name, SHA-1 hash, or automatic selector.
- `--xcode-provisioning-profile <profile>`: A provisioning profile name or UUID.

A password passed as an option ends up in the shell history. In scripts, read the keystore passwords from environment variables, for example `--keystorepass "$KEYSTORE_PASSWORD"`.

### `npx cap doctor`

Diagnose common configuration issues.

```bash
npx cap doctor [platform]
```

Prints the installed Capacitor versions and checks the platforms. With Capacitor CLI 8.6.0 or later it also lists the packages whose install scripts npm 12 blocked. Use it when something is not working as expected.

### `npx cap ls`

List all installed Cordova and Capacitor plugins.

```bash
npx cap ls [platform]
```

### `npx cap migrate`

Interactive command intended to migrate a project to a newer Capacitor version. **Do not invoke from an agent** — it requires interactive input and cannot be driven by a script. For all upgrade work, use the `capacitor-app-upgrades` skill, which performs the upgrade manually step-by-step.

### `npx cap spm-migration-assistant`

Helps to move an iOS project from CocoaPods to Swift Package Manager. Manual steps in Xcode are still required after it. Use the `capacitor-app-spm-migration` skill for this migration.

### `npx cap telemetry`

Capacitor collects anonymous usage data. It is opt-out and does not run in non-interactive environments such as CI servers. Turn it off with:

```bash
npx cap telemetry off
```

## Hooks

The Capacitor CLI runs npm scripts with these names before and after the matching command:

- `capacitor:copy:before` / `capacitor:copy:after`
- `capacitor:update:before` / `capacitor:update:after`
- `capacitor:sync:before` / `capacitor:sync:after`

Hooks are defined in the `scripts` section of `package.json`, not in the Capacitor configuration file. The environment variable `CAPACITOR_PLATFORM_NAME` holds the platform the command runs for:

```json
{
  "scripts": {
    "capacitor:sync:before": "echo sync before $CAPACITOR_PLATFORM_NAME"
  }
}
```

## Environment Variables

- `CAPACITOR_ANDROID_STUDIO_PATH`: The path to the Android Studio executable.
- `CAPACITOR_COCOAPODS_PATH`: The path to the `pod` binary.
