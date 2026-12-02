# Build Types

Build types determine how the app is compiled, signed, and distributed. Pass the type with `--type` on `apps:builds:create` and `apps:automations:create`.

If `--type` is left out, `apps:builds:create` uses `debug` for Android and `simulator` for iOS. A web build has no type.

## Android

| Type      | Signed With      | Certificate needed | Use Case                                           |
| --------- | ---------------- | ------------------ | -------------------------------------------------- |
| `debug`   | Debug keystore   | No                 | Development and testing. Not optimized. Installs directly on a device. |
| `release` | Release keystore | Yes                | Production. Required for Google Play.              |
| Custom    | As configured    | As configured      | Set the `ANDROID_BUILD_TYPE` variable (e.g., `staging`). |

The build type applies to every application module of the project, including a Wear OS, Android TV, or Automotive module.

### Custom Build Types

To use a custom Android build type (e.g., `staging` or `qa`), set the `ANDROID_BUILD_TYPE` environment variable to the custom type name. The type must be defined in the app's `build.gradle` file.

### Product Flavors

To build a specific Android product flavor, set the `ANDROID_FLAVOR` environment variable (e.g., `free` or `paid`).

### Application Modules

An Android build compiles all application modules and returns an APK and an AAB per module. To collect only some modules, set the `ANDROID_MODULES` environment variable to a comma-separated list of Gradle project paths (e.g., `:app,:wear`).

## iOS

| Type          | Signed With               | Certificate needed | Use Case                                                  |
| ------------- | ------------------------- | ------------------ | --------------------------------------------------------- |
| `simulator`   | None                      | No                 | iOS Simulator on a Mac. Cannot be installed on a device.  |
| `development` | Development certificate   | Yes                | Testing on physical devices that are registered in the Apple Developer account. |
| `ad-hoc`      | Distribution certificate  | Yes                | Beta testing on up to 100 registered devices.             |
| `app-store`   | Distribution certificate  | Yes                | Submission to App Store Connect. A deployment to an App Store Connect destination sends it to TestFlight. |
| `enterprise`  | Enterprise certificate    | Yes                | In-house distribution. Requires the Apple Developer Enterprise Program. |

### Custom Scheme

To build with a specific iOS scheme, set the `IOS_SCHEME` environment variable.

## Selecting a Build Type

```bash
# Android debug build
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --git-ref <GIT_REF> --detached --json --yes

# Android release build
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type release --git-ref <GIT_REF> --certificate "Production Android Key" --detached --json --yes

# iOS simulator build
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform ios --type simulator --git-ref <GIT_REF> --detached --json --yes

# iOS App Store build
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform ios --type app-store --git-ref <GIT_REF> --certificate "Production iOS Certificate" --detached --json --yes
```

For initial testing, use `debug` (Android) or `simulator` (iOS) to skip certificate setup.

Set a variable such as `ANDROID_BUILD_TYPE` for one build with `--variable ANDROID_BUILD_TYPE=staging`, or in an environment. See `environments.md`.

## Which Type for Which Goal

| Goal | Android | iOS |
| --- | --- | --- |
| First test build without signing | `debug` | `simulator` |
| Install on a tester's device | `debug` or `release` | `development` or `ad-hoc` |
| Run on a local emulator or simulator with `apps:builds:run` | `debug` or `release` | `simulator` |
| Google Play, TestFlight, App Store | `release` | `app-store` |
| Firebase App Distribution | `debug` or `release` | `ad-hoc`, `development`, or `enterprise` |
