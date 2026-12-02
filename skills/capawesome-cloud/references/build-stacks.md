# Build Stacks

A build stack is a macOS image with a fixed set of software versions. Every build runs on one build stack.

## Available Stacks

There are three build stacks: `macos-sequoia`, `macos-tahoe`, and `macos-golden-gate`.

- `macos-golden-gate` is the default of Capawesome Cloud.
- `macos-sequoia` is deprecated. It is removed when the next build stack is released. Builds that still select a removed stack fail. Do not select it for new setups.

The versions below change when the stacks are updated. Before relying on a version, read the current table at https://capawesome.io/docs/cloud/native-builds/build-stacks/.

| Software  | macos-sequoia (deprecated) | macos-tahoe          | macos-golden-gate (default) |
| --------- | -------------------------- | -------------------- | --------------------------- |
| macOS     | 15                         | 26                   | 27                          |
| Xcode     | 16.4 (default), 26.3       | 26.5 (default), 27.0 | 27.2 (default)              |
| Node.js   | 20, 22, 24 (default)       | 20, 22, 24 (default) | 22, 24 (default), 26        |
| Java      | 17, 21 (default)           | 17, 21 (default)     | 17, 21 (default)            |
| CocoaPods | 1.16.2                     | 1.16.2               | 1.17.0                      |
| Fastlane  | 2.226.0                    | 2.232.2              | 2.240.1                     |
| npm       | 11.6.1                     | 11.9.0               | 11.19.1                     |

Every stack also holds the Android SDK, the Capacitor CLI, the Cordova CLI, the Ionic CLI, Trapeze, Ruby, and the package managers Yarn, pnpm (via Corepack), and bun.

## How the Stack of a Build Is Chosen

1. The stack selected for the build (`--stack`) or for the automation.
2. The default build stack of the app.
3. `macos-golden-gate`, the default of Capawesome Cloud.

## Selecting a Stack for One Build

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform ios --type simulator --git-ref <GIT_REF> --stack macos-tahoe --detached --json --yes
```

## Setting the Default Stack of an App

Use this to keep an app on an older stack, for example until it is ready for a newer Xcode version:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --stack macos-tahoe
```

An empty value restores the default of Capawesome Cloud:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --stack ""
```

## Overriding Software Versions

Override default versions by setting reserved environment variables:

- `JAVA_VERSION`: Major version (e.g., `17` or `21`)
- `NODE_VERSION`: Major version (e.g., `22`, `24`, or `26`)
- `XCODE_VERSION`: Major version (e.g., `16`, `26`, or `27`)

The value must be a version that the stack of the build holds. Set these in an environment (see `environments.md`) or for one build with `--variable`:

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --git-ref <GIT_REF> --variable NODE_VERSION=22 --detached --json --yes
```

## Automatic Java Version Detection

For Android builds, Capawesome Cloud auto-detects the Java version based on the Android Gradle Plugin version:

| Android Gradle Plugin | Java Version |
| --------------------- | ------------ |
| 8.0.0 – 8.7.1        | 17           |
| >= 8.7.2              | 21           |

Override by setting `JAVA_VERSION` if the automatic detection is incorrect.
